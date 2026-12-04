---
tags:
  - Loeng
  - Monitooring
  - Zabbix
  - Grafana
---

# Loeng: Zabbix ja alarmid

K1-s küsis Prometheus vm3-st iga 15 sekundi järel node_exporterilt mõõdikud ja Grafana näitas neid töölaual. Töölauda keegi kogu aeg ei vaata: kui ketas öösel täitub, peab keegi sellest teada saama. Täna paigaldad teise levinud monitooringusüsteemi, Zabbixi, kirjutad sellele reegli, mis otsustab, millal on probleem, ja paned sama reegli tööle ka Grafanas Prometheuse andmetest. Mõlemad saadavad teate kursuse Discordi kanalisse. Läbiv küsimus on: **kuidas saab administraator teada, et vm2 ketas hakkab täis saama, enne kui teenus seisma jääb?**

??? abstract "Õpiväljundid"
    Pärast loengut ja praktikumi oskad:

    - selgitada Zabbixi osi: agent, server, andmebaas ja veebiliides ning item, trigger ja template;
    - paigaldada Zabbix agent 2 Ansible'i playbook'iga ja selgitada selle kolme põhiseadet;
    - eristada passiivset ja aktiivset kontrolli ühenduse algataja järgi;
    - kirjutada trigger'i avaldise ning valida raskusastme ja taastumise tingimuse;
    - luua Grafanas alarmireegli Prometheuse päringust ning selgitada olekuid Normal, Pending ja Alerting;
    - saata teate Discordi nii, et webhooki aadress ei satu repositooriumisse;
    - hinnata, kas alarm on hea: kas sellele järgneb tegevus ja kas see ei tule liiga tihti.

## 1. Exporter ja agent

K1-s avaldas node_exporter mõõdikud aadressil `/metrics` ja Prometheus käis neid ise küsimas. Exporter ei tea midagi serverist ega piiridest: see ainult vastab. Kõik otsused, mida koguda ja mida väärtustega teha, on Prometheuse seadetes.

Zabbixis töötab jälgitavas masinas **agent**. Agent mõõdab jälgitavas masinas samu näitajaid: protsessor, mälu, kettaruum, teenused. Erinevus on selles, et agent saab serverilt teada, mida mõõta ja kui tihti, ja võib väärtused ka ise serverisse saata. Seadistus on Zabbixi serveri veebiliideses ning agendi failis on ainult see, kuidas serveriga ühendust võtta.

