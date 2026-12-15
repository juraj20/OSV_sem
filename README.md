# Multi-VPS Cloud Infrastructure & Observability Stack (OSV Semestrálny projekt)

Tento projekt demonštruje návrh, nasadenie, zabezpečenie a centralizovaný monitoring distribuovanej infraštruktúry na dvoch virtuálnych serveroch (VPS) v prostredí **Oracle Cloud Free Tier**. Uzly sú prepojené šifrovanou mesh VPN sieťou **Tailscale** a všetky služby sú kontajnerizované pomocou **Docker Compose**.

---

# ČASŤ I: Úvod, architektúra a bezpečnostný návrh

## 1. Architektúra systému

Infraštruktúra je logicky aj výkonovo rozdelená na dva nezávislé uzly s operačným systémom **Ubuntu 22.04 LTS**, aby sa predišlo preťaženiu pamäte (limit 1 GB RAM na inštanciu) a oddelil sa monitoring od samotných aplikačných služieb:

```text
                    +---------------------------------------+
                    |      Tailscale Mesh VPN (WireGuard)   |
                    |   Šifrovaná privátna sieť 100.x.x.x   |
                    +-------------------+-------------------+
                                        |
              +-------------------------+-------------------------+
              |                                                   |
              v                                                   v
+-----------------------------------+               +-----------------------------------+
|      VPS 1: Monitoring Node       |               |     VPS 2: Application Node       |
|   Tailscale IP: 100.72.191.75     |               |   Tailscale IP: 100.108.54.125    |
+-----------------------------------+               +-----------------------------------+
| - Prometheus (metriky)            |               | - Pi-hole (DNS ad-blocker, host)  |
| - Grafana (vizualizácia & logy)   |               | - FileBrowser (osobný cloud)      |
| - Loki & Promtail (zber logov)    |               | - Uptime Kuma v2 (alerting)       |
| - Node Exporter (systémové dáta)  |               | - Promtail & Node Exporter        |
+-----------------------------------+               +-----------------------------------+
```

### Štruktúra repozitára


```text
.
├── OSV_sem/                        # Konfigurácia pre VPS 1 (Monitoring Node)
│   ├── docker-compose.yaml
│   ├── prometheus/
│   │   └── prometheus.yaml
│   └── promtail/
│       └── promtail.yaml
│   └── loki/
│       └── loki.yaml
├── OSV_sem2/                       # Konfigurácia pre VPS 2 (Application Node)
│   ├── docker-compose.yaml
│   └── promtail/
│       └── promtail.yaml
├── .gitignore
└── README.md
```


---

## 2. Prehľad nasadených služieb

### VPS 1 – Monitoring & Observability (`100.72.191.75`)

| Služba | Port (Tailscale) | Účel |
| :--- | :--- | :--- |
| **Grafana** | `3000` | Centralizované dashboardy systémových metrík (node-exporter) a prehliadanie kontajnerových logov. |
| **Prometheus** | `9090` | Časovo-radová databáza zbierajúca metriky z oboch uzlov cez šifrovaný VPN tunel. |
| **Loki** | `3100` | Agregácia a indexácia logov zo všetkých Docker kontajnerov z oboch serverov. |
| **Promtail** | interný | Agent čítajúci lokálne Docker logy na VPS 1 a odosielajúci ich do Loki. |
| **Node Exporter** | `9100` | Export hardvérových metrík (CPU, RAM, disk, sieť) pre Prometheus. |

### VPS 2 – Aplikačné služby & Alerting (`100.108.54.125`)

| Služba | Port (Tailscale) | Účel |
| :--- | :--- | :--- |
| **Pi-hole** | `53` (DNS), `8080` (Web) | Sieťový DNS filter reklám a trackerov pre zariadenia pripojené v Tailscale sieti. |
| **FileBrowser** | `8085` | Webový správca súborov slúžiaci ako súkromné cloudové úložisko. |
| **Uptime Kuma v2** | `3001` | Aktívne sledovanie dostupnosti služieb naprieč oboma servermi s notifikáciami pri výpadku. |
| **Promtail** | interný | Agent zbierajúci logy z kontajnerov VPS 2 a odosielajúci ich cez Tailscale do Loki (`100.72.191.75:3100`). |
| **Node Exporter** | `9100` | Export hardvérových metrík VPS 2 pre centrálny Prometheus na VPS 1. |

