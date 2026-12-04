---
tags:
  - Monitooring
  - Zabbix
  - Lisamaterjal
---

# Lisamaterjal: häire SMS-i ja kõnena Twilioga

Praktikumis saatis Zabbix teate Discordi. Öösel ei vaata keegi kanalit, seepärast saadetakse kriitiline häire valves olijale SMS-i või telefonikõnena. Selles lisas seadistad Zabbixi saatma kõrge raskusastmega probleemid Twilio kaudu SMS-i või kõnena.

**Twilio** on pilveteenus, mille API kaudu saab programm saata SMS-i ja helistada. Zabbix saadab Twilio API-le HTTPS-päringu ning Twilio edastab sõnumi telefonivõrku.

??? abstract "Õpiväljundid"
    Pärast selle lisa läbimist oskad:

    1. saata Twilio API-ga SMS-i ja teha kõne käsurealt;
    2. luua Zabbixis webhook-tüüpi media type'i, mis kutsub välist API-t;
    3. piirata action'iga, et SMS ja kõne lähevad ainult kõrge raskusastmega probleemide kohta.

!!! warning "Kulu ja saladus"
    SMS ja kõne maksavad iga saadetud sõnumi ja kõneminuti eest. **Auth Token** annab täieliku ligipääsu Twilio kontole: ära kirjuta seda faili, README-sse ega commit'i.

<figure markdown="span">
  ```mermaid
  flowchart LR
    T[Trigger: probleem] --> A[Action: ainult High ja Disaster]
    A --> M[Media type Twilio<br>webhook]
    M -- HTTPS POST --> API[Twilio API]
    API --> S[SMS telefoni]
    API --> K[Kõne telefoni]
  ```
  <figcaption>Joonis 2.L1. Zabbixi probleemist saab SMS või kõne (Talvik, 2026).</figcaption>
</figure>

## Osa 1 · Twilio konto

