# Cilium Network Policies

Toutes les policies sont des `CiliumClusterwideNetworkPolicy` (scope cluster entier).

Le modele est : une seule policy cree le default-deny, toutes les autres utilisent `enableDefaultDeny: false` et ajoutent uniquement des regles d'autorisation.

---

## default-deny

**Fichier :** `policies/default-deny.yaml`

Policy centrale qui active le deny implicite sur tous les pods (`endpointSelector: {}`).

- Ingress autorise : trafic depuis le noeud hote (`host`)
- Egress autorise : trafic vers le noeud hote (`host`) et vers `kube-apiserver`

Tout ce qui n'est pas couvert par une autre policy allow-* est refuse.

---

## allow-kube-api

**Fichier :** `policies/allow-kube-api.yaml`

Tous les pods peuvent atteindre l'API Kubernetes.

- Egress vers `kube-apiserver` sur 6443
- Egress vers `10.25.30.48/29` sur 7445 (KubePrism — load-balancing local vers l'API)

---

## allow-kube-apiserver-webhooks

**Fichier :** `policies/allow-kube-apiserver-webhooks.yaml`

`default-deny` n'autorise l'ingress que depuis l'entite `host` (le noeud local). Avec un seul control-plane, un appel du kube-apiserver vers un webhook d'admission ou une API agregee restait toujours local au noeud et passait donc par hasard. Des qu'un deuxieme control-plane existe, cet appel peut traverser le reseau inter-noeuds (identite `remote-node`, pas `host`) et se faire bloquer silencieusement.

Cette policy autorise l'ingress depuis l'entite `kube-apiserver` (valable quel que soit le noeud source) vers les ports des webhooks/API agregees existants :

- 10250 : cert-manager-webhook, kube-prometheus-stack-admission, metrics-server (API agregee)
- 9443 : tuppr, kube-green, envoy-gateway (topology-injector)
- 9502 : longhorn admission webhook

Sans cette regle, ces appels echouent de facon intermittente selon le noeud qui traite la requete et celui qui heberge le pod cible (`context deadline exceeded`), ce qui declenche `KubeAggregatedAPIErrors`/`KubeAggregatedAPIDown` et fait echouer le dry-run des `KubernetesUpgrade`/`TalosUpgrade` de tuppr.

---

## allow-dns / allow-dns-ingress

**Fichier :** `policies/allow-dns.yaml`

- `allow-dns` : tous les pods peuvent envoyer des requetes DNS vers CoreDNS (`kube-system`, label `k8s-app: kube-dns`) sur les ports 53 UDP/TCP
- `allow-dns-ingress` : CoreDNS accepte les requetes DNS de tous les pods

---

## allow-coredns-upstream

**Fichier :** `policies/allow-coredns-upstream.yaml`

CoreDNS peut faire des requetes DNS vers n'importe quelle destination externe (`0.0.0.0/0`) sur 53 UDP/TCP. Necessaire pour la resolution des noms externes.

---

## allow-https-egress

**Fichier :** `policies/allow-https-egress.yaml`

Tous les pods peuvent faire des requetes sortantes sur le port 443. Couvre les appels vers des registres OCI, APIs externes, etc.

---

## allow-lan-ingress

**Fichier :** `policies/allow-lan-ingress.yaml`

Tous les pods acceptent du trafic entrant depuis le reseau local.

- `10.25.0.0/16` — tout le reseau home (temporaire, a restreindre)
- `10.25.200.0/24` — VLAN mgmt (permanent)

---

## allow-flux-internal

**Fichier :** `policies/allow-flux-internal.yaml`

Les pods du namespace `flux-system` peuvent communiquer entre eux (ingress et egress). Couvre la communication interne entre les controllers Flux.

---

## allow-prometheus-ingress

**Fichier :** `policies/allow-prometheus-ingress.yaml`

Prometheus (`observability`, label `app.kubernetes.io/name: prometheus`) peut scraper tous les pods sur 19 ports de metriques : 9090, 9100, 9153, 9402, 8080 (dont gatus), 8081, 9500 (longhorn-manager), 9962 (cilium-agent), 9963 (cilium-operator), 9964 (envoy-metrics), 9965 (hubble), 19001 (envoy-gateway), 7979 (external-dns), 9300 (authentik), 8443 (kube-green), 10250 (metrics-server), 80 (echo), 9115 (blackbox-exporter), 9187 (CloudNativePG).

Cette policy doit rester symetrique avec `allow-prometheus-egress` : un port present d'un seul cote laisse le scrape en timeout.

---

## allow-prometheus-egress

**Fichier :** `policies/allow-prometheus-egress.yaml`

Prometheus peut initier des connexions vers tous les endpoints du cluster sur les memes ports que `allow-prometheus-ingress`.

---

## allow-cloudnative-pg-internal

**Fichier :** `policies/allow-cloudnative-pg-internal.yaml`

L'operateur CloudNativePG (`cnpg-system`) peut joindre les instances PostgreSQL gerees sur le port 8000, utilise par leur endpoint de statut HTTPS. La policy `allow-cloudnative-pg-egress` couvre la sortie de l'operateur et cette policy couvre l'ingress des instances. Le port 9187 est autorise par les policies Prometheus pour le scraping des metriques.

---

## allow-hubble / allow-hubble-ui

**Fichier :** `policies/allow-hubble.yaml`

- `allow-hubble` : Hubble Relay (`kube-system`, label `app.kubernetes.io/name: hubble-relay`) accepte les connexions de tous les pods sur 4245
- `allow-hubble-ui` : Hubble UI peut se connecter a Hubble Relay sur 4245

---

## allow-longhorn-internal

**Fichier :** `policies/allow-longhorn-internal.yaml`

Tous les pods du namespace `longhorn-system` peuvent communiquer entre eux (ingress et egress). Couvre la replication des volumes et la communication entre les composants Longhorn.

---

## allow-envoy-gateway

**Fichier :** `policies/allow-envoy-gateway.yaml`

Trafic entrant vers les pods Envoy proxy (gateway externe et interne).

- `allow-envoy-gateway` (envoy-external) : ce Gateway n'a pas d'IP LoadBalancer, il n'est servi que depuis le cluster (tunnel Cloudflare pour le wildcard public, rathole-client pour netbird). Seuls ces deux pods du namespace `network` sont autorises en entree, sur 443 et 10443. Les ports 10080/10443 sont les ports reels du container (le service mappe 80->10080 et 443->10443 car un container ne peut pas binder < 1024 sans privileges). Accepte aussi le port 19003 depuis le subnet des noeuds (`10.25.30.0/24`) pour les readiness probes Kubelet.
- `allow-envoy-gateway-xds` (control plane) : les pods du namespace `network` peuvent atteindre le control plane Envoy Gateway sur 18000 (protocole xDS/gRPC pour la distribution de configuration).
- `allow-envoy-gateway-internal` (envoy-internal) : accepte le trafic entrant depuis `10.25.0.0/16` sur 80, 443, 10080, 10443.

---

## allow-envoy-egress

**Fichier :** `policies/allow-envoy-egress.yaml`

Tous les pods du namespace `network` (Envoy proxies) peuvent se connecter vers n'importe quel endpoint du cluster sur : 80, 443, 8000, 8080, 8443, 18000. Le port 8000 couvre l'UI Longhorn.

---

## allow-envoy-backends

**Fichier :** `policies/allow-envoy-backends.yaml`

Tous les pods du cluster acceptent du trafic entrant depuis les pods Envoy external (`network`, label `gateway.envoyproxy.io/owning-gateway-name: envoy-external`) sur : 80, 443, 8000, 8080, 8443. Le port 8000 couvre l'UI Longhorn.

---

## allow-envoy-clusterip

**Fichier :** `policies/allow-envoy-clusterip.yaml`

Tous les pods peuvent faire de l'egress vers les ports 10080 et 10443. Necessaire car le socket-LB de Cilium reecrit les connexions vers les ClusterIP Envoy (80→10080, 443→10443) avant l'evaluation des politiques d'egress — sans cette regle, la connexion serait bloquee au niveau du pod source.

---

## Policies "internal" (communication intra-namespace)

Meme forme pour toutes : les pods selectionnes acceptent l'ingress et l'egress depuis/vers les pods du meme perimetre, sans restriction de port.

| Policy | Fichier | Perimetre |
|---|---|---|
| `allow-observability-internal` | `policies/allow-observability-internal.yaml` | namespace `observability` |
| `allow-authentik-internal` | `policies/allow-authentik-internal.yaml` | namespace `authentik` |
| `allow-devtools-internal` | `policies/allow-devtools-internal.yaml` | namespace `devtools` |
| `allow-media-server-internal` | `policies/allow-media-server-internal.yaml` | namespace `media-server` |
| `allow-vaultwarden-internal` | `policies/allow-vaultwarden-internal.yaml` | namespace `vaultwarden` |
| `allow-netbox-internal` | `policies/allow-netbox-internal.yaml` | namespace `default`, label `app.kubernetes.io/instance: netbox` |
| `allow-netbox-cnpg-ingress` | `policies/allow-netbox-cnpg-ingress.yaml` | NetBox vers le primaire CNPG `netbox-db-cnpg` sur 5432 |
| `allow-paperless-internal` | `policies/allow-paperless-internal.yaml` | Paperless et Valkey, avec egress vers `paperless-db` |
| `allow-paperless-cnpg-ingress` | `policies/allow-paperless-cnpg-ingress.yaml` | Paperless vers le primaire CNPG `paperless-db` sur 5432 |
| `allow-glpi-internal` | `policies/allow-glpi-internal.yaml` | namespace `default`, label `app.kubernetes.io/instance: glpi` (nginx/php-fpm vers mariadb et valkey) |
| `allow-rackula-internal` | `policies/allow-rackula-internal.yaml` | namespace `default`, label `app.kubernetes.io/instance: rackula` (frontend nginx vers son API sur 3001) |
| `allow-netbird-internal` | `policies/allow-netbird-internal.yaml` | namespace `netbird` (server, dashboard, postgres, futurs peers operateur) |

C'est `allow-observability-internal` qui autorise Prometheus a scraper Gatus (8080) et blackbox-exporter (9115) sans que ces ports figurent dans `allow-prometheus-egress`.

---

## allow-gatus-longhorn-ingress

**Fichier :** `policies/allow-gatus-longhorn-ingress.yaml`

Gatus (`observability`) peut joindre l'UI Longhorn (`longhorn-system`, label `app: longhorn-ui`) sur 8000. La route `longhorn.${DOMAIN}` est protegee par OIDC au niveau de la gateway : une sonde non authentifiee n'atteindrait que la page de login Authentik, donc le check vise le ClusterIP.

Cilium refusant les deux sens, cette policy est le pendant obligatoire de la regle d'egress correspondante dans `allow-gatus-egress`. Prometheus n'en a pas besoin : Gatus et lui partagent le namespace `observability`.

---

## allow-homepage-widgets-ingress

**Fichier :** `policies/allow-homepage-widgets-ingress.yaml`

Pendant de `allow-homepage-egress`. Le selecteur porte sur trois namespaces a la fois (`matchExpressions` avec `operator: In` sur `media-server`, `observability`, `longhorn-system`), ce qui evite une policy par namespace cible.

Homepage interroge l'API de chaque service pour alimenter ses widgets : 7878 (radarr), 8989 (sonarr), 9696 (prowlarr), 6767 (bazarr), 8096 (jellyfin), 8080 (qbittorrent), 8265 (tdarr), 9090 (prometheus), 3000 (grafana), 8000 (longhorn-ui). Ajouter un widget demande d'ouvrir le port dans **les deux** policies.

---

## Egress vers des cibles externes

| Policy | Fichier | Source | Destination | Ports |
|---|---|---|---|---|
| `allow-asustor-egress` | `policies/allow-asustor-egress.yaml` | Prometheus | `10.25.30.1/32` (NAS) | 9100, 9633 |
| `allow-proxmox-egress` | `policies/allow-proxmox-egress.yaml` | Prometheus | `10.25.30.20/32` (hyperviseur) | 9100 |
| `allow-pve-exporter-egress` | `policies/allow-proxmox-egress.yaml` | pve-exporter | `10.25.30.20/32` (API Proxmox) | 8006 |
| `allow-blackbox-egress` | `policies/allow-blackbox-egress.yaml` | blackbox-exporter | `10.25.30.1/32` (NAS) | 8001 |
| `allow-mktxp-egress` | `policies/allow-mktxp-egress.yaml` | mktxp | `10.25.200.0/24` (VLAN mgmt) | 8728 (API Mikrotik) |
| `allow-gatus-egress` | `policies/allow-gatus-egress.yaml` | gatus | `10.25.30.0/24`, plus `longhorn-ui` en interne | ICMP echo (type 8), 53, 8006, 8000 |
| `allow-homepage-egress` | `policies/allow-homepage-egress.yaml` | homepage (`default`) |  `media-server`, `observability`, `longhorn-system`, `10.25.30.20/32`, `10.25.30.1/32` | 7878, 8989, 9696, 6767, 8096, 8080, 9090, 3000, 8000, 8006 (Proxmox), 8001 (NAS) |
| `allow-wireguard-egress` | `policies/allow-wireguard-egress.yaml` | vpn-stack (`media-server`) | `world` | 51820 UDP |
| `allow-rathole-egress` | `policies/allow-rathole-egress.yaml` | rathole-client (`network`) | `212.227.22.223/32` (VPS) + Envoy (`network`) | 2333 TCP (tunnel), 443 TCP (forward) |
| `allow-clamav-egress` | `policies/allow-clamav-egress.yaml` | clamav (`media-server`) | `world` | 80 (freshclam CVD, 443/DNS déjà globaux) |
| `allow-glpi-agent-egress` | `policies/allow-glpi-agent-egress.yaml` | glpi (`default`) | `10.25.0.0/16` (tout le LAN, futurs agents) | 62354 (GLPI-Agent httpd, inventaire distant) |
| `allow-netbird-router-egress` | `policies/allow-netbird-router-egress.yaml` | peers de routage NetBird (`netbird`, label `app.kubernetes.io/name: netbird-router`) | `10.25.0.0/16` (forward vers le LAN) + `world` | 3478 UDP (STUN), 5555 UDP, 49152-65535 UDP (hole punching) |
| `allow-netbird-authentik-db` | `policies/allow-netbird-authentik-db.yaml` | job `netbird-group-sync` (`netbird`) | postgres Authentik (`authentik`) | 5432 TCP (lecture des appartenances de groupes) |


---

## Namespaces sans policy dediee

`cert-manager`, `kube-green`, `kubernetes-replicator` et `system-upgrade` n'ont aucune policy propre. Ils fonctionnent uniquement grace aux policies a `endpointSelector: {}` qui s'appliquent a tous les pods : `default-deny` (vers l'hote et l'API), `allow-kube-api`, `allow-kube-apiserver-webhooks`, `allow-dns`, `allow-https-egress` et `allow-lan-ingress`.

Consequence pratique : ces composants peuvent joindre l'API Kubernetes, le DNS et l'exterieur en HTTPS, mais rien d'autre. Un besoin sortant sur un port different demande une policy dediee.