---

## 3. Bezpečnostný model a Firewall

Infraštruktúra uplatňuje princíp **Zero Public Exposure** (žiadna aplikačná ani monitorovacia služba nie je dostupná z verejného internetu):

1. **Oracle Cloud Security List:** Na úrovni cloudovej siete je povolený len prichádzajúci SSH prístup (`TCP 22`) a UDP komunikácia pre WireGuard/Tailscale.
2. **Väzba portov na Tailscale IP:** V `docker-compose.yaml` sú mapované porty viazané priamo na privátnu Tailscale IP adresu servera (napr. `"100.108.54.125:8085:80"`), čím sa zabraňuje obídeniu firewallu zo strany Dockeru.
3. **Hostiteľský firewall (`iptables` + `netfilter-persistent`):**
   * Povolená prevádzka na rozhraní `tailscale0` (`ts-input`) a Docker bridge sieťach (`br-+`).
   * Všetka ostatná nevyžiadaná prichádzajúca prevádzka z verejného rozhrania je na konci reťazca `INPUT` zamietnutá (`REJECT`).
   * Pravidlá sú uložené perzistentne pomocou `sudo netfilter-persistent save`.
4. **Správa citlivých údajov:** Heslá (napr. `PIHOLE_PASSWORD`, `GRAFANA_ADMIN_PASSWORD`) sú oddelené v lokálnych `.env` súboroch, ktoré sú vylúčené zo správy verzií cez `.gitignore`.

---

---

# ČASŤ II: Praktické vypracovanie, konfigurácie a ukážky

## 4. Postup nasadenia a riešenie technických výziev

### Krok 1: Vytvorenie cloudových inštancií, príprava OS a VPN siete

1. **Vytvorenie a nastavenie VPS v Oracle Cloud:**
   * Prihlásenie do konzoly **Oracle Cloud Infrastructure (OCI)** a vytvorenie dvoch nezávislých virtuálnych serverov (*Compute Instances*) v rámci programu *Always Free*.
   * Výber operačného systému z oficiálneho obrazu **`Canonical-Ubuntu-22.04-2026.11.05-0`**.
   * Konfigurácia hardvérového profilu (*Shape*) na **`VM.Standard.E2.1.Micro` (1 OCPU, 1 GB RAM)**, vygenerovanie SSH kľúčov pre bezpečný prístup a nastavenie sieťových pravidiel (*Security List*).
2. **Prihlásenie cez SSH, inštalácia Dockeru a nastavenie oprávnení (`usermod`):**

   ```bash
   # Inštalácia Dockeru a pridanie používateľa do skupiny docker (práca bez sudo)
   curl -fsSL https://get.docker.com | sh
   sudo usermod -aG docker $USER
   newgrp docker
   ```
3. **Inštalácia a prepojenie uzlov cez Tailscale VPN:**
   * Po nainštalovaní klienta a spustení `sudo tailscale up` terminál vygeneruje unikátny autorizačný odkaz (`https://login.tailscale.com/a/...`).
   * Otvorením odkazu vo webovom prehliadači a prihlásením sa do účtu Tailscale sa každý server autorizuje do privátnej mesh siete (*tailnet*) a automaticky získa statickú privátnu IP adresu z rozsahu `100.64.0.0/10` (`100.72.191.75` pre VPS 1 a `100.108.54.125` pre VPS 2).

   ```bash
   curl -fsSL https://tailscale.com/install.sh | sh
   sudo tailscale up
   sudo systemctl enable docker tailscaled
   ```
4. **Izolácia DNS na serveroch (riešenie cyklickej závislosti):** Aby VPS uzly nepoužívali kontajnerový Pi-hole ako svoj systémový DNS resolver pri štarte systému:

   ```bash
   sudo tailscale set --accept-dns=false
   ```
5. **Nastavenie hostiteľského firewallu (`iptables`):**

   ```bash
   sudo iptables -I INPUT 1 -i tailscale0 -j ACCEPT
   sudo iptables -I INPUT 1 -i docker0 -j ACCEPT
   sudo iptables -I INPUT 1 -i br-+ -j ACCEPT
   sudo netfilter-persistent save
   ```

