---
tags:
  - Kodutöö
  - Monitooring
  - Ansible
---

# Kodutöö: kas varundus töötas?

Praktikumis kasutasid agendi valmis võtmeid. Agendile saab lisada ka oma võtme: käsu, mille väljundi agent annab serverile. Kodutöös modelleerid varunduse õnnestumise märguannet failiga. Lisad agendile võtme, mis näitab, mitu sekundit on möödunud selle faili viimasest muutmisest, ja seadistad trigger'i, mille tingimuse täitumisel tekib probleem, kui märguanne jääb liiga kauaks uuendamata. Kodutöö on boonus.

Eeldus on praktikumi osad 3 ja 4: `vm1`-s töötab aktiivne agent. Tähtaja näed Classroom 50-s.

## Osa 1 · Varunduse asemel märgistusfail

Selles näites tähistab fail `/var/tmp/varundus.ok` edukalt lõppenud varundust. Töökohas uuendaks seda faili varundusskript alles pärast edukat varundust. Siin asendab seda iga 5 minuti järel käivitatav `touch`.

Agendi oma võti on rida `UserParameter=<võti>,<käsk>` ([User parameters](https://www.zabbix.com/documentation/7.0/en/manual/config/items/userparameters)). Loo oma repositooriumis fail `konf/varundus.conf`:

```text
UserParameter=varundus.vanus,echo $(( $(date +%s) - $(stat -c %Y /var/tmp/varundus.ok 2>/dev/null || echo 0) ))
```

Käsk lahutab praegusest ajast faili muutmise aja. Tulemus on märguande vanus sekundites. Kui faili aega ei saa lugeda, kasutab käsk aega 0 ja vanus on väga suur. Nii tõlgendatakse ka puuduvat faili või ligipääsuviga vana märguandena, neid ei eristata.

## Osa 2 · Playbook

Agendi konfiguratsioonifaili lõpus on rida `Include=/etc/zabbix/zabbix_agent2.d/*.conf`. Kõik selle kausta `.conf` failid loetakse agendi seadete hulka. Ajastatud töö vajab masinas töötavat cron'i teenust. Kontrolli mõlemat:

```bash
for h in vm2 vm1; do echo "== $h"; ssh $h "sudo grep '^Include' /etc/zabbix/zabbix_agent2.conf; systemctl is-active crond"; done
```

??? warning "Kui `crond` ei ole `active`"
    AlmaLinuxis on cron paketis `cronie`. Lisa playbook'i ka see: pakett `cronie` (`ansible.builtin.dnf`) ja teenus `crond` olekus `started`, `enabled: true` (`ansible.builtin.service`).

Lisa uus konfiguratsioon ja ajastatud töö mõlemasse masinasse, item'i ja trigger'i lood Zabbixis ainult `vm1` jaoks. Lisa faili `konf/agent.yml` kaks ülesannet:

- [`ansible.builtin.copy`](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/copy_module.html) kopeerib `varundus.conf` kausta `/etc/zabbix/zabbix_agent2.d/` (`mode: "0644"`) ja teavitab handler'it `Taaskäivita agent`, sest töötav agent loeb uue võtme alles pärast taaskäivitust;
- [`ansible.builtin.cron`](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/cron_module.html) loob kasutajale `root` kirje nimega `varundus`, mis käivitab iga 5 minuti järel `touch /var/tmp/varundus.ok`.

Uuri enne `cron` moodulit: `ansible-doc ansible.builtin.cron`. Leia, mida teeb parameeter `disabled` ja milleks on kirjel vaja parameetrit `name`.

Käivita playbook ja kontrolli `vm1`-s, et agent tunneb uut võtit. Teine käsk käivitab testi agendi kasutajana `zabbix`, sest töötav agent loeb faili samuti selle kasutajana:

```bash
ansible-playbook -i konf/inventory.ini konf/agent.yml
ssh vm1 "sudo touch /var/tmp/varundus.ok; sudo -u zabbix zabbix_agent2 -t varundus.vanus"
```

??? success "Oodatav tulemus"
    Väljundis on võti `varundus.vanus` ja nurksulgudes väike arv sekundeid.

??? warning "Kui väljundis on `ZBX_NOTSUPPORTED`"
    Loe veateadet. Kontrolli, kas fail jõudis kausta `/etc/zabbix/zabbix_agent2.d/`, kas rida `Include` on olemas ja kas käsk töötab kasutajana `zabbix`. Test `-t` käivitab eraldi protsessi: see kontrollib võtit kohapeal, mitte seda, kas töötav agent uue võtme laadis.

## Osa 3 · Item ja trigger

`vm1` agent on aktiivne, seega peab ka uus item olema aktiivne. **Data collection → Hosts → vm1 → Items → Create item**:

- **Name:** `Varunduse vanus`
- **Type:** **Zabbix agent (active)**
- **Key:** `varundus.vanus`
- **Type of information:** **Numeric (unsigned)**
- **Units:** `s`
- **Update interval:** `1m`

Kontrolli **Monitoring → Latest data**, et item'il on väärtus ja **Last check** uueneb. Alles see näitab, et väärtus jõuab agendist serverisse.

Seejärel loo trigger nimega `Varundus on vanem kui 10 minutit`, raskusaste **High**. Avaldise kirjuta ise loengu [§5](lecture.md#5-trigger-avaldis-ja-raskusaste) järgi.

## Osa 4 · Jäta varundus vahele

Enne katset kontrolli lähteolekut: märguande vanus on alla 300 sekundi, **Latest data** näitab värsket väärtust ja sinu trigger on olekus OK. Pane kirja faili viimane muutmisaeg:

```bash
ssh vm1 "stat -c %y /var/tmp/varundus.ok; date +%T"
```

Keela cron'i kirje ajutiselt playbook'iga: lisa `cron` ülesandele `disabled: true` ja käivita playbook ainult `vm1`-s (`-i konf/inventory.ini --limit vm1`). Pane kirja kellaaeg (`date +%T`). Oota ja vaata **Monitoring → Problems**.

Kui probleem on olemas, taasta cron: muuda ülesandes `disabled: false` ja käivita playbook uuesti. Pane jälle kellaaeg kirja. Ära uuenda faili käsitsi `touch`-iga, sest siis ei tõenda katse, et cron taastus. Oota järgmist cron'i käivitust ja kontrolli, et faili aeg uuenes (`stat -c %y /var/tmp/varundus.ok`) ja probleem lahenes.

Salvesta agendi tõend oma arvutis repositooriumi kaustas:

```bash
ssh vm1 "sudo -u zabbix zabbix_agent2 -t varundus.vanus; sudo crontab -l | grep -A1 varundus" > logid/kodutoo-varundus.txt
```

Probleemi algus- ja lahenemise aja leiad **Monitoring → Problems**, filtris **Show: History**.

??? note "Lõppseis"
    Cron'i kirje on lubatud, märgistusfaili aeg uueneb iga 5 minuti järel, item kogub värskeid väärtusi ja trigger on olekus OK. Probleemi algus ja lahenemine on `BOONUS.md`-s kirjas. Praktikumi agendiseadistus on alles: pärast kodutööd käivita playbook veel kord ja kontrolli, et mõlema masina väärtused uuenevad.

## Töö esitamine

Repositooriumis on `konf/varundus.conf`, täiendatud `konf/agent.yml` ja `logid/kodutoo-varundus.txt`. Failis `BOONUS.md` kirjuta iga `_vastus_` asemele lühike vastus:

1. sinu trigger'i avaldis;
2. probleemi algus- ja lahenemise aeg (**Monitoring → Problems**, **Show: History**);
3. mida see kontroll tõendab ja mida mitte.

Oma arvutis repositooriumi kaustas:

```bash
git status
git add konf logid BOONUS.md
git commit -m "Kodutöö 4: varunduse vanus"
git push
```

Tulemuse näed Classroom 50-s.

## Teine boonus · häire SMS-ina Twilioga

Discordi teade jääb öösel nägemata. Teises boonuses saadab Zabbix kõrge raskusastmega probleemi SMS-ina sinu telefoni. Juhend on lisalehel [Häire SMS-i ja kõnena Twilioga](twilio.md): osad 1–4.

!!! warning "Kulu ja prooviversioon"
    Twilio prooviversioonis saab saata ainult kinnitatud numbritele ja registreerimisriigis. Kui sinu konsool Eesti numbrile saata ei luba, jäta see boonus tegemata. Raha kontole laadima ei pea.

Sinu ülesanne:

- loo media type `Twilio SMS` ja lisa see kasutajale Admin raskusastmetega High ja Disaster;
- tekita probleem raskusastmega High ja oota SMS-i ning lahenemise teadet;
- salvesta skript faili `konf/twilio.js`. Auth Tokenit failis ei ole, see on ainult media type'i parameetris;
- salvesta saatmise tulemus. Väljund ei sisalda telefoninumbrit:

```bash
z alert.get '{"output":["clock","subject","status","error"],"mediatypeids":"<ID>","sortfield":"clock","sortorder":"DESC","limit":4}' > logid/kodutoo-twilio.txt
```

`<ID>` on Twilio media type'i ID. Väljundis peab olema vähemalt üks kirje `"status":"1"`, see tähendab, et Twilio võttis sõnumi vastu.

```bash
git add konf/twilio.js logid/kodutoo-twilio.txt
git commit -m "Kodutöö: SMS Twilioga"
git push
```