1. Loo konto lehel [twilio.com/try-twilio](https://www.twilio.com/try-twilio). Registreerimisel kinnitad oma telefoninumbri.
2. Konsooli avalehel **Account Info** on **Account SID** (algab `AC`) ja **Auth Token**. Need on API kasutajanimi ja parool.
3. Võta konsoolis Twilio telefoninumber (**Phone Numbers → Manage → Buy a number** või prooviversiooni number). Sellelt numbrilt saadetakse SMS ja kõne.
4. Luba sihtriik: **Messaging → Settings → Geo permissions** ja **Voice → Settings → Geo permissions**, linnuke riigi **Estonia** juures.

!!! warning "Prooviversiooni piirangud"
    Prooviversioonis ([Free trial limitations](https://help.twilio.com/articles/360036052753)) saab saata ainult **kinnitatud numbritele** (**Phone Numbers → Manage → Verified Caller IDs**). Sõnumid ja kõned on piiratud registreerimisriigiga ning SMS-i algusesse lisatakse tekst *Sent from a Twilio Trial account*. Twilio dokumentatsioonis on prooviversiooni SMS kohati kirjeldatud ainult USA numbritele. Kontrolli oma konsoolis, kas Eesti number on lubatud. Kui ei ole, on vaja kontole raha laadida (**Upgrade**).

## Osa 2 · Proovi käsurealt

Enne Zabbixit tasub kontrollida, et konto, number ja riigiluba töötavad. Käivita käsud vm3-s. Auth Token küsitakse `read -rs`-iga, et see ei jääks käsuajalukku.

```bash
read -rp  'Account SID: ' TW_SID
read -rsp 'Auth Token: ' TW_TOKEN; echo
read -rp  'Twilio number (+1…): ' TW_FROM
read -rp  'Sinu number (+372…): ' TW_TO
```

SMS saadetakse ressursile `Messages` ([Send SMS](https://www.twilio.com/docs/messaging/tutorials/how-to-send-sms-messages)):

```bash
curl -s -X POST "https://api.twilio.com/2010-04-01/Accounts/$TW_SID/Messages.json" \
  --data-urlencode "From=$TW_FROM" \
  --data-urlencode "To=$TW_TO" \
  --data-urlencode "Body=Test Zabbixist: vm2 ketas" \
  -u "$TW_SID:$TW_TOKEN"
```

Kõne tehakse ressursiga `Calls`. Parameeter `Twiml` ütleb, mida Twilio kõnes teeb: `<Say>` loeb teksti ette ([Call resource](https://www.twilio.com/docs/voice/api/call-resource), [TwiML Say](https://www.twilio.com/docs/voice/twiml/say)):

```bash
curl -s -X POST "https://api.twilio.com/2010-04-01/Accounts/$TW_SID/Calls.json" \
  --data-urlencode "From=$TW_FROM" \
  --data-urlencode "To=$TW_TO" \
  --data-urlencode "Twiml=<Response><Say>Zabbix problem. Disk almost full on vm2.</Say></Response>" \
  -u "$TW_SID:$TW_TOKEN"
```

??? success "Oodatav tulemus"
    Vastus on JSON, kus `"status": "queued"`. Mõne sekundi pärast tuleb telefoni SMS või kõne. Kõnes loetakse tekst ette inglise keeles.

??? warning "Kui tuleb veakood"
    Twilio vastuses on väli `code` ([veakoodide loend](https://www.twilio.com/docs/api/errors)):

    - `20003`: vale Account SID või Auth Token;
    - `21608`: prooviversioon ja number ei ole kinnitatud (osa 1, kinnitatud numbrid);
    - `21408`: sihtriik ei ole lubatud (osa 1, samm 4);
    - `21211`: number ei ole kujul `+372…`.

## Osa 3 · Media type Zabbixis

Discordi jaoks oli Zabbixis valmis media type. Twilio jaoks seda ei ole, seepärast teed **webhook**-tüüpi media type'i. Webhook on JavaScripti skript, mille Zabbix käivitab iga teate juures ([Webhook](https://www.zabbix.com/documentation/7.0/en/manual/config/notifications/media/webhook)). Skript saab parameetrid, koostab päringu ja saadab selle Twilio API-le.

Skript on mõlemas variandis sama:

```javascript
var p = JSON.parse(value);
var base = 'https://api.twilio.com/2010-04-01/Accounts/' + p.sid;
var body = 'From=' + encodeURIComponent(p.from) + '&To=' + encodeURIComponent(p.to);

if (p.kind === 'call') {
    var tekst = p.message.replace(/[<>&"]/g, ' ').substring(0, 300);
    body += '&Twiml=' + encodeURIComponent('<Response><Say>' + tekst + '</Say></Response>');
    base += '/Calls.json';
} else {
    body += '&Body=' + encodeURIComponent(p.message.substring(0, 300));
    base += '/Messages.json';
}

var req = new HttpRequest();
req.addHeader('Content-Type: application/x-www-form-urlencoded');
req.addHeader('Authorization: Basic ' + btoa(p.sid + ':' + p.token));
var resp = req.post(base, body);

if (req.getStatus() < 200 || req.getStatus() >= 300) {
    throw 'Twilio vastas ' + req.getStatus() + ': ' + resp;
}
return 'OK';
```

`HttpRequest` ja `btoa` on Zabbixi lisatud JavaScripti objektid ([Additional JavaScript objects](https://www.zabbix.com/documentation/7.0/en/manual/config/items/preprocessing/javascript/javascript_objects)). Twilio ootab vormi andmeid, mitte JSON-i, seepärast on päis `application/x-www-form-urlencoded`. Teksti pikkus on piiratud 300 märgiga, sest pikk SMS jagatakse mitmeks makstavaks osaks.

=== "Veebiliides"

    1. **Alerts → Media types → Create media type**: **Name** `Twilio SMS`, **Type** **Webhook**.
    2. **Parameters** (nupp **Add**):

        | Nimi | Väärtus |
        |---|---|
        | `sid` | sinu Account SID |
        | `token` | sinu Auth Token |
        | `from` | Twilio number `+1…` |
        | `to` | `{ALERT.SENDTO}` |
        | `message` | `{ALERT.SUBJECT}` |
        | `kind` | `sms` |

    3. **Script**: kleebi ülal olev skript. **Timeout** `15s`.
    4. **Message templates → Add**: **Message type** *Problem*, **Subject** `{TRIGGER.SEVERITY}: {EVENT.NAME} ({HOST.NAME})`. Teine mall tüübiga *Problem recovery*, **Subject** `KORRAS: {EVENT.NAME} ({HOST.NAME})`.
    5. **Add**. Kõne jaoks klooni media type (**Clone**), nimi `Twilio kõne`, parameeter `kind` väärtusega `call`.
    6. **Users → Users → Admin → Media → Add**: **Type** `Twilio SMS`, **Send to** sinu number `+372…`, **Use if severity** ainult **High** ja **Disaster**, **Add** ja **Update**.
    7. Proovi: **Alerts → Media types → Twilio SMS → Test**, **to** väljale sinu number, **Test**.

=== "Terminal (API)"

    Kasuta praktikumi osa 4 funktsiooni `z` ja eelmise osa muutujaid `TW_SID`, `TW_TOKEN`, `TW_FROM`, `TW_TO`. Salvesta skript faili `twilio.js` ja loo media type:

    ```bash
    SCRIPT=$(python3 -c 'import json,sys; print(json.dumps(open("twilio.js").read()))')
    z mediatype.create "{\"name\":\"Twilio SMS\",\"type\":4,\"timeout\":\"15s\",\"script\":$SCRIPT,
      \"parameters\":[{\"name\":\"sid\",\"value\":\"$TW_SID\"},{\"name\":\"token\",\"value\":\"$TW_TOKEN\"},
      {\"name\":\"from\",\"value\":\"$TW_FROM\"},{\"name\":\"to\",\"value\":\"{ALERT.SENDTO}\"},
      {\"name\":\"message\",\"value\":\"{ALERT.SUBJECT}\"},{\"name\":\"kind\",\"value\":\"sms\"}],
      \"message_templates\":[{\"eventsource\":0,\"recovery\":0,\"subject\":\"{TRIGGER.SEVERITY}: {EVENT.NAME} ({HOST.NAME})\",\"message\":\"\"},
      {\"eventsource\":0,\"recovery\":1,\"subject\":\"KORRAS: {EVENT.NAME} ({HOST.NAME})\",\"message\":\"\"}]}"
    ```

    Vastuses on `mediatypeids`. Lisa meedia kasutajale Admin. `user.update` asendab kõik meediad, seepärast loe enne olemasolevad (Discord) ja anna need uuesti kaasa:

    ```bash
    z user.get '{"userids":"1","selectMedias":["mediatypeid","sendto","severity","period","active"]}'
    ```

    Lisa vastuse `medias` loendisse uus kirje ja saada `user.update`. Uue kirje kuju, kus `<ID>` on Twilio media type'i ID:

    ```json
    {"mediatypeid":"<ID>","sendto":"+372…","active":0,"severity":48,"period":"1-7,00:00-24:00"}
    ```

    `severity: 48` on High (16) ja Disaster (32) kokku: SMS tuleb ainult nende probleemide kohta.

??? info "Miks parameetrid, mitte skripti sees"
    Account SID ja Auth Token on media type'i parameetrites, mitte skripti tekstis. Nii saab skripti jagada ja kopeerida ilma saladuseta. Töökohas hoitakse token salvas (näiteks HashiCorp Vault), mida Zabbix 7.0 oskab makrode kaudu lugeda.

## Osa 4 · Kontroll

Praktikumi trigger oli raskusastmega **Warning**, sellele SMS-i ei tule. Ajutiselt tõsta trigger'i raskusaste **High** peale ja täida vm2 ketas uuesti nagu praktikumi osas 5.2.

??? success "Oodatav tulemus"
    Telefoni tuleb SMS tekstiga *High: Vaba kettaruum alla 20% (<kasutajanimi>-vm2)*. Kui probleem laheneb, tuleb SMS *KORRAS: …*. Discordi tuleb teade samal ajal, sest Discordi meedia saadab kõik raskusastmed.

??? warning "Kui SMS-i ei tule"
    Ava **Reports → Action log**. Vea tekstis on Twilio vastus, mille skript `throw` abil edasi andis. Veakoodid on osa 2 juures. Kui logis on `Unsupported media type` või skripti viga, kontrolli, et kõik kuus parameetrit on olemas ja nimed on väikese algustähega.

Lõpus pane trigger'i raskusaste tagasi **Warning** peale.

??? info "Grafana ja Twilio"
    Grafana kontaktpunktide hulgas Twilio't ei ole ([Contact points](https://grafana.com/docs/grafana/latest/alerting/configure-notifications/manage-contact-points/)). Grafana webhook saadab JSON-i, Twilio ootab vormi andmeid, seega otse need kokku ei sobi. Grafana Cloudis on valves olijate teavitamiseks eraldi teenus Grafana IRM, mis oskab ka SMS-i ja kõnet. Teine võimalus on saata Grafana kriitilised häired Zabbixi kaudu.

## Koristus

Kui lisa on tehtud, keela media type'id (**Enabled** linnuke ära) või kustuta need. Twilio konsoolis vaheta Auth Token (**Account → API keys & tokens → Auth tokens → Rotate**), kui see on kuskil näha olnud. Ostetud number maksab igakuist tasu, kuni see on kontol: **Phone Numbers → Manage → Active numbers → Release**.
