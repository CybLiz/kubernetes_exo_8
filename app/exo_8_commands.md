# Exercice 8 — Stockage de fichiers

## Création du cluster Kind

```bash
kind create cluster --config=kind/basic_cluster.yaml
kubectl config use-context kind-exo-08
kubectl get nodes
```

---

## Build et chargement de l’image Docker

```bash
docker build -t log-api:latest .
kind load docker-image log-api:latest --name exo-08
```

Sortie :

```
Image: "log-api:latest" ... not yet present on node "exo-08-worker", loading...
Image: "log-api:latest" ... not yet present on node "exo-08-control-plane", loading...
```

---

# Version 1 — Sans volume

## Déploiement

Créer `exo-08-no-volume.yaml`

```bash
kubectl apply -f exo-08-no-volume.yaml
```

## Vérification

```bash
kubectl get pods
```

Résultat :

```
NAME                                READY   STATUS    RESTARTS   AGE
log-api-no-volume-5d8c8779c-gww8q   1/1     Running   0          69s
```

---

# Version 2 — Avec emptyDir

## Déploiement

Créer `exo-08-emptydir.yaml`

```bash
kubectl apply -f exo-08-emptydir.yaml
kubectl get pods
```

## Accès à l’application

```bash
kubectl port-forward deployment/log-api-emptydir 5001:5000
```

## Vérification

```bash
kubectl get pods
```

Résultat :

```
NAME                                READY   STATUS    RESTARTS   AGE
log-api-emptydir-5b4d776885-mnwfw   1/1     Running   0          70s
log-api-no-volume-5d8c8779c-gww8q   1/1     Running   0          24m
```

## Test suppression du pod

```bash
kubectl get pods
kubectl delete pod log-api-emptydir-5b4d776885-mnwfw
kubectl get pods
```

---

# Version 3 — Avec hostPath

## Déploiement

```bash
kubectl apply -f exo-08-hostpath.yaml
kubectl get pods
```

Résultat :

```
NAME                                READY   STATUS    RESTARTS   AGE
log-api-emptydir-5b4d776885-mnwfw   1/1     Running   0          4m10s
log-api-hostpath-598756555-s9hj9    1/1     Running   0          2s
log-api-no-volume-5d8c8779c-gww8q   1/1     Running   0          27m
```

---

# Configuration node (hostPath avancé)

## Ajouter un label

```bash
kubectl label nodes <node-name> storage=logs
```

## Ajouter un taint

```bash
kubectl taint nodes <node-name> storage=logs:NoSchedule
```

---

# Conclusion

- Version sans volume → données perdues après crash  
- Version emptyDir → données persistantes tant que le pod existe  
- Version hostPath → données persistantes sur le node  