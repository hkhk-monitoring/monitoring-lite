---
tags:
  - Monitooring
  - Zabbix
  - Ansible
  - Grafana
  - Praktikum
---

# Praktikum: Zabbix ja alarmid

K1-s küsis Prometheus node_exporterilt mõõdikuid. Täna paigaldad vm3-sse Zabbixi serveri, vm1-sse ja vm2-sse Zabbix agent 2 Ansible'i playbook'iga ja teed alarmi, mis saadab teate Discordi. Lõpus teed sama alarmi Grafanas Prometheuse andmetest ja võrdled kahte süsteemi.

??? abstract "Õpiväljundid"
    Pärast loengut ja praktikumi oskad:

    1. käivitada Zabbixi serveri Docker Compose'iga ja lisada veebiliideses hostid;
    2. paigaldada Zabbix agent 2 Ansible'i playbook'iga kahte masinasse nii, et teisel käivitusel on `changed=0`;
    3. eristada passiivset ja aktiivset kontrolli ühenduse algataja järgi;
    4. luua item'i ja trigger'i, tekitada probleemi ning tõendada selle tekkimist ja lahenemist;
    5. saata Zabbixi ja Grafana alarmi Discordi ilma, et webhooki aadress jõuaks repositooriumi.

<figure markdown="span">
  ![vm3-s töötavad Zabbixi server ja veebiliides; server küsib vm2 agendilt väärtusi pordil 10050, vm1 agent saadab ise serveri porti 10051](../images/k02_passiivne_aktiivne.svg)
  <figcaption>Joonis 2.6. Praktikumi ülesehitus: vm2 on passiivne ja vm1 aktiivne agent (Talvik, 2026).</figcaption>
</figure>

Esimesed osad on näidatud tervikuna, järgmised koostad ise sama mustri järgi. Näidislahendus on kokkuvolditud plokis. Ava see, kui jääd kinni või tahad oma lahendust kontrollida. Kui tuleb veateade, ava plokk, mis algab sõnaga **Kui**.

## Osa 1 · Repositoorium ja masinad

Kasutatavad versioonid on Zabbix 7.0 LTS (server ja agent 7.0.32) ja Grafana 13.2.6. Kõik käsud käivitad vm1-s, nagu K1-s.

??? note "Tabel 2.10. Kus mida teed"
    | Masin | Mis seal töötab | Mida seal teed |
    |---|---|---|
    | vm1 | repositoorium, Ansible, Zabbix agent (aktiivne) | kirjutad playbook'i, käivitad `ansible-playbook`, salvestad tõendid |
    | vm2 | Zabbix agent (passiivne), node_exporter | katsetad ketta täitumist ja masina kadu |
    | vm3 | Zabbixi server, andmebaas ja veebiliides; K1 Prometheus ja Grafana | käivitad Zabbixi Docker Compose'iga |
    | klassiarvuti | brauser | Zabbixi ja Grafana veebiliides, Discord |

Classroom 50 lingi annab juhendaja. Ava see ja klooni oma repositoorium vm1-sse:

```bash
git clone <sinu-repo-URL>
cd <repo-kaust>
ls konf zabbix logid
```

??? success "Oodatav tulemus"
    Kaustas `konf/` on `inventory.ini` ja playbook'i algus `agent.yml`, kaustas `zabbix/` on Zabbixi `compose.yaml`, kaust `logid/` on tühi.

Kontrolli ühendusi ja vm3 vaba mälu. Zabbix vajab andmebaasiga umbes 500 MB:

```bash
ssh vm2 hostname
ssh vm3 "docker ps --format '{{.Names}}'; free -h"
ansible-galaxy collection list ansible.posix
```

??? success "Oodatav tulemus"
    `vm2`, vm3 konteinerite nimed ja mälu ning kollektsiooni `ansible.posix` rida. Real `Mem:` on veerus `available` vähemalt 1 GB. Kui vähem, peata DevOps Lite'i pinu selle kausta all käsuga `docker compose stop`. K1 Prometheus ja Grafana jäävad tööle, neid on vaja osas 6.

??? warning "Kui K1 Prometheus ja Grafana ei tööta"
    Osad 2–5 töötavad ilma K1-ta. Osa 6 vajab K1 osade 4, 5 ja 7 tulemust: node_exporter vm1-s ja vm2-s ning Prometheus ja Grafana vm3-s. Tee osad 2–5, siis K1 osad 4, 5 ja 7 ([K1 praktikum](../k01/lab.md)) ja siis osa 6.

Pane kirja masinate laborivõrgu IP-aadressid:

```bash
hostname -I; ssh vm2 hostname -I; ssh vm3 hostname -I
```

Vali laborivõrgu IPv4-aadress (`192.168.…`), mitte Dockeri sisevõrgu aadress (`172.…`).

## Osa 2 · Zabbix vm3-s

Zabbix koosneb kolmest osast: andmebaas, server ja veebiliides (loengu osa 2). Starteri fail `zabbix/compose.yaml` käivitab need kolm konteinerit. Andmebaasi parool tuleb vm3 failist `.env`, mis Giti ei lähe.

```bash
ssh vm3 "mkdir -p ~/zabbix"
scp zabbix/compose.yaml vm3:zabbix/
ssh vm3
```

**Nüüd töötad vm3 terminalis.** Kui `cd` annab vea, ära käivita järgmisi käske:

```bash
cd ~/zabbix
test -e .env || (umask 077; echo "ZBX_DB_PASSWORD=$(openssl rand -hex 12)" > .env)
docker compose up -d
docker compose ps
```

`test -e .env ||` loob parooli ainult siis, kui faili `.env` veel pole. Kui teed seda teist korda, jääb vana parool ja andmebaas avaneb.

??? success "Oodatav tulemus"
    Kolm konteinerit: `postgres`, `zabbix-server` ja `zabbix-web`, olekus `Up`. Esimesel korral laadib Docker image'id alla, see võtab paar minutit.

Esimesel käivitusel loob server andmebaasi tabelid. Oota, kuni logis on rida `server #0 started`, umbes pool minutit:

```bash
docker compose logs zabbix-server | grep "server #0 started"
exit
```

**Naase vm1-sse.** Ava klassiarvuti brauseris `http://<vm3-IP>:8080`. Kasutaja on **Admin** ja parool **zabbix**. Muuda parool kohe: **User settings → Profile → Change password**.

??? warning "Kui konteiner `zabbix-web` on olekus `Created` või `Exited`"
    Vaata, miks see ei käivitunud: `ssh vm3 "cd ~/zabbix && docker compose logs zabbix-web | tail -20"`. Kui veateade on `port is already allocated`, hoiab porti 8080 mõni teine konteiner. Leia see käsuga `ssh vm3 "docker ps"` ja peata ainult see projekt tema kaustas käsuga `docker compose stop`.

??? question "Probleem *Zabbix agent is not available* hostil Zabbix server"
    Mõne minuti pärast ilmub **Monitoring → Problems** alla probleem hostil **Zabbix server**. Miks?

    ??? success "Vastus"
        Zabbix loob paigaldusel hosti **Zabbix server** template'iga, mis küsib agendilt. Server töötab konteineris ja seal agenti pole. Täna seda ei paranda, lisaülesanne 3 räägib, kuidas see käib.

## Osa 3 · Agent Ansible'i playbook'iga kahes masinas

Paigalduse põhiosa on mõlemas masinas sama ja agendi seadetes erineb ainult masina nimi. Seepärast teed paigalduse Ansible'i playbook'iga. Koostad playbook'i `konf/agent.yml` ülesannete kaupa: lisad ülesande, käivitad playbook'i ja vaatad tulemust. Starteri failis on play algus, allkirjavõtme ülesanne ja kaks EPEL-i ülesannet.

