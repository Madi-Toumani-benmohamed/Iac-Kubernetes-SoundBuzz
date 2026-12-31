# Iac-Kubernetes-SoundBuzz

Projet de mise en place d'un serveur multimédia (Subsonic) avec haute
disponibilité sur Kubernetes, plus un déploiement nginx de démonstration.
Les scripts d'installation visent Rocky Linux 8 (Docker + Kubernetes/Minikube).

## Structure

- `Deploys/` — manifestes Kubernetes : déploiements et services Subsonic
  (`subdeploy.yaml`, `subservice.yaml`, port 4040, NodePort 31733) et
  site web nginx (`deploysiteweb.yaml`, `monservicesiteweb.yaml`,
  port 80, NodePort 31888).
- `pv.yaml` / `pvc.yaml` — PersistentVolume NFS et PersistentVolumeClaim
  utilisés par Subsonic (montés sur `/music`). À déployer **avant** le
  déploiement Subsonic. Adapter l'adresse IP du serveur NFS et le chemin
  exporté dans `pv.yaml` à votre environnement.
- `Dockerfile/dockerfile` — recette de l'image Subsonic (CentOS 7,
  Java 8, Subsonic 6.1.6), réutilisable pour reconstruire l'image.
  Note : c'est un dossier contenant un fichier `dockerfile` en minuscules ;
  le build se fait donc avec `docker build -f Dockerfile/dockerfile .`
  et suppose un dossier `app/` local (non versionné).
- `Scripts sh/` — scripts d'installation : Docker, Minikube/kubectl et
  serveur NFS.

## Déploiement

```bash
kubectl apply -f pv.yaml
kubectl apply -f pvc.yaml
kubectl apply -f Deploys/subdeploy.yaml
kubectl apply -f Deploys/subservice.yaml
kubectl apply -f Deploys/deploysiteweb.yaml
kubectl apply -f Deploys/monservicesiteweb.yaml
```

Les manifestes sont déclaratifs et réapplicables sur un autre cluster :
ils ne contiennent plus les champs générés par le cluster d'origine
(`status`, `uid`, `resourceVersion`, `clusterIP` allouée…).

## Notes sur les scripts

- Le script d'installation de Docker ajoute l'utilisateur qui l'exécute
  au groupe `docker` ; s'il est exécuté en root, pensez à ajouter votre
  utilisateur manuellement au groupe.
- Le script d'installation de Minikube demande de décommenter
  manuellement deux paramètres dans le fichier de configuration libvirtd.
- Le stockage de Subsonic est un serveur NFS : installez-le avec le
  script prévu avant de déployer le PV/PVC.
- Le déploiement nginx est basique : il affiche la page par défaut de nginx.