### Krok 2: Optimalizácia pre 1 GB RAM (`mem_limit`)

Vzhľadom na hardvérové obmedzenie profilu `VM.Standard.E2.1.Micro` (1 GB RAM) boli všetkým kontajnerom pridelené pevné pamäťové limity (`mem_limit`) a politika `restart: unless-stopped`. Tým sa zabránilo zásahom Linux OOM Killera a zabezpečila stabilita celého stacku.

### Krok 3: Riešenie sieťových konfliktov (Pi-hole & Uptime Kuma)

* **Pi-hole (`network_mode: host`):** Pre zachovanie viditeľnosti jednotlivých klientov (namiesto prekladu cez Docker NAT) a obídenie konfliktu so systémovým `systemd-resolved` na porte `53` bol Pi-hole nakonfigurovaný v režime `host` s viazaním priamo na Tailscale rozhranie (`listen-address=100.108.54.125;bind-interfaces`) a webovým portom `8080`.
* **Interná dostupnosť pre Uptime Kuma:** Keďže Uptime Kuma beží v izolovanej Docker bridge sieti (`172.18.0.0/16`) a Pi-hole v režime `host`, komunikácia bola presmerovaná na bránu Docker siete (`http://172.18.0.1:8080/admin/login`).

---

## 5. Vytvorenie konfiguračných súborov (Kódy)

### 5.1 VPS 1 – Monitoring Stack (`~/OSV_sem/OSV_sem/`)

Na **VPS 1** vytvoríme pracovný priečinok `mkdir -p ~/OSV_sem/OSV_sem`, prejdeme doň (`cd ~/OSV_sem/OSV_sem`) a vytvoríme nasledujúce konfiguračné súbory:

#### `OSV_sem/docker-compose.yaml`

```yaml
services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    restart: unless-stopped
    mem_limit: 256m
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus-data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.retention.time=7d'
    ports:
      - "100.72.191.75:9090:9090"

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    restart: unless-stopped
    mem_limit: 256m
    environment:
      - GF_SECURITY_ADMIN_USER=${GRAFANA_ADMIN_USER:-admin}
      - GF_SECURITY_ADMIN_PASSWORD=${GRAFANA_ADMIN_PASSWORD}
    volumes:
      - grafana-data:/var/lib/grafana
    ports:
      - "100.72.191.75:3000:3000"
    depends_on:
      - prometheus
      - loki

  loki:
    image: grafana/loki:latest
    container_name: loki
    restart: unless-stopped
    mem_limit: 200m
    ports:
      - "100.72.191.75:3100:3100"
    volumes:
      - loki-data:/loki

  promtail:
    image: grafana/promtail:latest
    container_name: promtail
    restart: unless-stopped
    mem_limit: 96m
    volumes:
      - /var/lib/docker/containers:/var/lib/docker/containers:ro
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ./promtail-config.yaml:/etc/promtail/config.yml:ro
    command: -config.file=/etc/promtail/config.yml
    depends_on:
      - loki

  node-exporter:
    image: prom/node-exporter:latest
    container_name: node-exporter
    restart: unless-stopped
    mem_limit: 48m
    network_mode: host
    pid: host
    volumes:
      - /:/host:ro,rslave
    command:
      - '--path.rootfs=/host'
      - '--web.listen-address=100.72.191.75:9100'

volumes:
  prometheus-data:
  grafana-data:
  loki-data:
```

#### `OSV_sem/prometheus/prometheus.yml`

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'vps1-monitoring-node'
    static_configs:
      - targets: ['100.72.191.75:9100']
        labels:
          instance: 'VPS-1-Monitoring'

  - job_name: 'vps2-application-node'
    static_configs:
      - targets: ['100.108.54.125:9100']
        labels:
          instance: 'VPS-2-Applications'
```

#### `OSV_sem/promtail/promtail.yaml`

```yaml
server:
  http_listen_port: 9080
  grpc_listen_port: 0

positions:
  filename: /tmp/positions.yaml

