# Suivi de l'idempotence — SAE 5.02

## Rôle common

- **Date du test :** 27 octobre 2026
- **Playbook :** `playbooks/01_common.yml`
- **Machine testée :** Kali Linux

### Première exécution
- `ok=5`
- `changed=1`
- `unreachable=0`
- `failed=0`

Le cache APT a été mis à jour. Aucun échec n'a été constaté.

### Deuxième exécution
- `ok=5`
- `changed=0`
- `unreachable=0`
- `failed=0`

### Résultat
Succès sur Kali Linux. La deuxième exécution n'a entraîné aucune modification (`changed=0`) et aucune erreur n'a été détectée (`failed=0`). Le rôle `common` est idempotent sur cette machine.

**Remarque :** des avertissements de dépréciation Ansible apparaissent concernant l'accès aux faits système. Ils n'ont pas empêché l'exécution du playbook.

## Rôle node_exporter

- **Date du test :** 18 décembre 2026
- **Playbook :** `deploy_node_exporter.yml`
- **Machine testée :** `vm3`

### Exécution de contrôle
- `ok=6`
- `changed=0`
- `unreachable=0`
- `failed=0`
- `skipped=1`

### Résultat
Succès sur `vm3`. L'exécution n'a entraîné aucune modification (`changed=0`) et aucune erreur n'a été détectée (`failed=0`). L'extraction de l'archive depuis Kali a été ignorée (`skipped=1`) car le binaire était déjà en place. Le rôle `node_exporter` est idempotent.

## Rôle supervision

- **Date du test :** 18 décembre 2026
- **Playbook :** `deploy_supervision.yml`
- **Machine testée :** `vm2`

### Exécution de contrôle
- `ok=8`
- `changed=1`
- `unreachable=0`
- `failed=0`

### Résultat
Succès sur `vm2`. L'arborescence et l'ensemble des fichiers de configuration (Prometheus, Alertmanager, Grafana, Docker Compose) n'ont subi aucune modification (`ok`). Le seul changement constaté (`changed=1`) correspond à la tâche de démarrage de la stack via Docker Compose qui réévalue l'état des conteneurs.

## Déploiement global (rôles common, node_exporter, docker, supervision)

- **Date du test :** 18 décembre 2026
- **Playbook :** `site.yml`
- **Machines testées :** `vm2` et `vm3`

### Exécution de contrôle (`vm2`)
- `ok=18`
- `changed=1`
- `unreachable=0`
- `failed=0`

### Exécution de contrôle (`vm3`)
- `ok=9`
- `changed=0`
- `unreachable=0`
- `failed=0`

### Résultat
Succès sur l'ensemble de l'infrastructure. Sur `vm3`, aucune modification n'a été appliquée (`changed=0`). Sur `vm2`, l'installation de Docker, la configuration des dépôts et le déploiement des fichiers de supervision sont idempotents (seul le lancement Docker Compose remonte `changed=1`).

## Rôle firewall

- **Date du test :** 18 décembre 2026
- **Playbook :** `deploy_firewall.yml`
- **Machines testées :** `vm2` et `vm3`

### Première exécution (`vm2`)
- `ok=7`
- `changed=5`
- `unreachable=0`
- `failed=0`
- `skipped=1`

### Première exécution (`vm3`)
- `ok=5`
- `changed=3`
- `unreachable=0`
- `failed=0`
- `skipped=2`

Les règles UFW (restriction SSH, ports de supervision, filtrage Docker `DOCKER-USER` et politique par défaut `deny`) ont été appliquées et le service a été rechargé sans erreur.

### Deuxième exécution
*En attente de validation.*

### Résultat
Première exécution réussie sans erreur (`failed=0`). Une seconde exécution est nécessaire pour valider le retour à `changed=0`.