Playbook teeb järjest seda, mida Zabbixi juhend [Download and install Zabbix](https://www.zabbix.com/download?zabbix=7.0&os_distribution=alma_linux&os_version=9&components=agent_2&db=&ws=) käsitsi teeb: impordib allkirjavõtme, lisab Zabbix 7.0 hoidla, välistab EPEL-ist Zabbixi vanemad paketid, paigaldab `zabbix-agent2`, muudab seadeid, avab tulemüüris pordi ja käivitab teenuse.

??? note "Tabel 2.11. Playbook'i moodulid"
    | Moodul | Mida teeb | Parameetrid selles playbook'is |
    |---|---|---|
    | [`ansible.builtin.rpm_key`](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/rpm_key_module.html) | impordib paketihalduri allkirjavõtme | `key`, `state` |
    | [`ansible.builtin.dnf`](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/dnf_module.html) | paigaldab paketi nimest või URL-ist | `name`, `state` |
    | [`ansible.builtin.stat`](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/stat_module.html) | uurib, kas fail on olemas, midagi ei muuda | `path` |
    | [`ansible.builtin.lineinfile`](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/lineinfile_module.html) | tagab, et failis on üks kindel rida | `path`, `regexp`, `line`, `insertafter` |
    | [`ansible.posix.firewalld`](https://docs.ansible.com/ansible/latest/collections/ansible/posix/firewalld_module.html) | avab pordi firewalld-s | `port`, `permanent`, `immediate`, `state` |
    | [`ansible.builtin.service`](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/service_module.html) | käivitab teenuse ja lisab selle käivitusse | `name`, `state`, `enabled` |

Fail `konf/inventory.ini` on sama mis K1-s: vm2 SSH kaudu ja vm1 kohapeal. Read, mis algavad märgiga `# >>>`, näitavad playbook'is, kuhu iga osa ülesanne läheb. Kirjuta ülesanne märgiga rea asemele ja jäta taane samaks nagu teistel ülesannetel (neli tühikut enne `- name:`).

### 3.1 Play algus ja allkirjavõti

Ava `konf/agent.yml` VS Code'is. Real `zabbix_server:` asenda `<TÄIDA: …>` vm3 IP-aadressiga. Seda kasutavad hiljem agendi seaded.

Esimene ülesanne impordib Zabbixi allkirjavõtme. Ilma selleta keeldub `dnf` Zabbixi hoidla pakette paigaldamast, sest ei saa kontrollida, et need tulevad Zabbixilt.

???+ example "Starteris olemas: Zabbixi pakettide allkirjavõti"
    ```yaml
        - name: Zabbixi pakettide allkirjavõti
          ansible.builtin.rpm_key:
            key: https://repo.zabbix.com/RPM-GPG-KEY-ZABBIX-B5333005
            state: present
    ```

Mõtle enne käivitust läbi: kas võti on masinas juba olemas? Millest sõltub, kas ülesanne on `ok` või `changed`?

```bash
ansible-playbook -i konf/inventory.ini konf/agent.yml
```

??? success "Oodatav tulemus"
    Kui võtit masinas polnud, on ülesanne `changed`, kui oli, siis `ok`. `sudo` küsib vm1-s parooli, kui see ei ole ilma paroolita lubatud: siis lisa käsule `-K`.

### 3.2 Zabbixi hoidla

Agent ei ole AlmaLinuxi enda hoidlates, see tuleb Zabbixi hoidlast. Hoidla kirjelduse lisab masinasse pakett `zabbix-release`. Zabbixi juhend näitab selle paigaldamist käsuga `rpm -Uvh <aadress>`.

**Kuhu:** rea `# >>> Osa 3.2` asemele. Kirjuta ülesanne ise: nimi `Zabbix 7.0 hoidla`, moodul `ansible.builtin.dnf`, `name` on juhendist leitud aadress, `state: present`.

??? example "Näidislahendus: Zabbix 7.0 hoidla"
    ```yaml
        - name: Zabbix 7.0 hoidla
          ansible.builtin.dnf:
            name: https://repo.zabbix.com/zabbix/7.0/alma/9/x86_64/zabbix-release-latest-7.0.el9.noarch.rpm
            state: present
    ```

Käivita playbook. Uus ülesanne on `changed`, allkirjavõtme ülesanne `ok`.

??? warning "Kui näed `Failed to validate GPG signature`"
    `dnf` kontrollib hoidla paketi allkirja. Allkirjavõtme ülesanne peab olema enne hoidla ülesannet.

### 3.3 EPEL ilma Zabbixita

Kui masinas on EPEL-i hoidla, pakub see Zabbixi vanemat versiooni ja `dnf` võib selle valida. Starteris on kaks ülesannet, mis lisavad EPEL-i kirjeldusse rea `excludepkgs=zabbix*`. Loe need läbi: `stat` uurib, kas fail on olemas, `register` salvestab tulemuse muutujasse `epel` ja `when` jätab teise ülesande vahele, kui EPEL-i pole. Selles osas sa midagi ei lisa.

### 3.4 Agendi pakett

**Kuhu:** rea `# >>> Osa 3.4` asemele. Lisa ülesanne nimega `Agendi pakett`, mis tagab paketi olemasolu. Paketi nime leiad Zabbixi juhendi käsust `dnf install`.

??? example "Näidislahendus: agendi pakett"
    ```yaml
        - name: Agendi pakett
          ansible.builtin.dnf:
            name: zabbix-agent2
            state: present
    ```

Käivita playbook ja kontrolli: `ssh vm2 "rpm -q zabbix-agent2"`.

??? success "Oodatav tulemus"
    `zabbix-agent2-7.0.32-release2.el9.x86_64`. Kui versioon algab `6.`, tuli pakett EPEL-ist: kontrolli osa 3.3 ülesandeid.

### 3.5 Agendi seaded ja handler

Agendi konfiguratsioonifailis on vaikimisi `Server=127.0.0.1`, `ServerActive=127.0.0.1` ja `Hostname=Zabbix server`. Need kolm rida tuleb muuta (loengu osa 3). Kolme rea jaoks kirjutad ühe ülesande `loop`-iga:

```yaml
    - name: Agendi seaded
      ansible.builtin.lineinfile:
        path: /etc/zabbix/zabbix_agent2.conf
        regexp: "^{{ item.key }}="
        line: "{{ item.key }}={{ item.value }}"
      loop:
        - { key: Server, value: "{{ zabbix_server }}" }
```

**Kuhu:** seadete ülesanne rea `# >>> Osa 3.5: … seadete ülesanne` asemele, handler faili lõppu rea `# >>> Osa 3.5: … handlers-plokk` asemele.

See fragment muudab ainult seadet `Server`. Lisa loendisse ise:

- `ServerActive`, mille väärtus on samuti `zabbix_server`;
- `Hostname`, mille väärtus tuleb muutujast `inventory_hostname`. See on masina nimi inventory's (`vm1`, `vm2`) ja see peab olema sama mis veebiliideses **Host name**.

Agent loeb seaded ainult käivitumisel, seega tuleb see pärast muudatust taaskäivitada, aga ainult siis, kui fail muutus. Selleks on **handler**: ülesanne, mis käivitub play lõpus ainult siis, kui mõni teine ülesanne teda võtmesõnaga `notify` teavitab. Lisa seadete ülesandele `notify: Taaskäivita agent` ja faili lõppu plokk `handlers:` handler'iga `Taaskäivita agent`, mis kasutab moodulit `ansible.builtin.service`. Millise `state` väärtusega teenus taaskäivitub? Leia see `ansible-doc ansible.builtin.service` väljundist.

??? example "Näidislahendus: seaded ja handler"
    ```yaml
        - name: Agendi seaded
          ansible.builtin.lineinfile:
            path: /etc/zabbix/zabbix_agent2.conf
            regexp: "^{{ item.key }}="
            line: "{{ item.key }}={{ item.value }}"
          loop:
            - { key: Server, value: "{{ zabbix_server }}" }
            - { key: ServerActive, value: "{{ zabbix_server }}" }
            - { key: Hostname, value: "{{ inventory_hostname }}" }
          notify: Taaskäivita agent
    ```

    ```yaml
      handlers:
        - name: Taaskäivita agent
          ansible.builtin.service:
            name: zabbix-agent2
            state: restarted
    ```

`regexp: "^Server="` ei leia rida `ServerActive=`, sest pärast sõna `Server` peab kohe tulema `=`. Käivita playbook ja kontrolli: `ssh vm2 "sudo grep -E '^(Server|ServerActive|Hostname)=' /etc/zabbix/zabbix_agent2.conf"`.

### 3.6 Port ja teenus

**Kuhu:** rea `# >>> Osa 3.6` asemele. Passiivse kontrolli puhul küsib server agendilt väärtusi pordil 10050, seega peab see port tulemüüris lahti olema. Lisa ülesanne `Passiivse agendi port tulemüüris` moodulile `ansible.posix.firewalld` (port `10050/tcp`, kehtib kohe ja pärast taaskäivitust) ja ülesanne `Agent töötab ja käivitub koos masinaga` moodulile `ansible.builtin.service`.

??? example "Näidislahendus: port ja teenus"
    ```yaml
        - name: Passiivse agendi port tulemüüris
          ansible.posix.firewalld:
            port: 10050/tcp
            permanent: true
            immediate: true
            state: enabled

        - name: Agent töötab ja käivitub koos masinaga
          ansible.builtin.service:
            name: zabbix-agent2
            state: started
            enabled: true
    ```

??? example "Näidislahendus: kogu fail konf/agent.yml"
    ```yaml
    - name: Zabbix agent 2 jälgitavatesse masinatesse
      hosts: all
      become: true
      vars:
        zabbix_server: "192.168.125.121"   # sinu vm3 IP
      tasks:
        - name: Zabbixi pakettide allkirjavõti
          ansible.builtin.rpm_key:
            key: https://repo.zabbix.com/RPM-GPG-KEY-ZABBIX-B5333005
            state: present

        - name: Zabbix 7.0 hoidla
          ansible.builtin.dnf:
            name: https://repo.zabbix.com/zabbix/7.0/alma/9/x86_64/zabbix-release-latest-7.0.el9.noarch.rpm
            state: present

        - name: Kas EPEL on olemas
          ansible.builtin.stat:
            path: /etc/yum.repos.d/epel.repo
          register: epel

        - name: EPEL ei paku Zabbixi pakette
          ansible.builtin.lineinfile:
            path: /etc/yum.repos.d/epel.repo
            insertafter: '^\[epel\]'
            line: excludepkgs=zabbix*
          when: epel.stat.exists

        - name: Agendi pakett
          ansible.builtin.dnf:
            name: zabbix-agent2
            state: present

        - name: Agendi seaded
          ansible.builtin.lineinfile:
            path: /etc/zabbix/zabbix_agent2.conf
            regexp: "^{{ item.key }}="
            line: "{{ item.key }}={{ item.value }}"
          loop:
            - { key: Server, value: "{{ zabbix_server }}" }
            - { key: ServerActive, value: "{{ zabbix_server }}" }
            - { key: Hostname, value: "{{ inventory_hostname }}" }
          notify: Taaskäivita agent

        - name: Passiivse agendi port tulemüüris
          ansible.posix.firewalld:
            port: 10050/tcp
            permanent: true
            immediate: true
            state: enabled

        - name: Agent töötab ja käivitub koos masinaga
          ansible.builtin.service:
            name: zabbix-agent2
            state: started
            enabled: true

      handlers:
        - name: Taaskäivita agent
          ansible.builtin.service:
            name: zabbix-agent2
            state: restarted
    ```

Mõtle enne läbi: playbook lõppes edukalt ja masinaid pole vahepeal muudetud. Mida näitab `PLAY RECAP` järgmisel käivitusel? Kas handler käivitub?

```bash
ansible-playbook -i konf/inventory.ini konf/agent.yml | tee logid/a3-teine-kaivitus.txt
```

??? success "Oodatav tulemus"
    `PLAY RECAP` all on kaks rida, mõlemas `changed=0` ja `failed=0`. Handler ei käivitunud, sest seadete fail ei muutunud. Kui kuskil on `changed=1`, vaata, mis ülesanne muutis midagi ka teisel korral, ja paranda see.

Salvesta mõlema masina agendi olek tõendiks:

```bash
for h in vm1 vm2; do
  echo "== $h"
  ssh $h "systemctl is-active zabbix-agent2; rpm -q zabbix-agent2; sudo grep -E '^(Server|ServerActive|Hostname)=' /etc/zabbix/zabbix_agent2.conf"
done > logid/a3-agendid.txt
cat logid/a3-agendid.txt
```

??? success "Oodatav tulemus"
    Kummagi masina kohta `active`, paketi versioon ja kolm seadet. `Hostname` on `vm1` ja `vm2`, `Server` ja `ServerActive` on vm3 IP-aadress. Kui `ssh vm1` ei tööta, lisa vm1 failile `~/.ssh/config` nimi `vm1` aadressiga `localhost`.

## Osa 4 · Hostid ja template'id

Agent töötab, aga Zabbix ei tea veel, et neid masinaid tuleb jälgida. Host tehakse veebiliideses ja template annab sellele item'id ja trigger'id (loengu osa 5). vm2 saab passiivse ja vm1 aktiivse template'i.

Veebiliides ja **Zabbix API** kasutavad sama andmebaasi: mida teed ühes, on kohe näha teises ([Zabbix API](https://www.zabbix.com/documentation/7.0/en/manual/api)). API-t kasutatakse töökohas siis, kui hoste on palju või need tulevad skriptist. Kui veebiliides on VPN-i tõttu aeglane, tee sama vm1 terminalis: vm1 ja vm3 vaheline liiklus jääb laborivõrku.

??? example "Terminal: API ühendus (üks kord, igas uues terminalis uuesti)"
    Parooli küsib `read -rs`, see ei jää käsuajalukku. `z` on lühike funktsioon, mis saadab API-le meetodi ja parameetrid.

    ```bash
    Z=http://<vm3-IP>:8080/api_jsonrpc.php
    read -rsp 'Zabbixi Admini parool: ' ZP; echo
    TOKEN=$(curl -s -H 'Content-Type: application/json-rpc' \
      -d "{\"jsonrpc\":\"2.0\",\"method\":\"user.login\",\"params\":{\"username\":\"Admin\",\"password\":\"$ZP\"},\"id\":1}" $Z \
      | python3 -c 'import json,sys; print(json.load(sys.stdin)["result"])')
    z() { curl -s -H 'Content-Type: application/json-rpc' -H "Authorization: Bearer $TOKEN" \
      -d "{\"jsonrpc\":\"2.0\",\"method\":\"$1\",\"params\":$2,\"id\":1}" $Z; echo; }
    echo ${#TOKEN}
    ```

    ??? success "Oodatav tulemus"
        `32`, tokeni pikkus. Kui tuleb `KeyError: 'result'`, on parool vale.

=== "Veebiliides"

    **Data collection → Hosts → Create host** ([Hosti loomine](https://www.zabbix.com/documentation/7.0/en/manual/config/hosts/host)):

    - **Host name:** `vm2`. Peab olema täpselt sama mis agendi seade `Hostname`.
    - **Visible name:** `<sinu GitHubi kasutajanimi>-vm2`. Discordi kanalis on kõigi teated, selle nime järgi leiad oma.
    - **Templates:** **Linux by Zabbix agent** ja **ICMP Ping**.
    - **Host groups:** **Linux servers**.
    - **Interfaces → Add → Agent**, vm2 IP-aadress, port `10050`.
    - **Add**.

    Tee sama vm1 jaoks: **Host name** `vm1`, **Visible name** `<kasutajanimi>-vm1`, template **Linux by Zabbix agent active** ja **ICMP Ping**, liides vm1 IP-aadressiga.

=== "Terminal (API)"

    Leia template'ide ja grupi ID-d. Värskes Zabbix 7.0-s on need kõigil samad, aga kontrolli:

    ```bash
    z template.get '{"output":["templateid","name"],"filter":{"name":["Linux by Zabbix agent","Linux by Zabbix agent active","ICMP Ping"]}}'
    z hostgroup.get '{"output":["groupid","name"],"filter":{"name":["Linux servers"]}}'
    ```

    ??? success "Oodatav tulemus"
        `10001` Linux by Zabbix agent, `10343` Linux by Zabbix agent active, `10564` ICMP Ping, grupp `2` Linux servers.

    Loo kaks hosti. Asenda IP-aadressid ja kasutajanimi:

    ```bash
    z host.create '{"host":"vm2","name":"<kasutajanimi>-vm2","groups":[{"groupid":"2"}],"interfaces":[{"type":1,"main":1,"useip":1,"ip":"<vm2-IP>","dns":"","port":"10050"}],"templates":[{"templateid":"10001"},{"templateid":"10564"}]}'
    z host.create '{"host":"vm1","name":"<kasutajanimi>-vm1","groups":[{"groupid":"2"}],"interfaces":[{"type":1,"main":1,"useip":1,"ip":"<vm1-IP>","dns":"","port":"10050"}],"templates":[{"templateid":"10343"},{"templateid":"10564"}]}'
    ```

    ??? success "Oodatav tulemus"
        Kumbki käsk vastab `{"jsonrpc":"2.0","result":{"hostids":["10683"]},"id":1}`, number võib olla teine. `error` koos tekstiga `already exists` tähendab, et host on juba olemas.

    Kontrolli minuti pärast, kas väärtused tulevad, otse andmebaasist:

    ```bash
    ssh vm3 "cd ~/zabbix && docker compose exec -T postgres psql -U zabbix -c \"SELECT h.host, count(*) AS vaartusi FROM hosts h JOIN items i ON i.hostid=h.hostid JOIN history_uint v ON v.itemid=i.itemid WHERE h.host IN ('vm1','vm2') AND v.clock > extract(epoch from now())-300 GROUP BY h.host;\""
    ```

    ??? success "Oodatav tulemus"
        Mõlema hosti kohta sadu väärtusi viimase 5 minuti jooksul, proovis vm1 278 ja vm2 285.

Oota 1–2 minutit ja ava **Monitoring → Latest data**, filtris **Hosts:** `vm1` ja `vm2`.

??? success "Oodatav tulemus"
    Mõlemal hostil on kümneid ridu: *Available memory*, *CPU utilization*, *Load average (1m avg)* ja teised. **Data collection → Hosts** lehel on mõlema juures **ZBX** roheline. Kettaruumi ja võrguliideste read loob discovery-reegel, need võivad tulla hiljem.

??? warning "Kui vm2 ZBX on punane"
    Otsi agendi logist sõna `rejected`: `ssh vm2 "sudo grep rejected /var/log/zabbix/zabbix_agent2.log | tail -3"`. Seal on aadress, kust päring tuli, ja aadressid seades `Server`. Need peavad klappima. Kontrolli ka porti: `ssh vm2 "sudo firewall-cmd --list-ports"`.

??? warning "Kui vm1 andmeid ei tule"
    Otsi agendi logist `not found`: kui server ei leidnud hosti, ei klapi agendi `Hostname` veebiliidese väljaga **Host name** (ka suur- ja väiketäht loevad). Kui logis on `cannot connect`, kontrolli: `timeout 3 bash -c '</dev/tcp/<vm3-IP>/10051' && echo lahti`.

Ava **Data collection → Hosts → vm2 → Items** ja sama vm1 kohta. Vaata veergu **Type**.

??? question "Kes avab ühenduse?"
    Mis on veerus **Type** vm1 ja vm2 item'ite erinevus ja mida see ütleb selle kohta, kes ühenduse avab?

    ??? success "Vastus"
        vm2 item'id on tüübiga **Zabbix agent**: server avab ühenduse agendi porti 10050 ja küsib väärtust. vm1 item'id on tüübiga **Zabbix agent (active)**: agent küsib serverilt nimekirja ja saadab väärtused ise serveri porti 10051. Seepärast ei vaja aktiivne agent tulemüüris avatud porti.

Võrdle üht väärtust agendi enda mõõtmisega:

```bash
ssh vm2 "sudo zabbix_agent2 -t 'vm.memory.size[available]'"
```

??? success "Oodatav tulemus"
    Rida `vm.memory.size[available]  [s|2384736256]`. Väärtus on baitides, veebiliides näitab sama arvu ümardatuna, näiteks `2.22 GB`. Väike erinevus tuleb sellest, et mõõtmised tehti eri hetkel.

### 4.1 Konteinerid vm3-s

vm3-s töötavad Zabbix, Prometheus, Grafana ja DevOps Lite'i rakendus, aga vm3 ennast keegi ei jälgi. Zabbix agent 2 oskab Dockerit jälgida plugina ja valmis template'iga **Docker by Zabbix agent 2** ([Docker integration](https://www.zabbix.com/integrations/docker)): iga konteineri olek, protsessor, mälu ja trigger, kui konteiner peatub veaga.

Template'i item'id on passiivsed: server küsib vm3 agendilt pordil 10050. Server töötab samas masinas konteineris, seega tuleb päring Dockeri sisevõrgust (`172.16.0.0/12`), mitte vm3 aadressilt. vm3 agendi seadesse `Server` läheb seepärast ka see võrk. Agent loeb Dockeri andmeid soklist `/var/run/docker.sock`, mis on lubatud ainult grupile `docker`.

Lisa failis `konf/inventory.ini` vm3 kahte gruppi:

```ini
[jalgitavad]
vm2
vm1 ansible_connection=local
vm3 zabbix_server_passive=<vm3-IP>,172.16.0.0/12

[docker]
vm3
```

Muuda playbook'is seadete loendi rida `Server` nii, et vm3 saab oma väärtuse ja teised masinad endise:

```yaml
            - { key: Server, value: "{{ zabbix_server_passive | default(zabbix_server) }}" }
```

Lisa faili lõppu teine play, mis käib ainult grupi `docker` masinates:

??? example "Näidislahendus: play Dockeri jälgimiseks"
    ```yaml
    - name: Docker'i jälgimine konteinerite masinas
      hosts: docker
      become: true
      tasks:
        - name: Agent loeb Docker'i soklit
          ansible.builtin.user:
            name: zabbix
            groups: docker
            append: true
          notify: Taaskäivita agent

      handlers:
        - name: Taaskäivita agent
          ansible.builtin.service:
            name: zabbix-agent2
            state: restarted
    ```

`append: true` lisab grupi juurde ja jätab kasutaja teised grupid alles. Ilma selleta võtaks Ansible kasutajalt teised grupid ära.

```bash
ansible-playbook -i konf/inventory.ini konf/agent.yml
ssh vm3 "id zabbix; sudo grep ^Server= /etc/zabbix/zabbix_agent2.conf"
```

??? success "Oodatav tulemus"
    `PLAY RECAP` all on kolm masinat ja `failed=0`. `id` näitab gruppi `docker`, `Server=` rida lõpeb `,172.16.0.0/12`.

Loo host vm3:

=== "Veebiliides"

    **Data collection → Hosts → Create host**: **Host name** `vm3`, **Visible name** `<kasutajanimi>-vm3`, **Templates** **Linux by Zabbix agent** ja **Docker by Zabbix agent 2**, **Host groups** **Linux servers**, **Interfaces → Agent** vm3 IP, port `10050`, **Add**.

=== "Terminal (API)"

    ```bash
    z template.get '{"output":["templateid","name"],"filter":{"name":["Docker by Zabbix agent 2"]}}'
    z host.create '{"host":"vm3","name":"<kasutajanimi>-vm3","groups":[{"groupid":"2"}],"interfaces":[{"type":1,"main":1,"useip":1,"ip":"<vm3-IP>","dns":"","port":"10050"}],"templates":[{"templateid":"10001"},{"templateid":"10318"}]}'
    ```

    Docker template'i ID oli proovis `10318`.

Kahe minuti pärast vaata **Monitoring → Latest data**, host vm3, nimi `Docker`.

??? success "Oodatav tulemus"
    *Docker: Ping* on `Up (1)`, *Containers running* näitab sinu konteinerite arvu, proovis 8. Iga konteineri kohta on oma read nimega *Container /&lt;nimi&gt;: …*.

??? warning "Kui vm3 ZBX on punane või Docker: Ping on 0"
    Agendi logis `rejected` tähendab, et seades `Server` puudub Dockeri võrk. `permission denied` tähendab, et kasutaja `zabbix` pole grupis `docker` või agent pole pärast seda taaskäivitunud: `ssh vm3 "sudo systemctl restart zabbix-agent2"`.

**Katse.** Template'i trigger tekib, kui konteiner peatub veakoodiga. `docker compose stop` peatab koodiga 0 ja see ei ole viga. `docker kill` lõpetab konteineri koodiga 137, nagu juhtub siis, kui protsessil saab mälu otsa. Proovi oma proovikonteineriga, mitte töötava teenusega:

```bash
ssh vm3 "docker run -d --name proov nginx:1.27-alpine"
```

Uusi konteinereid otsib Zabbix iga 15 minuti järel. Et mitte oodata: **Data collection → Hosts → vm3 → Discovery**, märgi *Containers discovery* ja vajuta **Execute now**. Minuti pärast on **Latest data** all read *Container /proov*.

```bash
date +%T
ssh vm3 "docker kill proov"
```

??? success "Oodatav tulemus"
    Minuti jooksul on **Monitoring → Problems** all *Docker: Container /proov: Container has been stopped with error code* ja Discordi tuleb teade, kui osa 5.3 on tehtud.

Käivita konteiner uuesti ja kustuta see siis ära:

```bash
ssh vm3 "docker start proov"
ssh vm3 "docker rm -f proov"
```

## Osa 5 · Oma trigger: vaba kettaruum alla 20%

Template'is on ketta trigger'id juba olemas, aga nende piiri ja raskusastme on valinud Zabbix. Selles osas teed oma item'i ja trigger'i, tekitad probleemi ja vaatad, kuidas see laheneb.

### 5.1 Item ja trigger

=== "Veebiliides"

    **Data collection → Hosts → vm2 → Items → Create item** ([Item'i loomine](https://www.zabbix.com/documentation/7.0/en/manual/config/items/item)):

    - **Name:** `Vaba kettaruum /`
    - **Type:** **Zabbix agent**
    - **Key:** `vfs.fs.size[/,pfree]`. Kontrolli seda enne: `ssh vm2 "sudo zabbix_agent2 -t 'vfs.fs.size[/,pfree]'"`.
    - **Type of information:** **Numeric (float)**
    - **Units:** `%`
    - **Update interval:** `30s`
    - **Add**

    **Data collection → Hosts → vm2 → Triggers → Create trigger** ([Trigger'i loomine](https://www.zabbix.com/documentation/7.0/en/manual/config/triggers/trigger)):

    - **Name:** `Vaba kettaruum alla 20%`
    - **Severity:** **Warning**
    - **Expression:** `last(/vm2/vfs.fs.size[/,pfree])<20`
    - **Add**

=== "Terminal (API)"

    Item vajab hosti ja liidese ID-d:

    ```bash
    z host.get '{"output":["hostid"],"filter":{"host":["vm2"]},"selectInterfaces":["interfaceid"]}'
    ```

    Asenda vastusest `<hostid>` ja `<interfaceid>`:

    ```bash
    z item.create '{"name":"Vaba kettaruum /","key_":"vfs.fs.size[/,pfree]","hostid":"<hostid>","type":0,"value_type":0,"units":"%","delay":"30s","interfaceid":"<interfaceid>"}'
    z trigger.create '{"description":"Vaba kettaruum alla 20%","priority":2,"expression":"last(/vm2/vfs.fs.size[/,pfree])<20"}'
    ```

    `type: 0` on Zabbix agent, `value_type: 0` on arv komakohaga, `priority: 2` on Warning. Poole minuti pärast:

    ```bash
    z item.get '{"output":["name","lastvalue"],"host":"vm2","filter":{"key_":"vfs.fs.size[/,pfree]"}}'
    ```

    ??? success "Oodatav tulemus"
        `"lastvalue":"94.266557"` või sarnane: vaba ruumi protsent.

??? warning "Kui item on olekus Not supported"
    Vii hiir punase ikooni kohale ja loe veateadet. Kontrolli võtit jälgitavas masinas käsuga `sudo zabbix_agent2 -t '<võti>'`.

### 5.2 Täida ketas

Probleemi tekkimiseks peab vaba ruumi olema alla 20%. `fallocate` loob faili, mis võtab kettal ruumi kohe, ilma andmeid kirjutamata.

Enne täitmist kontrolli lähteolekut: sinu item'il on **Latest data** all värske väärtus, vaba ruumi on üle 20% ja faili `/ketas-tais` pole. Logi sisse ja arvuta, kui suur fail jätab vabaks umbes 15%:

```bash
ssh vm2
ls -l /ketas-tais
vaba=$(df --output=avail -B1 / | tail -1); kokku=$(df --output=size -B1 / | tail -1)
taida=$(( vaba - kokku * 15 / 100 ))
echo "Reserveerin $(( taida / 1024 / 1024 )) MiB"
```

??? success "Oodatav tulemus"
    `ls` ütleb `No such file or directory`. `echo` näitab positiivset arvu, laborimasinas kümneid tuhandeid megabaite, näiteks `Reserveerin 41919 MiB`.

!!! warning "Katse vähendab juurfailisüsteemi vaba ruumi"
    Tee katse ainult oma vm2-s. Ära jätka, kui `/ketas-tais` on juba olemas või kui `echo` näitas nulli või negatiivset arvu. Kui katse katkeb, kustuta ainult see fail: `sudo rm /ketas-tais`.

Pane kellaaeg kirja ja täida ketas:

```bash
date +%T
sudo fallocate -l "$taida" /ketas-tais
df -h /
```

??? success "Oodatav tulemus"
    `df` näitab veerus `Use%` umbes 85%.

Item'i intervall on 30 sekundit. Mõtle enne läbi: millal ilmub probleem **Monitoring → Problems** alla? Ava see leht ja oota.

??? success "Oodatav tulemus"
    Minuti jooksul ilmub rida, kus host on `<kasutajanimi>-vm2`, probleem *Vaba kettaruum alla 20%* ja raskusaste **Warning**. Proovis tekkis probleem 11 sekundit pärast faili loomist.

**Jäta fail veel alles.** Osas 5.3 saadad sama probleemi Discordi.

### 5.3 Teade Discordi

Zabbixis on Discordi jaoks valmis media type (loengu osa 8). Teate saatmiseks on vaja kolme seadet: media type peab olema sisse lülitatud, kasutaja profiilis peab olema Discordi meedia webhooki aadressiga ja action peab ütlema, millised probleemid välja saadetakse. Webhooki aadress kanalisse `#its-25-alarmid` on [arutelu teates](https://github.com/hkhk-automation/its25-arutelu/discussions/4). See on saladus: ära kirjuta seda faili, README-sse ega commit'i.

=== "Veebiliides"

    1. **Administration → Macros**: lisa makro `{$ZABBIX.URL}` väärtusega `http://<vm3-IP>:8080` ja **Update**. Teates on link probleemile ja Zabbix ei saada teadet, kui see makro puudub.
    2. **Alerts → Media types → Discord**: **Enabled** linnuke ja **Update**.
    3. **Users → Users → Admin → Media → Add**: **Type** **Discord**, **Send to** webhooki aadress, **Add** ja **Update**. Aadress peab algama `https://discord.com/api/webhooks/`. Kui Discord andis aadressi kujul `https://discordapp.com/…`, kirjuta `discordapp.com` asemele `discord.com`.
    4. **Alerts → Actions → Trigger actions → Report problems to Zabbix administrators**: **Enabled** linnuke ja **Update**. Action saadab teate grupi *Zabbix administrators* kasutajatele, Admin kuulub sinna.

=== "Terminal (API)"

    Webhooki aadress küsitakse `read -rs`-iga, et see ei jääks käsuajalukku:

    ```bash
    read -rsp 'Webhooki aadress: ' WH; echo
    z usermacro.createglobal '{"macro":"{$ZABBIX.URL}","value":"http://<vm3-IP>:8080"}'
    z mediatype.get '{"output":["mediatypeid","status"],"filter":{"name":["Discord"]}}'
    z action.get '{"output":["actionid","status"],"filter":{"name":["Report problems to Zabbix administrators"]}}'
    ```

    Proovis olid ID-d Discord `39`, action `3` ja kasutaja Admin `1`. Kui sinu vastuses on teised, asenda need:

    ```bash
    z mediatype.update '{"mediatypeid":"39","status":0}'
    z user.update "{\"userid\":\"1\",\"medias\":[{\"mediatypeid\":\"39\",\"sendto\":\"$WH\",\"active\":0,\"severity\":63,\"period\":\"1-7,00:00-24:00\"}]}"
    z action.update '{"actionid":"3","status":0}'
    ```

    `status: 0` tähendab sees. `severity: 63` saadab kõik raskusastmed. Saatmise tulemuse näed `z alert.get '{"output":["subject","status","error"],"sortfield":"clock","sortorder":"DESC","limit":3}'`: `status` `1` on saadetud, `2` ebaõnnestus ja `error` ütleb põhjuse.

Kui fail `/ketas-tais` on veel vm2-s, tekib järgmine probleem alles siis, kui see laheneb ja uuesti tekib. Kustuta fail ja tee see uuesti, kui probleem on lahenenud:

```bash
sudo rm /ketas-tais
```

Oota, kuni probleem on **Monitoring → Problems** all lahenenud, ja täida ketas uuesti osa 5.2 käskudega.

??? success "Oodatav tulemus"
    Discordi kanalisse `#its-25-alarmid` tuleb teade pealkirjaga *Problem: Vaba kettaruum alla 20%* ja reaga *Host: <kasutajanimi>-vm2*. Kellaaeg on Eesti aeg, sest starteri `compose.yaml` annab serverile `TZ: Europe/Tallinn`. Kui probleem laheneb, tuleb teine teade.

??? warning "Kui teadet ei tule"
    Ava **Reports → Action log**. Seal on iga saatmiskatse ja viga:

    - `URL value "{$ZABBIX.URL}" must contain a schema`: makro `{$ZABBIX.URL}` puudub või sellel pole algust `http://` (samm 1);
    - `Invalid API version`: aadress algab `discordapp.com`, kirjuta `discord.com` (samm 3);
    - `Unauthorized` või `404`: webhooki aadress on vale.

    Kui logis pole midagi, on action välja lülitatud või kasutajal Admin pole meediat. Uus saatmine tuleb alles järgmise probleemi või lahenemise korral.

### 5.4 Paranda ja tõenda

Kustuta fail ja pane kellaaeg kirja:

```bash
date +%T
sudo rm /ketas-tais
df -h /
exit
```

Oota minut ja vali **Monitoring → Problems** filtris **Show: History**. *Vaba kettaruum alla 20%* on olekus **RESOLVED**.

Zabbix hoiab template'ide seoseid ja probleeme andmebaasis. vm1 repositooriumi kaustas:

```bash
ssh vm3 "cd ~/zabbix && docker compose exec -T postgres psql -U zabbix -c \"SELECT h.host, t.host AS template FROM hosts h JOIN hosts_templates ht ON ht.hostid = h.hostid JOIN hosts t ON t.hostid = ht.templateid WHERE h.host IN ('vm1','vm2') ORDER BY 1, 2;\" -c \"SELECT name, severity, to_timestamp(clock) AS algas, to_timestamp(NULLIF(r_clock, 0)) AS lahenes FROM problem WHERE name LIKE '%kettaruum%' ORDER BY clock;\"" > logid/a5-andmebaas.txt
cat logid/a5-andmebaas.txt
```

??? success "Oodatav tulemus"
    Esimeses tabelis on `vm1` juures *ICMP Ping* ja *Linux by Zabbix agent active*, `vm2` juures *ICMP Ping* ja *Linux by Zabbix agent*. Teises tabelis on *Vaba kettaruum alla 20%*, `severity` on `2` (Warning) ja igal real on nii `algas` kui ka `lahenes`. Kui `lahenes` on tühi, oota veel minut ja käivita käsk uuesti. Andmebaas näitab aega UTC-s (`+00`), Eesti aeg on talvel kaks tundi rohkem.

??? question "Miks probleem ei tekkinud kohe?"
    Võrdle oma `date` kellaaegu tabeli veergudega `algas` ja `lahenes`. Mitu sekundit kulus ja millest see koosneb?

    ??? success "Vastus"
        Viivitus tuleb sellest, millal item toob järgmise väärtuse: intervall on 30 sekundit, seega kuni 30 sekundit pärast faili loomist. Trigger hinnatakse kohe, kui uus väärtus saabub. Teate saatmine lisab mõne sekundi.

## Osa 6 · Sama alarm Grafanas

K1-s kogus Prometheus node_exporteri mõõdikuid. Grafanal on oma alarmisüsteem, mis kasutab samu päringuid (loengu osa 7). Selles osas teed reegli *Masin ei vasta* ja saadad selle Discordi. Seda kontrollib K1 mõõdik `up`: väärtus 1 tähendab, et Prometheus sai masinalt vastuse, 0 tähendab, et ei saanud.

### 6.1 Contact point

Teates on link Grafana lehele. Grafana teeb selle oma aadressist, mis on vaikimisi `http://localhost:3000`, ja sellele lingile klõpsates ei jõua keegi Grafanani. Lisa vm3 failis `~/monitooring/compose.yaml` teenusele `grafana` keskkonnamuutuja ([Configure Grafana, root_url](https://grafana.com/docs/grafana/latest/setup-grafana/configure-grafana/#root_url)):

```yaml
    environment:
      GF_SERVER_ROOT_URL: http://<vm3-IP>:3000/
```

```bash
ssh vm3 "cd ~/monitooring && docker compose up -d grafana"
```

=== "Veebiliides"

    Ava Grafana `http://<vm3-IP>:3000`. **Alerting → Contact points → Create contact point**:

    - **Name:** `discord-its25`
    - **Integration:** **Discord**
    - **Webhook URL:** aadress [arutelu teates](https://github.com/hkhk-automation/its25-arutelu/discussions/4)
    - **Optional Discord settings → Title:** `{{ if eq .Status "firing" }}RIKE{{ else }}KORRAS{{ end }} · {{ .CommonLabels.alertname }}`
    - **Optional Discord settings → Message Content:** allolev mall. Asenda `<sinu nimi>` oma nimega ja `<sinu rida>` ühe oma lausega, näiteks `Kohv võib oodata, vm2 mitte.`

    ```text
    {{ range .Alerts }}**{{ .Labels.instance }}** {{ .Annotations.summary }}
    {{ if eq .Status "firing" }}Mida teha: {{ .Annotations.description }}{{ else }}Taastus, rike kestis {{ .EndsAt.Sub .StartsAt }}.{{ end }}
    {{ end }}_Saatis: <sinu nimi> · <sinu rida>_
    ```

    Grafana paneb pealkirja Discordi kaardile ja lingi Grafana lehele, **Message Content** tuleb kaardi kohale tavalise tekstina. `{{ range .Alerts }}` kordab rida iga rikkis masina kohta, `{{ if eq .Status "firing" }}` valib, kas kirjutada tegevus või taastumise aeg ([Notification templates](https://grafana.com/docs/grafana/latest/alerting/configure-notifications/template-notifications/)).

    - **Test** saadab proovisõnumi kanalisse. Kui see tuli, vajuta **Save contact point**.

    Seejärel **Alerting → Notification policies → Default policy → More → Edit**: **Default contact point** `discord-its25`, **Timing options → Repeat interval** `12h`, **Update default policy**. Vaikimisi kordab Grafana teadet iga 4 tunni järel seni, kuni rike kestab. Nüüd lähevad kõik selle Grafana alarmid sellesse kanalisse.

    ### 6.2 Reegel

    **Alerting → Alert rules → New alert rule** ([Create a Grafana-managed alert rule](https://grafana.com/docs/grafana/latest/alerting/alerting-rules/create-grafana-managed-rule/)):

    - **Enter alert rule name:** `<kasutajanimi> masin ei vasta`
    - **Define query and alert condition:** andmeallikas **Prometheus**, režiim **Code**, päring `up{job="node"}`. Tingimus: **IS BELOW** `1`.
    - **Add folders and labels:** uus kaust `Monitooring`, silt `raskus` = `high`.
    - **Set evaluation behavior:** uus grupp `masinad`, intervall `30s`, **Pending period** `1m`.
    - **Configure notifications:** contact point `discord-its25`.
    - **Configure notification message → Summary:** `ei vasta Prometheusele üle 1 minuti.`
    - **Configure notification message → Description:** `logi masinasse ja vaata systemctl status node_exporter. Kui ka ping ei vasta, on masin maas.`
    - **Save rule and exit**.

=== "Terminal (API)"

    Pythoni plokk teeb osade 6.1 ja 6.2 sammud ühe korraga: contact point, notification policy, kaust ja reegel ([Alerting provisioning HTTP API](https://grafana.com/docs/grafana/latest/developers/http_api/alerting_provisioning/)). Päis `X-Disable-Provenance` jätab reegli veebiliideses muudetavaks, seda on vaja osas 6.4. Parool ja webhook küsitakse `read -rs`-iga.

    ```bash
    read -rsp 'Grafana admini parool: ' GP; echo
    read -rsp 'Webhooki aadress: ' WH; echo
    export G=http://<vm3-IP>:3000 GP WH NIMI=<kasutajanimi>
    python3 - <<'EOF'
    import json, os, base64, urllib.request
    G = os.environ["G"]; A = "Basic " + base64.b64encode(("admin:" + os.environ["GP"]).encode()).decode()
    NIMI = os.environ["NIMI"]
    def g(m, p, b=None):
        r = urllib.request.Request(G + p, json.dumps(b).encode() if b is not None else None, method=m,
            headers={"Authorization": A, "Content-Type": "application/json", "X-Disable-Provenance": "true"})
        t = urllib.request.urlopen(r, timeout=30).read()
        return json.loads(t) if t else {}
    # 6.1 contact point ja notification policy
    g("POST", "/api/v1/provisioning/contact-points", {"name": "discord-its25", "type": "discord", "settings": {
        "url": os.environ["WH"],
        "title": '{{ if eq .Status "firing" }}RIKE{{ else }}KORRAS{{ end }} · {{ .CommonLabels.alertname }}',
        "message": '{{ range .Alerts }}**{{ .Labels.instance }}** {{ .Annotations.summary }}\n'
                   '{{ if eq .Status "firing" }}Mida teha: {{ .Annotations.description }}{{ else }}Taastus, rike kestis {{ .EndsAt.Sub .StartsAt }}.{{ end }}\n{{ end }}'
                   '_Saatis: ' + NIMI + '_'}})
    pol = g("GET", "/api/v1/provisioning/policies"); pol["receiver"] = "discord-its25"; pol["repeat_interval"] = "12h"
    g("PUT", "/api/v1/provisioning/policies", pol)
    # 6.2 kaust, reegel ja grupi intervall
    ds = g("GET", "/api/datasources/name/Prometheus")["uid"]
    f = g("POST", "/api/folders", {"title": "Monitooring"})["uid"]
    r = g("POST", "/api/v1/provisioning/alert-rules", {"title": NIMI + " masin ei vasta", "ruleGroup": "masinad", "folderUID": f,
        "condition": "C", "for": "1m", "noDataState": "NoData", "execErrState": "Error", "labels": {"raskus": "high"},
        "annotations": {"summary": "ei vasta Prometheusele üle 1 minuti.",
                        "description": "logi masinasse ja vaata systemctl status node_exporter. Kui ka ping ei vasta, on masin maas."},
        "notification_settings": {"receiver": "discord-its25"},
        "data": [{"refId": "A", "datasourceUid": ds, "relativeTimeRange": {"from": 300, "to": 0},
                  "model": {"refId": "A", "expr": "up{job=\"node\"}", "instant": True}},
                 {"refId": "C", "datasourceUid": "__expr__", "relativeTimeRange": {"from": 0, "to": 0},
                  "model": {"refId": "C", "type": "threshold", "expression": "A", "conditions": [{"evaluator": {"type": "lt", "params": [1]}}]}}]})
    grp = g("GET", "/api/v1/provisioning/folder/%s/rule-groups/masinad" % f); grp["interval"] = 30
    g("PUT", "/api/v1/provisioning/folder/%s/rule-groups/masinad" % f, grp)
    print("reegel", r["uid"])
    EOF
    ```

    ??? success "Oodatav tulemus"
        `reegel` ja reegli tunnus, näiteks `reegel dg66w0mkwqy9sc`. `HTTP Error 401` tähendab vale parooli, `409` või `already exists` seda, et contact point või kaust on juba olemas: siis tee ülejäänu veebiliideses.

    Kontrolli reegli olekut:

    ```bash
    curl -s -u "admin:$GP" $G/api/prometheus/grafana/api/v1/rules | python3 -c 'import json,sys; [print(r["name"], r["state"]) for g in json.load(sys.stdin)["data"]["groups"] for r in g["rules"]]'
    ```

??? success "Oodatav tulemus"
    Reeglite loendis on reegel olekus **Normal**. Ava see: iga masina kohta on eraldi rida, sest päring annab iga target'i kohta oma tulemuse.

### 6.3 Masina kadu

Mõtle enne läbi: reegli intervall on 30 sekundit ja ootamise aeg 1 minut. Kui kaua võtab pärast node_exporteri peatamist, enne kui teade tuleb?

```bash
date +%T
ssh vm2 "sudo systemctl stop node_exporter"
```

Vaata **Alerting → Alert rules** all oma reeglit iga poole minuti järel.

??? success "Oodatav tulemus"
    Proovis oli vm2 rida poole minuti pärast olekus **Pending** ja umbes 1,5 minuti pärast **Alerting**. Siis tuli Discordi teade pealkirjaga `RIKE · <kasutajanimi> masin ei vasta`, kaardi kohal vm2 aadress, kirjeldus ja tegevus ning sinu nimi. vm1 rida jäi olekusse **Normal**.

Käivita node_exporter uuesti ja vaata, kuidas olek muutub:

```bash
date +%T
ssh vm2 "sudo systemctl start node_exporter"
```

??? success "Oodatav tulemus"
    Minuti jooksul on rida jälle **Normal** ja Discordi tuleb teade `KORRAS · <kasutajanimi> masin ei vasta` koos rikke kestusega.

### 6.4 Sinu teade

Öösel loeb teadet keegi, kes ärkas just üles ja ei tea, mida sa päeval seadistasid. Vaata kanalis `#its-25-alarmid` oma ja kahe kaaslase teadet ning paranda oma reegli **Description** ja contact point'i **Message Content** nii, et teade vastab kolmele küsimusele:

- mis katki läks ja millises masinas;
- kui kaua see on kestnud;
- mida esimesena teha, üks käsk või samm.

Soovi korral jäta alles oma rida. Kuiv sysadmin-huumor on lubatud, kaaslaste nimesid ja isiklikke andmeid teatesse ei kirjuta. Kontrolli muudatust uuesti osa 6.3 katsega.

??? question "Milline teade on hea?"
    Võrdle kanalis kolme teadet: millise järgi saaks tegutseda ilma Grafanat avamata?

    ??? success "Vastus"
        Hea teade ütleb masina, rikke ja esimese tegevuse. Kui teade ütleb ainult „FIRING“ ja reegli nime, peab lugeja avama Grafana ja uurima. Loengu osa 9: igale teatele peab järgnema tegevus.

Salvesta reegel repositooriumisse faili `konf/grafana-reegel.yaml`:

=== "Veebiliides"

    **Alerting → Alert rules**, oma reegli real **More → Export**, vorming **YAML**, **Copy code**. Loo vm1 repositooriumis fail `konf/grafana-reegel.yaml` ja kleebi sisu sinna.

=== "Terminal (API)"

    ```bash
    U=$(curl -s -u "admin:$GP" $G/api/v1/provisioning/alert-rules | python3 -c 'import json,sys; print(json.load(sys.stdin)[0]["uid"])')
    curl -s -u "admin:$GP" "$G/api/v1/provisioning/alert-rules/$U/export?format=yaml" > konf/grafana-reegel.yaml
    ```

Ekspordis on reegel ja contact point'i nimi, webhooki aadressi seal pole. Kontrolli seda:

```bash
grep -c "discord.com/api/webhooks" konf/grafana-reegel.yaml
```

??? success "Oodatav tulemus"
    `0`. Kui arv on suurem, eemalda aadress failist enne commit'i.

??? question "Zabbix või Grafana?"
    Võrdle osa 5 ja osa 6 alarmi: kust tulevad andmed, kuidas on kirjas tingimus, mis hoiab ära teate lühikese piigi korral ja kuhu on salvestatud webhooki aadress?

    ??? success "Vastus"
        Zabbix saab väärtuse agendilt ja trigger'i avaldis on `last(...)<20`. Grafana saab väärtuse Prometheuse päringust ja tingimus on päringu kõrval. Lühikese piigi korral hoiab teate ära Grafanas ootamise aeg (pending period), Zabbixis avaldise funktsioon, näiteks `min(...,5m)`. Webhooki aadress on mõlemas süsteemis tema enda andmebaasis, repositooriumis seda ei ole.

??? note "Kontrollnimekiri"
    - [ ] Mõlema masina agenditeenus töötab ja mõlema hosti väärtused uuenevad.
    - [ ] Katsefail `/ketas-tais` on eemaldatud ja ketta trigger on olekus OK.
    - [ ] node_exporter töötab vm2-s ja Grafana reegel on olekus Normal.
    - [ ] Discordi kanalisse jõudsid Zabbixi ja Grafana teated.
    - [ ] Tõendifailid `logid/a3-teine-kaivitus.txt`, `logid/a3-agendid.txt` ja `logid/a5-andmebaas.txt` on olemas.
    - [ ] Repositooriumis ei ole webhooki aadressi ega paroole.

## Töö esitamine

Repositooriumis on playbook `konf/agent.yml`, Grafana reegel `konf/grafana-reegel.yaml` ja tõendid kaustas `logid/`. Vaata `git status` väljund enne lisamist läbi.

```bash
git status
git add README.md konf logid
git commit -m "K2: Zabbix agent, trigger ja alarmid"
git push
```

Tulemuse näed Classroom 50-s.

Agendid ja Zabbix jäävad tööle, K3-s on neid vaja. Kui pead Zabbixi peatama, kasuta `docker compose stop`. `docker compose down -v` kustutab andmebaasi koos kõigi hostide ja trigger'itega.

## Lisaülesanded

??? example "1 · Kes avab ühenduse"
    Sulge port 10050 mõlemas masinas ajutiselt: `ansible all -i konf/inventory.ini -b -m ansible.builtin.command -a "firewall-cmd --remove-port=10050/tcp"`. Mõtle enne läbi, kumma hosti väärtused lakkavad uuenemast. Oota 4–5 minutit ja vaata **Latest data** ning **Monitoring → Problems**. Seejärel käivita playbook uuesti: milline ülesanne on `changed` ja miks? Masina tegeliku oleku erinevust playbook'is kirjeldatud olekust nimetatakse **triiviks**.

??? example "2 · Hüsterees"
    Kui vaba ruum kõigub 20% ümber, võib probleem iga uue väärtusega kord tekkida ja kord laheneda. Ava oma trigger, vali **OK event generation: Recovery expression** ja kirjuta `last(/vm2/vfs.fs.size[/,pfree])>25` ([hüsterees](https://www.zabbix.com/documentation/7.0/en/manual/config/triggers/expression#hysteresis)). Täida ketas nii, et vaba jääb 15%, ja oota probleemi. Seejärel vähenda faili nii, et vaba jääb 22%:

    ```bash
    kokku=$(df --output=size -B1 / | tail -1); vaba=$(df --output=avail -B1 / | tail -1)
    uus=$(( $(stat -c %s /ketas-tais) - (kokku * 22 / 100 - vaba) ))
    sudo truncate -s "$uus" /ketas-tais
    df -h /
    ```

    Mis olekus on probleem ja miks? Lõpus kustuta fail ja kontrolli, et probleem lahenes.

??? example "3 · Agent ka vm3-sse"
    Host **Zabbix server** on punane, sest serveri konteineris agenti pole. Lisa vm3 inventory'sse ja käivita playbook. Muuda hosti **Zabbix server** liidese IP vm3 IP-ks. Kas ZBX läheb roheliseks? Server töötab konteineris ja tema päring tuleb Dockeri võrgust. Millise aadressi pead lisama seadesse `Server` (vihje: `docker network inspect zabbix_default`)?

??? example "4 · Grafana reegel failina"
    K1-s lisasid andmeallika failiga. Tee sama alarmireegliga: pane osa 6 ekspordi fail vm3-s kausta, mille Grafana loeb kaustast `/etc/grafana/provisioning/alerting`, ja lisa see kaust `compose.yaml`-is Grafana teenusele ([Provision alerting resources](https://grafana.com/docs/grafana/latest/alerting/set-up/provision-alerting-resources/file-provisioning/)). Contact point'i webhooki aadress tuleb keskkonnamuutujast, mille väärtus on vm3 failis `.env`.