clients:
  - url: http://loki:3100/loki/api/v1/push

scrape_configs:
  - job_name: docker
    docker_sd_configs:
      - host: unix:///var/run/docker.sock
        refresh_interval: 5s
    relabel_configs:
      - source_labels: ['__meta_docker_container_name']
        regex: '/(.*)'
        target_label: 'container'
```

#### `OSV_sem/loki/loki.yaml`

```yaml
auth_enabled: false

server:
  http_listen_port: 3100

common:
  instance_addr: 127.0.0.1
  path_prefix: /loki
  storage:
    filesystem:
      chunks_directory: /loki/chunks
      rules_directory: /loki/rules
  replication_factor: 1
  ring:
    kvstore:
      store: inmemory

schema_config:
  configs:
    - from: 2024-01-01
      store: tsdb
      object_store: filesystem
      schema: v13
      index:
        prefix: index_
        period: 24h
```



---

### 5.2 VPS 2 – Application & Alerting Stack (`~/OSV_sem/OSV_sem2/`)

Na **VPS 2** vytvoríme pracovný priečinok `mkdir -p ~/OSV_sem/OSV_sem2`, prejdeme doň (`cd ~/OSV_sem/OSV_sem2`) a vytvoríme nasledujúce konfiguračné súbory:

#### `OSV_sem2/docker-compose.yaml`

```yaml
services:
  pihole:
    container_name: pihole
    image: pihole/pihole:latest
    restart: unless-stopped
    mem_limit: 128m
    network_mode: host
    environment:
      TZ: 'Europe/Bratislava'
      FTLCONF_webserver_api_password: '${PIHOLE_PASSWORD}'
      FTLCONF_webserver_port: '8080'
      FTLCONF_dns_listeningMode: 'single'
      FTLCONF_dns_interface: 'tailscale0'
    volumes:
      - './etc-pihole:/etc/pihole'
      - './etc-dnsmasq.d:/etc/dnsmasq.d'

  filebrowser:
    container_name: filebrowser
    image: filebrowser/filebrowser:latest
    restart: unless-stopped
    mem_limit: 96m
    ports:
      - "100.108.54.125:8085:80"
    volumes:
      - ./cloud-files:/srv
      - ./filebrowser-data:/database

  uptime-kuma:
    container_name: uptime-kuma
    image: louislam/uptime-kuma:2
    restart: unless-stopped
    mem_limit: 256m
    ports:
      - "100.108.54.125:3001:3001"
    volumes:
      - ./uptime-kuma-data:/app/data

  promtail:
    container_name: promtail
    image: grafana/promtail:latest
    restart: unless-stopped
    mem_limit: 64m
    volumes:
      - /var/lib/docker/containers:/var/lib/docker/containers:ro
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ./promtail.yaml:/etc/promtail/config.yml:ro
    command: -config.file=/etc/promtail/config.yml

  node-exporter:
    container_name: node-exporter
    image: prom/node-exporter:latest
    restart: unless-stopped
    mem_limit: 48m
    network_mode: host
    pid: host
    volumes:
      - /:/host:ro,rslave
    command:
      - '--path.rootfs=/host'
      - '--web.listen-address=100.108.54.125:9100'
```

#### `OSV_sem2/promtail.yaml`

```yaml
server:
  http_listen_port: 9080
  grpc_listen_port: 0

positions:
  filename: /tmp/positions.yaml

clients:
  - url: http://100.72.191.75:3100/loki/api/v1/push

scrape_configs:
  - job_name: docker-vps2
    docker_sd_configs:
      - host: unix:///var/run/docker.sock
        refresh_interval: 5s
    relabel_configs:
      - source_labels: ['__meta_docker_container_name']
        regex: '/(.*)'
        target_label: 'container'
      - target_label: 'host'
        replacement: 'VPS-2-Applications'