Mõlemad on **whitebox**-monitooring: andmed tulevad jälgitavast masinast. **Blackbox**-kontroll kontrollib süsteemi väljastpoolt, näiteks kas masin vastab pingile või kas leht avaneb. Ping võib olla korras, kuigi ketas on täis. Seepärast on vaja mõlemat vaadet ([Application monitoring: black box vs white box](https://dev.to/rafaeljcamara/application-monitoring-black-box-vs-white-box-32ij)).

<figure markdown="span">
  ![Zabbix server vm3-s pingib vm2 väljast ja saab vastuse jah; vm2 sees loeb Zabbix agent 2 protsessorit, mälu ja ketast ning teatab, et ketas on peaaegu täis](../images/k02_ping_agent.svg)
  <figcaption>Joonis 2.1. Ping kontrollib masinat väljastpoolt (blackbox), agent mõõdab masinas (whitebox) (Talvik, 2026).</figcaption>
</figure>

Zabbixil on kaks agenti. Vanem [Zabbix agent](https://www.zabbix.com/documentation/7.0/en/manual/concepts/agent) on kirjutatud C-s. Uuem [Zabbix agent 2](https://www.zabbix.com/documentation/7.0/en/manual/concepts/agent2) on kirjutatud Go-s ja oskab pluginatega jälgida ka Dockerit, PostgreSQL-i ja MySQL-i. Masina põhinäidud on mõlemal samad. Kursusel kasutad Zabbix agent 2 programmi.

??? question "Kontrolli ennast"
    K1-s seadistasid Prometheuse failis `prometheus.yml`, milliseid masinaid küsida. Kus on Zabbixis kirjas, milliseid väärtusi masinalt koguda?

    ??? success "Vastus"
        Zabbixi serveris: hostile seotud template ja item'id on serveri andmebaasis ja neid muudetakse veebiliideses. Agendi failis on ainult serveri aadressid ja hosti nimi.

## 2. Zabbixi osad

Zabbix on kõik-ühes süsteem. **Server** kogub väärtused, hindab reegleid ja saadab teated. **Andmebaas** (praktikumis PostgreSQL) hoiab seadeid ja kogutud väärtusi. **Veebiliides** on koht, kus hoste lisad, reegleid kirjutad ja graafikuid vaatad. Praktikumis töötavad need kolm vm3-s Docker Compose'iga, Prometheuse ja Grafana kõrval. Agent paigaldatakse jälgitavatesse masinatesse vm1 ja vm2.

Veebiliideses on igal jälgitaval masinal **host**, millel on item'id, trigger'id ja template'id:

- **item** on ühe kogutava väärtuse seadistus: mida mõõta, millise võtmega ja kui tihti;
- **trigger** on avaldis, mis otsustab kogutud väärtuste põhjal, kas on probleem;
- **template** on korduskasutatav mall, mis annab hostile korraga kümneid item'eid ja trigger'eid.

Töökohas on Zabbixi pinus veel osi, mida praktikumis ei kasuta ([Zabbix components](https://www.zabbix.com/documentation/7.0/en/manual/concepts)):

??? note "Tabel 2.1. Zabbixi pinu"
    | Osa | Mida teeb | Praktikumis |
    |---|---|---|
    | server | kogub väärtused, hindab trigger'eid, saadab teated | vm3, konteiner |
    | andmebaas | hoiab seadeid ja kogutud väärtusi (PostgreSQL või MySQL) | vm3, konteiner |
    | veebiliides | hostid, template'id, graafikud, probleemid | vm3, port 8080 |
    | agent 2 | kogub väärtusi jälgitavas masinas | vm1 ja vm2 |
    | proxy | kogub väärtused kauges võrgus, näiteks teises kontoris, ja saadab need serverile ühe ühendusega | ei |
    | SNMP, HTTP, ICMP | andmed seadmetelt, kuhu agenti ei saa panna: võrguseadmed, printerid, veebilehed | ICMP Ping template |

### Zabbix: enne, praegu ja edasi

**Mis oli enne.** Alexei Vladishev tegi Zabbixi 2001. aastal oma töökoha sisemiseks seireks ja avaldas esimese stabiilse versiooni 1.0 aastal 2004. 2005. aastal tekkis selle ümber ettevõte Zabbix, mille peakontor on Riias ([Wikipedia](https://en.wikipedia.org/wiki/Zabbix), [About Zabbix](https://www.zabbix.com/about)). Tarkvara on avatud lähtekoodiga ja tasuta, ettevõte teenib toe, koolituste ja pilveteenusega. Alates versioonist 7.0 on litsents AGPLv3.

**Mis on praegu.** Zabbixil on **LTS-versioonid** (long-term support), mida toetatakse viis aastat ([Life cycle](https://www.zabbix.com/life_cycle_and_release_policy)). Ettevõtted kasutavad tavaliselt LTS-i ja uuendavad korra paari aasta jooksul.

??? note "Tabel 2.2. Zabbixi LTS-versioonid"
    | Versioon | Ilmus | Mis lisandus |
    |---|---|---|
    | 6.0 LTS | veebruar 2022 | serveri **HA-klaster**: mitu serverit, üks aktiivne, teised ootel |
    | 7.0 LTS | juuni 2024 | **proxy-grupid**: kui proxy kaob, võtab tema hostid üle teine; litsents AGPLv3. Praktikumis kasutad seda |
    | 8.0 LTS | november 2026 | OpenTelemetry mõõdikud, logid ja jäljed, ClickHouse ajaloo hoidmiseks, MCP-server AI-agentidele |

Praktikumis on 7.0, sest see on toetatud LTS ja selle peal on juhend proovitud. 8.0 on värske ja enamik ettevõtteid ootab enne uuendamist esimesed parandused ära.

**Suur paigaldus.** Laboris on üks server ja kaks masinat. Ettevõttes on sadu või tuhandeid hoste mitmes asukohas ja server ei tohi olla ainus rikkekoht:

```mermaid
flowchart LR
  subgraph K1["kontor Tartus"]
    A1[agendid] --> P1[proxy 1]
    A1 -.-> P2[proxy 2]
  end
  subgraph K2["andmekeskus Tallinnas"]
    S1[server, aktiivne]
    S2[server, ootel]
    DB[(andmebaas)]
    W[veebiliides]
  end
  P1 --> S1
  P2 --> S1
  S1 --> DB
  S2 -.-> DB
  W --> DB
```

- **Proxy** kogub väärtused oma asukohas ja saadab need serverile ühe ühendusega. Kui ühendus serveriga katkeb, hoiab proxy andmed alles ja saadab hiljem ([Proxies](https://www.zabbix.com/documentation/7.0/en/manual/distributed_monitoring/proxies)).
- **Proxy-grupp** (7.0): kui üks proxy kaob, jagatakse tema hostid grupi teistele proxy'dele ([Proxy load balancing and high availability](https://www.zabbix.com/documentation/7.0/en/manual/distributed_monitoring/proxies/ha)).
- **HA-klaster** (6.0): mitu serverit kasutavad sama andmebaasi, üks töötab ja teised ootavad. Kui aktiivne server kaob, võtab ootel server töö üle ([High availability](https://www.zabbix.com/documentation/7.0/en/manual/concepts/server/ha)).

**Zabbix Cloud.** Kes serverit ise hallata ei taha, saab Zabbixi teenusena: ettevõte haldab serverit, andmebaasi ja uuendusi, klient paigaldab ainult agendid või proxy oma võrku ([Zabbix Cloud](https://www.zabbix.com/cloud)). Sama valik on igal tööriistal: oma server annab kontrolli, teenus säästab haldusaega ja maksab kuutasu.

**Kuhu läheb.** 8.0 kirjeldab Zabbix ise sõnadega „kus monitooring kohtub jälgitavusega“: lisaks mõõdikutele logid ja jäljed OpenTelemetry kaudu ning AI-agendid, mis küsivad Zabbixilt rikke põhjust ([What's new in 8.0](https://www.zabbix.com/whats_new_8_0)). Sama suund on Grafanal (osa 7): üks koht mõõdikutele, logidele ja jälgedele.

**Dokumentatsioon.** Zabbixi juhend on versiooni järgi: [zabbix.com/documentation/7.0](https://www.zabbix.com/documentation/7.0/en/manual). Vali aadressis alati oma versioon, sest menüüd ja seaded muutuvad. Valmis template'id ja integratsioonid (ka Discord) on lehel [Integrations](https://www.zabbix.com/integrations).

??? note "Tabel 2.3. Prometheus ja Zabbix samade küsimuste kaudu"
    | Küsimus | Prometheus (K1) | Zabbix (K2) |
    |---|---|---|
    | Mis töötab jälgitavas masinas | exporter, näiteks node_exporter | Zabbix agent 2 |
    | Kes avab ühenduse | alati server | server või agent, sõltub item'i tüübist |
    | Kus on kirjas, mida koguda | `prometheus.yml` failis | serveri andmebaasis, veebiliideses |
    | Kus väärtused hoitakse | Prometheuse aegridade andmebaas | relatsiooniline andmebaas (PostgreSQL) |
    | Kes otsustab, et on probleem | alarmireegel (Prometheuses või Grafanas) | trigger |
    | Kes saadab teate | Alertmanager või Grafana | Zabbixi server, action ja media type |

## 3. Agendi kolm seadet

Agent tuleb Zabbixi ametlikust paketihoidlast. AlmaLinux 9 jaoks lisatakse hoidla kirjeldus ja allkirjavõti, millega `dnf` kontrollib, et pakett tuleb Zabbixilt ([Download and install Zabbix](https://www.zabbix.com/download?zabbix=7.0&os_distribution=alma_linux&os_version=9&components=agent_2&db=&ws=)). Kui masinas on EPEL-i hoidla, pakub see Zabbixi vanemaid pakette. Seepärast lisatakse EPEL-i kirjeldusse rida `excludepkgs=zabbix*`.

Agendi seaded on failis `/etc/zabbix/zabbix_agent2.conf`. Enamik ridu on kommentaarid, praktikumis muudad kolme ([agent 2 parameetrid](https://www.zabbix.com/documentation/7.0/en/manual/appendix/config/zabbix_agent2)).

??? note "Tabel 2.4. Agendi kolm põhiseadet"
    | Seade | Mida tähendab | Praktikumis |
    |---|---|---|
    | `Server` | aadressid, kust agent lubab endalt küsida (passiivne kontroll) | vm3 IP |
    | `ServerActive` | server, kuhu agent ise andmeid saadab (aktiivne kontroll) | vm3 IP |
    | `Hostname` | nimi, millega agent end serverile tutvustab | `vm1` või `vm2` |

`Hostname` peab olema täpselt sama mis veebiliideses hosti väli **Host name**, ka suur- ja väiketähed. Kui need erinevad, ei leia server hosti üles ja aktiivse agendi andmed jäävad vastu võtmata.

Zabbixi server töötab vm3-s Dockeri konteineris. Konteinerist väljuva ühenduse lähteaadressiks saab Dockeri vaikimisi võrgus vm3 enda aadress. Seepärast on seades `Server` vm3 laborivõrgu IP-aadress. Kui agent päringu tagasi lükkab, on tegelik lähteaadress agendi logis `/var/log/zabbix/zabbix_agent2.log` real `connection from ... rejected`.

Agendi paigaldus on igas masinas sama, erineb ainult `Hostname`. Seepärast paigaldad agendi Ansible'i playbook'iga nagu K1-s node_exporteri: `Hostname` tuleb muutujast `inventory_hostname` ja teine käivitus annab `changed=0`.

??? question "Kontrolli ennast"
    Agent töötab, aga vm1 aktiivse kontrolli väärtused ei uuene. Mida võrdled agendi failis ja veebiliideses? Kust otsid rida, mis sinu oletust kinnitab?

    ??? success "Vastus"
        Võrdle agendi seadet `Hostname` veebiliidese hosti väljaga **Host name** ja kontrolli, et `ServerActive` on vm3 IP. Agendi logis `/var/log/zabbix/zabbix_agent2.log` on rida, kus server ütleb, et sellist hosti ei leitud.

## 4. Passiivne ja aktiivne kontroll

Agent saab andmed serverile anda kahel viisil. Vahe on selles, kes avab ühenduse.

<figure markdown="span">
  ![Zabbix server vm3-s küsib vm2 passiivselt agendilt item'i väärtust pordil 10050; vm1 aktiivne agent avab ise ühenduse serveri porti 10051 ja saadab väärtused](../images/k02_passiivne_aktiivne.svg)
  <figcaption>Joonis 2.2. Passiivse kontrolli puhul avab ühenduse server jälgitava masina porti 10050, aktiivse kontrolli puhul agent serveri porti 10051 (Talvik, 2026).</figcaption>
</figure>

**Passiivne kontroll** (passive check): agent ootab pordil 10050, server küsib iga item'i kohta eraldi ja agent vastab. Jälgitava masina tulemüüris peab port 10050 olema lahti. See on sama mudel nagu K1-s, kus Prometheus küsis node_exporterilt.

**Aktiivne kontroll** (active check): agent küsib serverilt, milliseid item'eid temalt oodatakse, mõõdab ise ja saadab väärtused serveri porti 10051. Jälgitavas masinas ei pea avama ühtegi sissetulevat porti.

??? note "Tabel 2.5. Passiivne ja aktiivne kontroll"
    | | Passiivne | Aktiivne |
    |---|---|---|
    | Kes avab ühenduse | server | agent |
    | Port | 10050 jälgitavas masinas | 10051 serveris |
    | Seade agendi failis | `Server` | `ServerActive`, `Hostname` |
    | Template | *Linux by Zabbix agent* | *Linux by Zabbix agent active* |
    | Sobib, kui | server pääseb masinani | masin on NAT-i või tulemüüri taga ja server sinna ei pääse |

Üks agent oskab mõlemat korraga, viisi määrab item'i tüüp template'is. Praktikumis seod ühe masina passiivse ja teise aktiivse template'iga, et näeksid erinevust: kui sulged mõlemas masinas pordi 10050, lakkavad uuenemast ainult passiivse hosti väärtused.

??? question "Kontrolli ennast"
    Kooli serverid on tulemüüri taga ja väljast ühendusi sisse ei lubata. Zabbixi server on pilves. Kumba kontrolli kasutad ja miks?

    ??? success "Vastus"
        Aktiivset. Agent avab ise ühenduse pilves oleva serveri porti 10051, sissetulevat ühendust kooli tulemüüri läbi pole vaja.

## 5. Template ja item'i võti

Template *Linux by Zabbix agent* annab hostile protsessori, mälu, ketaste, võrguliideste ja protsesside item'id ning trigger'id. Kettad ja võrguliidesed leiab template ise üles, neid ei pea ükshaaval lisama ([Linuxi template'id](https://www.zabbix.com/integrations/linux)). Kui muudad template'is ühte trigger'it, kehtib muutus kõigil sellega seotud hostidel.

<figure markdown="span">
  ![Template Linux by Zabbix agent on seotud passiivse hostiga vm2, template Linux by Zabbix agent active aktiivse hostiga vm1; uus server saab ühe neist](../images/k02_template.svg)
  <figcaption>Joonis 2.3. Template annab item'id ja trigger'id kõigile seotud hostidele (Talvik, 2026).</figcaption>
</figure>

Iga item'i taga on võti, mis ütleb agendile, mida mõõta ([Zabbix agent items](https://www.zabbix.com/documentation/7.0/en/manual/config/items/itemtypes/zabbix_agent)).

??? note "Tabel 2.6. Agendi item'ide võtmed"
    | Võti | Mida tagastab | K1 vaste |
    |---|---|---|
    | `system.cpu.load[all,avg1]` | 1 minuti koormus | `node_load1` |
    | `vm.memory.size[available]` | rakendustele saadaval mälu baitides | `node_memory_MemAvailable_bytes` |
    | `vfs.fs.size[/,pfree]` | juurfailisüsteemi vaba ruum protsentides | `node_filesystem_avail_bytes` jagatud suurusega |
    | `agent.ping` | 1, kui agent vastab | `up` |

Võtit saab kontrollida masinas kohapeal, enne kui item'i veebiliideses lood:

```bash
sudo zabbix_agent2 -t 'vfs.fs.size[/,pfree]'
```

Rea lõpus on väärtuse tüüp ja väärtus, näiteks `[s|71.420543]`. Vale võtme korral on väljundis `ZBX_NOTSUPPORTED` koos põhjusega. See kontroll näitab ainult, et agent oskab väärtust anda. Kas server selle kätte saab, näed veebiliideses **Monitoring → Latest data**.

## 6. Trigger, raskusaste ja taastumine

Trigger'i tingimus on [avaldis](https://www.zabbix.com/documentation/7.0/en/manual/config/triggers/expression), milles on funktsioon, host, item'i võti ja võrdlus:

```text
last(/vm2/vfs.fs.size[/,pfree])<20
```

`last()` võtab viimase väärtuse. Kui vm2 juurfailisüsteemis on vaba ruumi alla 20%, läheb trigger olekusse PROBLEM. Kui väärtus on jälle 20 või rohkem, läheb trigger olekusse OK ja probleem saab märke RESOLVED. Avaldis töötab ainult siis, kui hostil on sama võtmega item. Template kogub kettaruumi teiste võtmetega, seepärast lood selle item'i praktikumis ise.

<figure markdown="span">
  ![Agent loeb vaba kettaruumi, item toob väärtuse iga 30 sekundi järel, trigger võrdleb seda piiriga 20 ja probleem tekib ning laheneb](../images/k02_item_trigger.svg)
  <figcaption>Joonis 2.4. Agent annab väärtuse, item salvestab selle, trigger võrdleb seda piiriga. Väärtused on illustratiivsed (Talvik, 2026).</figcaption>
</figure>

Igal trigger'il on [raskusaste](https://www.zabbix.com/documentation/7.0/en/manual/config/triggers/severity) (severity), mille järgi otsustatakse, kes teate saab ja kui kiiresti. Reageerimisajad tabelis on kursuse näidiskokkulepe, iga ettevõte paneb need ise paika.

??? note "Tabel 2.7. Raskusastmed ja kursuse näidiskokkulepe"
    | Raskusaste | Tähendus | Näide |
    |---|---|---|
    | Information | teadmiseks | operatsioonisüsteemi versioon muutus |
    | Warning | vaata tööpäeva jooksul | vaba kettaruumi alla 20% |
    | Average | lahenda täna | teenus taaskäivitub korduvalt |
    | High | lahenda kohe | masin ei vasta |
    | Disaster | ettevõtte töö seisab | e-pood ei tööta |

Kui väärtus kõigub piiri ümber (19, 21, 19, 21), tekib ja laheneb probleem iga uue väärtusega ning iga kord tuleb teade. Selle vastu on [taastumise avaldis](https://www.zabbix.com/documentation/7.0/en/manual/config/triggers/expression#hysteresis) (recovery expression): probleem tekib alla 20% juures, aga laheneb alles üle 25%. Seda nimetatakse **hüstereesiks**. Veebiliideses vali trigger'i juures **OK event generation: Recovery expression**.

<figure markdown="span">
  ![Vasakul ainult 20% piir, väärtus kõigub 19 ja 21 vahel ning probleem tekib ja laheneb mitu korda; paremal laheneb probleem alles üle 25%](../images/k02_hysterees.svg)
  <figcaption>Joonis 2.5. Ilma taastumise avaldiseta tekib ja laheneb probleem iga kõikumisega. Väärtused on illustratiivsed (Talvik, 2026).</figcaption>
</figure>

??? question "Kontrolli ennast"
    Kirjuta avaldis, mille täitumisel tekib probleem, kui vm1 1 minuti koormus on üle 4.

    ??? success "Vastus"
        `last(/vm1/system.cpu.load[all,avg1])>4`

## 7. Sama alarm Grafanas Prometheuse andmetest

K1-s jõudsid node_exporteri mõõdikud Prometheusesse ja Grafana näitas neid. Grafanal on oma alarmisüsteem ([Grafana Alerting](https://grafana.com/docs/grafana/latest/alerting/)), mis kasutab samu päringuid. Ketta reegel on PromQL-is see päring, mille K1-s kirjutasid:

```text
100 * node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}
```

**Alarmireegel** (alert rule) koosneb päringust, tingimusest (näiteks `< 20`), hindamise intervallist ja ootamise ajast (pending period). Grafana hindab reeglit iga intervalli järel ja iga päringu tulemuse rea kohta eraldi, seega on vm1 ja vm2 kaks eraldi alarmi.

Reeglil on kolm põhiolekut. **Normal**: tingimus ei kehti. **Pending**: tingimus kehtib, aga vähem aega, kui ootamise aeg nõuab. **Alerting**: tingimus on kehtinud kogu ootamise aja ja Grafana saadab teate. Ootamise aeg hoiab ära teated lühikestest piikidest: protsessor võib mõne sekundi olla 100%, kui käivitub suur programm. Liiga pikk ootamise aeg teeb teate hiljaks.

Teate saatmiseks on Grafanas kaks seadet. **Contact point** ütleb, kuhu teade läheb, näiteks Discordi webhook. **Notification policy** ütleb siltide järgi, milline reegel millise contact point'i kasutab. Zabbixis on samad osad nimedega **media type** (kuidas saata) ja **action** (millal ja kellele saata).

??? note "Tabel 2.8. Zabbixi trigger ja Grafana reegel"
    | | Zabbix | Grafana |
    |---|---|---|
    | Andmed | agendi item | Prometheuse päring |
    | Tingimus | trigger'i avaldis | reegli tingimus, näiteks `< 20` |
    | Lühikese piigi filter | avaldise funktsioon, näiteks `min(...,5m)` | ootamise aeg (pending period) |
    | Olekud | OK, PROBLEM | Normal, Pending, Alerting |
    | Kuhu teade läheb | media type ja action | contact point ja notification policy |

Miks sama alarm kahes kohas? Töökohas on sageli mõlemad: Zabbix jälgib servereid ja võrguseadmeid, Prometheus konteinereid ja rakendusi. Praktikumis näed, et mõte on sama: väärtus, piir, aeg ja kanal.

??? question "Kontrolli ennast"
    Reegli ootamise aeg on 5 minutit. Tingimus kehtib 4 minutit, siis 30 sekundit mitte, siis jälle 4 minutit. Kas teade tuleb?

    ??? success "Vastus"
        Ei. Kui tingimus lakkab kehtimast, läheb reegel tagasi olekusse Normal ja ootamise aeg algab otsast.

### Grafana pinu

Grafana Labsil on lisaks töölauale veel kolm tööriista ja nende esitähtedest tuleb nimi **LGTM**: **Loki** logide jaoks, **Grafana** töölaua ja alarmide jaoks, **Tempo** jälgede jaoks ja **Mimir** mõõdikute pikaajaliseks hoidmiseks ([Grafana LGTM](https://grafana.com/oss/)). Kõik neli on avatud lähtekoodiga ja Grafana näitab nende andmeid ühel töölaual.

??? note "Tabel 2.9. Grafana pinu kursusel"
    | Osa | Mis see on | Kus kursusel |
    |---|---|---|
    | Grafana | töölaud ja alarmid | K1, K2 |
    | Loki | logid, sildid nagu Prometheusel | K3 Elasticu kõrval |
    | Tempo | päringu teekond ehk jäljed | K4 Jaegeri kõrval |
    | Mimir | Prometheuse mõõdikud aastate kaupa ja paljudest klastritest | ainult nimena: kolme masinaga laboris seda vaja ei ole |

Prometheus hoiab mõõdikuid ühes masinas ja vaikimisi 15 päeva. Kui klastreid on kümneid ja andmeid on vaja aastaid, saadab Prometheus need edasi Mimirile. Laboris piisab Prometheusest.

## 8. Teade Discordi ja saladus

Zabbix ja Grafana saadavad teate Discordi **webhooki** kaudu. Webhook on kanali seadetes tehtud aadress kujul `https://discord.com/api/webhooks/<id>/<token>`. Token on aadressi sees, seega on kogu aadress saladus: kes seda teab, saab kanalisse postitada ilma Discordi kontota. Kursuse kanali `#its-25-alarmid` webhooki aadress on [arutelu teates](https://github.com/hkhk-automation/its25-arutelu/discussions/4).

Zabbixis on valmis media type **Discord** ([Discord webhook integration](https://www.zabbix.com/integrations/discord)). Selle kasutamiseks on vaja kolme sammu: media type'is on aadress, kasutaja profiilis on meedia ja action ütleb, millised probleemid teatena välja lähevad. Grafanas on aadress contact point'i seadetes.

Mõlemas süsteemis on aadress andmebaasis, repositooriumisse see ei lähe. Kui seadistad Grafanat failidega nagu K1-s andmeallikat, loeb fail aadressi keskkonnamuutujast ja muutuja väärtus on ainult vm3-s olevas failis `.env`, mis on failis `.gitignore`.

??? question "Kontrolli ennast"
    Webhooki aadress jõudis kogemata repositooriumisse. Kas piisab, kui kustutad selle failist ja teed uue commit'i?

    ??? success "Vastus"
        Ei. Aadress jääb Giti ajalukku. Webhook tuleb Discordis kustutada ja teha uus, siis on vana aadress kasutu.

## 9. Hea alarm

Iga teade katkestab kellegi tööd või und. Kui teateid on palju ja enamik ei nõua tegevust, hakatakse neid eirama ja oluline teade jääb märkamata. Google'i SRE raamatu peatükk [Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/) ja Prometheuse juhend [Alerting](https://prometheus.io/docs/practices/alerting/) annavad samad soovitused:

- teata **sümptomist**, mida kasutaja tunneb (leht ei avane, vastus on aeglane), ja ära teata igast võimalikust põhjusest;
- igale teatele peab järgnema tegevus, muidu sobib see töölaua paneeliks;
- piir ja ootamise aeg valitakse nii, et lühike piik ei tekita teadet, aga püsiv probleem jõuab teateni enne, kui midagi katki läheb;
- raskusaste ütleb, kas teade ootab hommikuni või äratab valvaja kohe.

Ketta reegel on hea näide: vaba ruumi alla 20% annab aega tegutseda enne, kui teenus seisma jääb, ja tegevus on selge, leia, mis ruumi võtab.

??? question "Kontrolli ennast"
    1. Kumb on parem alarm: „protsessori kasutus üle 80%“ või „veebilehe vastus aeglasem kui 2 sekundit“?
    2. Passiivse kontrolli väärtused ei uuene, aktiivse omad uuenevad. Mida kontrollid kõigepealt?
    3. Mis vahe on raskusastmetel Warning ja High?

    ??? success "Vastused"
        1. Teine: see näitab sümptomit, mida kasutaja tunneb. Kõrge protsessori kasutus võib olla normaalne, kui lehed avanevad kiiresti.
        2. Kas jälgitava masina port 10050 on tulemüüris lahti ja kas seades `Server` on vm3 IP.
        3. Warning ootab tööpäeva jooksul, näiteks ketas täitub. High nõuab kohest tegevust, näiteks masin ei vasta.

??? abstract "Kokkuvõte"
    | Mõiste | Lühidalt |
    |---|---|
    | agent | töötab jälgitavas masinas ja annab väärtused Zabbixi serverile |
    | `Server`, `ServerActive`, `Hostname` | agendi kolm põhiseadet; `Hostname` = hosti nimi veebiliideses |
    | passiivne kontroll | server avab ühenduse agendi porti 10050 |
    | aktiivne kontroll | agent avab ühenduse serveri porti 10051 |
    | item, template | üks kogutav väärtus; mall, mis annab hostile item'id ja trigger'id |
    | trigger | avaldis ja raskusaste; taastumise avaldis hoiab ära kõikumise |
    | Grafana alarmireegel | päring, tingimus, ootamise aeg; olekud Normal, Pending, Alerting |
    | contact point, media type | kuhu ja kuidas teade läheb; webhooki aadress on saladus |
    | hea alarm | sümptom, tegevus, mõistlik piir ja aeg |
