# Cluster local avec Colima (Mac mini serveur)

Ce document décrit le passage du cluster local de **Docker Desktop** à **Colima** (k3s), sur le Mac mini qui sert de serveur. Il complète [Déploiement Local](./local-deployment.md) : la configuration des secrets, le déploiement Kustomize et l'accès aux services restent identiques, seules la création du cluster, l'Ingress Controller et le stockage changent.

> Voir aussi : [Déploiement Local](./local-deployment.md) | [Certificats & Secrets](./certificats-secrets.md) | [FAQ & Support](./faq-support.md)

## Table des matières

- [Pourquoi Colima](#pourquoi-colima)
- [Différences avec Docker Desktop](#différences-avec-docker-desktop)
- [Prérequis](#prérequis)
- [Création du cluster](#création-du-cluster)
- [Configuration de kubectl](#configuration-de-kubectl)
- [Ingress Controller](#ingress-controller)
- [StorageClass](#storageclass)
- [Déploiement](#déploiement)
- [Fonctionnement en serveur](#fonctionnement-en-serveur)
- [Accès réseau et port 53](#accès-réseau-et-port-53)
- [Données et sauvegardes](#données-et-sauvegardes)
- [Adaptations restant à faire dans le dépôt](#adaptations-restant-à-faire-dans-le-dépôt)
- [Dépannage](#dépannage)

---

## Pourquoi Colima

- Pas d'interface graphique ni de compte Docker : adapté à un Mac mini sans écran qui tourne en permanence
- Démarrage au boot via `brew services`, sans session utilisateur ouverte dans Docker Desktop
- Une seule VM (Virtualization.Framework, `vz`) pour Docker **et** Kubernetes (k3s), avec des ressources fixées dans un fichier de configuration

---

## Différences avec Docker Desktop

| Sujet | Docker Desktop (kind) | Colima (k3s) |
|-------|-----------------------|--------------|
| Contexte kubectl | extraction manuelle de `admin.conf` depuis `desktop-control-plane` | contexte `colima` écrit automatiquement dans `~/.kube/config` |
| Load balancer | conteneur `kindccm-*` qui publie les ports du Service | ServiceLB (klipper) de k3s : pods `svclb-*` dans `kube-system`, ports transférés vers le Mac par Colima |
| Manifeste ingress-nginx | `provider/kind` | `provider/cloud` (le manifeste `kind` attend un nœud labellisé `ingress-ready=true` et reste en `Pending`) |
| StorageClass par défaut | `standard` | `local-path` (provisioner `rancher.io/local-path`) |
| Ingress fourni par défaut | aucun | Traefik, **désactivé** (`--disable=traefik`) pour garder ingress-nginx |
| Données des PVC | disque de la VM Docker Desktop | `/var/lib/rancher/k3s/storage` dans la VM Colima |

---

## Prérequis

```bash
brew install colima docker kubectl helm kubeseal
```

Ressources recommandées : **8 CPU / 16 Go / 100 Go**. Avec 8 Go, la stack complète (Baserow, n8n, Metabase, Supabase, PostgreSQL, Redis) saturait la mémoire sous Docker Desktop (voir `docs/tasks.md`, section « Local Cluster Stabilization »). Le Mac mini dispose de 24 Go et 12 cœurs.

---

## Création du cluster

```bash
# Arrêter la VM si elle tourne déjà (coupe aussi les conteneurs Docker : n8n-local, houblons-nous...)
colima stop

# Démarrer avec Kubernetes et les ressources cibles
colima start --kubernetes --cpu 8 --memory 16 --disk 100
```

Le disque ne peut qu'être agrandi, jamais réduit.

Pour que ces valeurs survivent aux redémarrages (notamment au démarrage via `brew services`, qui lance `colima start` sans option), les fixer dans `~/.colima/default/colima.yaml` :

```yaml
cpu: 8
memory: 16
disk: 100
kubernetes:
  enabled: true
  version: v1.35.0+k3s1
  k3sArgs:
    - --disable=traefik
```

**Important** : si `kubernetes.enabled` repasse à `false` (par exemple après un `colima start` sans `--kubernetes`), la VM démarre sans k3s et kubectl renvoie `connection refused` sur le contexte `colima`.

Vérification :

```bash
colima status          # doit afficher "kubernetes: enabled"
kubectl get nodes      # un nœud "colima" en Ready
```

---

## Configuration de kubectl

Rien à faire : Colima crée le contexte `colima` dans `~/.kube/config` et l'active (`autoActivate: true`).

```bash
kubectl config use-context colima
kubectl get nodes
```

La section « Configuration de kubectl » de [Déploiement Local](./local-deployment.md) (extraction depuis `desktop-control-plane`) ne s'applique pas à Colima.

---

## Ingress Controller

Installer le manifeste `cloud` (Service de type `LoadBalancer`), et non `kind` :

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/cloud/deploy.yaml

kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s
```

Passer le Service sur **8080** (HTTP) et **444** (HTTPS) : sur ce serveur aussi, le conteneur `baserow` du projet `houblons-nous` publie 80 et 443.

```bash
kubectl patch svc ingress-nginx-controller -n ingress-nginx --type=json \
  -p '[{"op":"replace","path":"/spec/ports/0/port","value":8080},{"op":"replace","path":"/spec/ports/1/port","value":444}]'
```

Contrairement à Docker Desktop, il n'y a pas de load balancer à recréer : ServiceLB redéploie ses pods `svclb-ingress-nginx-controller-*` avec les nouveaux ports, et Colima les transfère vers le Mac.

```bash
kubectl get svc ingress-nginx-controller -n ingress-nginx   # EXTERNAL-IP = IP du nœud
kubectl get pods -n kube-system | grep svclb
curl -sk -o /dev/null -w "%{http_code}\n" https://127.0.0.1:444/   # 404 = ingress-nginx répond
```

> Le projet ingress-nginx n'est plus maintenu depuis mars 2026. Il fonctionne toujours, mais une migration (Gateway API, ou Traefik fourni par k3s) est à prévoir.

---

## StorageClass

L'overlay `environments/local/kustomization.yaml` remplace `sbs-default` (Scaleway) par `standard` sur tous les PVC. k3s ne fournit que `local-path` : créer une StorageClass `standard` sur le même provisioner, en `Retain` pour que la suppression d'un PVC ne détruise pas les données.

```bash
kubectl apply -f - <<'EOF'
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: standard
provisioner: rancher.io/local-path
reclaimPolicy: Retain
volumeBindingMode: WaitForFirstConsumer
EOF

kubectl get storageclass
```

Garder `local-path` comme classe par défaut ne pose pas de problème : tous les PVC du projet nomment explicitement `standard`.

---

## Déploiement

Identique à [Déploiement Local](./local-deployment.md) : cert-manager et ClusterIssuer self-signed, création des secrets, puis :

```bash
kubectl apply -k environments/local/
kubectl get pods -w
```

Les Sealed Secrets ne sont pas utilisés en local (`secrets-local.yaml` est commenté dans l'overlay). S'ils l'étaient, le contrôleur du nouveau cluster aurait une nouvelle clé : il faudrait resceller les secrets ou restaurer la clé de l'ancien contrôleur.

`scripts/local/setup-access.sh` ne gère pas encore Colima (voir [Adaptations restant à faire](#adaptations-restant-à-faire-dans-le-dépôt)) : faire l'Ingress et la StorageClass à la main comme ci-dessus avant de le lancer. La partie `/etc/hosts` et cert-manager du script fonctionne telle quelle.

---

## Fonctionnement en serveur

```bash
# Démarrer Colima au boot (lit ~/.colima/default/colima.yaml)
brew services start colima

# Empêcher la mise en veille de façon permanente
sudo pmset -a sleep 0 disksleep 0
sudo pmset -a autorestart 1      # redémarrer après une coupure de courant

pmset -g | grep -E ' sleep|autorestart'
```

Un `caffeinate` lancé dans une session (Claude Code, terminal) n'empêche la veille que tant que cette session tourne : ce n'est pas un réglage serveur.

---

## Accès réseau et port 53

- **Ports exposés sur toutes les interfaces** : Colima transfère les ports de la VM vers le Mac sur `0.0.0.0`. 8080 et 444 sont donc joignables depuis le réseau local, y compris en mode « local » (`/etc/hosts`). Si ce n'est pas souhaité, filtrer avec le pare-feu macOS.
- **Port 53 déjà occupé** : `limactl` écoute sur `*:53` côté Mac (il transfère le dnsmasq interne de la VM Colima, utilisé pour le DNS des conteneurs). Le dnsmasq du mode `--network` (`scripts/local/install-dnsmasq.sh`) ne peut donc pas écouter sur 53 tant que ce transfert existe. À résoudre avant d'utiliser `setup-access.sh --network` (désactiver ce transfert côté Colima, ou faire écouter dnsmasq uniquement sur l'IP LAN du Mac).

Vérifier les ports en écoute :

```bash
lsof -nP -iTCP -sTCP:LISTEN | grep -E ':(53|444|8080)$'
```

---

## Données et sauvegardes

| Commande | Effet sur les données |
|----------|----------------------|
| `colima stop` / `colima start` | conservées |
| `colima restart` | conservées |
| `colima kubernetes reset` | **perdues** (cluster k3s recréé) |
| `colima delete` | **perdues** (VM, images Docker et PVC supprimés) |

Les PVC sont des répertoires de la VM :

```bash
colima ssh -- sudo ls /var/lib/rancher/k3s/storage
```

Avant tout `reset` ou `delete`, faire un dump PostgreSQL (CronJob `postgres-backup`, voir [Certificats & Secrets](./certificats-secrets.md)) et le copier hors du cluster.

---

## Adaptations restant à faire dans le dépôt

Le dépôt suppose encore Docker Desktop. Changements à faire (suivis dans `docs/tasks.md`, tâche 33) :

- `scripts/local/setup-access.sh` : installer `provider/cloud` au lieu de `provider/kind`, supprimer la recréation du conteneur `kindccm-*` et les messages « Docker Desktop », créer la StorageClass `standard` si elle n'existe pas
- Ajouter la StorageClass `standard` (Retain) au dépôt plutôt que de l'appliquer à la main
- `docs/local-deployment.md`, `README.md`, `docs/faq-support.md` : remplacer les références à Docker Desktop (`desktop-control-plane`, `kindccm`)
- Mode `--network` : régler le conflit sur le port 53

---

## Dépannage

**`connection refused` sur `127.0.0.1:<port>`**
Kubernetes n'est pas démarré dans la VM.

```bash
colima status                                    # "kubernetes: enabled" ?
grep -A2 '^kubernetes' ~/.colima/default/colima.yaml
colima ssh -- systemctl status k3s
colima start --kubernetes                         # si désactivé
```

**Controller ingress-nginx en `Pending`**
Le manifeste `kind` a été installé. Le supprimer et installer `cloud` :

```bash
kubectl delete -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
```

**PVC en `Pending`**
La StorageClass `standard` n'existe pas : voir [StorageClass](#storageclass).

**Le port 444 ne répond pas depuis le Mac**

```bash
kubectl get svc ingress-nginx-controller -n ingress-nginx -o jsonpath='{.spec.ports[*].port}'   # 8080 444 ?
kubectl get pods -n kube-system | grep svclb                                                 # Running ?
lsof -nP -iTCP:444 -sTCP:LISTEN                                                               # limactl ?
```