```

### 5.3 Spustenie kontajnerov na oboch serveroch

Po vytvorení konfiguračných súborov (a nastavení `.env` v nasledujúcom kroku) sa všetky služby na oboch serveroch spustia na pozadí príkazom:

```bash
docker compose up -d
```

---

## 6. Konfigurácia premenných prostredia (`.env`) a overenie prevádzky

Na oboch uzloch sú citlivé prístupové údaje oddelené v lokálnych `.env` súboroch mimo repozitára:

```bash
# VPS 1 (~/OSV_sem/OSV_sem/.env) – prihlasovacie údaje pre Grafanu
cat << 'EOF' > .env
GRAFANA_ADMIN_USER=admin
GRAFANA_ADMIN_PASSWORD=tvoje_silne_heslo
EOF

# VPS 2 (~/OSV_sem/OSV_sem2/.env) – heslo pre webové rozhranie Pi-hole
cat << 'EOF' > .env
PIHOLE_PASSWORD=tvoje_silne_heslo
EOF

# Spustenie alebo aktualizácia služieb na pozadí (na oboch VPS)
docker compose up -d

# Kontrola stavu a reálnej spotreby RAM / CPU
docker ps
docker stats --no-stream
```

---

## 7. Konfigurácia vo webových rozhraniach a verzovanie v Gite

### 7.1 Prepojenie služieb vo webových administráciách (Post-Deployment)

Po spustení kontajnerov boli jednotlivé služby prepojené cez ich webové rozhrania:

* **Grafana (`http://100.72.191.75:3000`):**
  * Pridané zdroje dát (*Data Sources*): **Prometheus** (`http://prometheus:9090`) a **Loki** (`http://loki:3100`).
  * Importované komunitné dashboardy pre monitoring oboch Linux uzlov naraz (ID **1860** – *Node Exporter Full* a ID **3662** – *Prometheus 2.0 Overview*).
* **Uptime Kuma (`http://100.108.54.125:3001`):**
  * Vytvorené HTTP(s) a TCP/Ping monitory pre všetky kľúčové služby na oboch serveroch (Grafana, Prometheus, Loki, Pi-hole cez internú bránu `172.18.0.1:8080`, FileBrowser).
  * Nakonfigurované aktívne upozornenia (*Notifications*) cez discord, pri nedostupnosti ktorejkoľvek služby.
* **Tailscale Admin Console & Pi-hole (`http://100.108.54.125:8080/admin`):**
  * V Tailscale DNS nastavený Pi-hole (`100.108.54.125`) ako globálny nameserver so zapnutým *Override DNS servers* pre klientské zariadenia.
  * V Pi-hole aktivované blocklisty na filtrovanie reklám a sledovacích domén v celej VPN sieti.
* **FileBrowser (`http://100.108.54.125:8085`):**
  * Zmena predvoleného administrátorského hesla a overenie nahrávania a sťahovania súborov v súkromnom úložisku.

### 7.2 Zabezpečenie a záloha konfigurácie na GitHub (`.gitignore` & `sparse-checkout`)

Aby sa na GitHub neodoslali heslá ani lokálne dáta kontajnerov, v koreni repozitára je nastavený súbor `.gitignore`:

```text
.env
*.db
*.sqlite
etc-pihole/
etc-dnsmasq.d/
cloud-files/
filebrowser-data/
uptime-kuma-data/
prometheus-data/
grafana-data/
loki-data/
```

Každý VPS uzol pracuje nad svojou časťou repozitára prostredníctvom `git sparse-checkout` (`OSV_sem/` na VPS 1 a `OSV_sem2/` na VPS 2) a zmeny sa bezpečne zálohujú cez GitHub Personal Access Token:

```bash
git add docker-compose.yaml
git commit -m "Update service configuration"
git pull --rebase
git push
```
---

### 8. Správa služieb, kontrola stavu a logov

Základné príkazy pre prevádzku a diagnostiku v priečinkoch `~/OSV_sem/OSV_sem` (VPS 1) a `~/OSV_sem/OSV_sem2` (VPS 2):

```bash
# Zobrazenie stavu bežiacich kontajnerov
docker compose ps

# Sledovanie živých logov všetkých alebo vybranej služby
docker compose logs -f
docker compose logs -f pihole

# Kontrola aktuálnej spotreby RAM a CPU
docker stats --no-stream

# Reštartovanie služieb (napr. po úprave konfigurácie)
docker compose restart

# Zastavenie a opätovné spustenie celého stacku
docker compose down
docker compose up -d
```

---
