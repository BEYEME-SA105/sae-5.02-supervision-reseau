# Documentation Réseau - SAE 5.02 Supervision Réseau

Cette documentation décrit l'environnement réseau final du projet. Il remplace la première configuration en mode Accès par pont (192.168.1.x), abandonnée car les VM partageaient alors le réseau physique de l'hôte. Le plan d'adressage initial du cahier des charges (`192.168.50.x`) est conservé.

## Environnement
- **Hyperviseur :** VirtualBox sur macOS
- **Utilisateur d'administration :** `jojo` (sur les 3 VM)
- **Réseau du lab :** réseau interne VirtualBox `SAE502-LAN`, isolé de l'hôte et du réseau physique
- **Sous-réseau :** `192.168.50.0/24` (masque `255.255.255.0`)
- **Passerelle sur le réseau du lab :** aucune. La sortie Internet passe uniquement par la carte NAT.

## Cartes réseau de chaque VM

| Carte | Mode VirtualBox | Rôle |
| :--- | :--- | :--- |
| Adaptateur 1 | NAT | Accès Internet (apt, téléchargements Docker et node_exporter) |
| Adaptateur 2 | Réseau interne `SAE502-LAN` | Réseau du lab : SSH, Ansible, métriques, alertes |

Ansible, Prometheus et Grafana communiquent uniquement via le réseau interne.

## Plan d'adressage

| Machine | Système | Interface NAT | Interface lab | IP lab (fixe) |
| :--- | :--- | :--- | :--- | :--- |
| **VM1** | Kali Linux | `eth0` (DHCP) | `eth1` [à vérifier] | **`192.168.50.10`** |
| **VM2** | Ubuntu Server | `enp0s3` (DHCP) | `enp0s8` [à vérifier] | **`192.168.50.20`** |
| **VM3** | Ubuntu Server | `enp0s3` (DHCP) | `enp0s8` [à vérifier] | **`192.168.50.30`** |

Réseau Docker interne sur VM2 : `supervision_net`, `172.20.0.0/24`
- Prometheus : `172.20.0.10`
- Grafana : `172.20.0.20`
- Alertmanager : `172.20.0.30`

## Configuration appliquée

### Ubuntu Server (VM2 et VM3) via Netplan
Seule la carte du lab reçoit une IP fixe, sans passerelle, pour que la route par défaut reste celle du NAT. Fichier `/etc/netplan/99-lab.yaml` (permissions `600`), puis `sudo netplan apply` :

    network:
      version: 2
      ethernets:
        enp0s8:
          dhcp4: false
          addresses: [192.168.50.20/24]   # 192.168.50.30/24 sur VM3

### Kali Linux via NetworkManager

    nmcli con add type ethernet ifname eth1 con-name sae502 \
      ipv4.method manual ipv4.addresses 192.168.50.10/24
    nmcli con up sae502

## Accès aux services
- SSH et Ansible : VM1 vers VM2 et VM3, port 22, authentification par clé (utilisateur `jojo`).
- Grafana depuis le Mac : redirection de port VirtualBox sur VM2 (adaptateur NAT), `127.0.0.1:3000` vers `3000`. Interface accessible sur `http://localhost:3000`.
- Métriques : Prometheus (VM2) collecte node_exporter sur VM3, `192.168.50.30:9100`.
- Ports exposés sur VM2 : 9090 (Prometheus), 3000 (Grafana), 9093 (Alertmanager).

## Validation
- `ping` croisé entre VM1, VM2 et VM3 sur le réseau `192.168.50.0/24`.
- Accès Internet par le NAT : `ping 8.8.8.8` et `sudo apt update` sur chaque VM.
- `ansible all -m ping` : succès sur VM2 et VM3.
- remarque ; l'interface reseau NAT a toujours tendance a s'éteindre, pour la rallumer tape : sudo nmcli device connect eth0

