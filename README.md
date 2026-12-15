# CKA Labs

Esercizi pratici di Kubernetes per preparare la certificazione CKA (da dicembre 2026).

## Metodo
Scrivo i file YAML a mano, li provo su un cluster locale e annoto cosa imparo e gli errori incontrati.

## Ambiente
Ubuntu 24.04 (WSL2), Docker, kubectl, minikube

## Esercizi
| # | Esercizio | Stato |
|---|-----------|-------|
| 01 | [Primo Pod con YAML](01-pod-yaml/) | Completato |
| 02 | [Replica Pod con YAML](02-replicas-yaml/) | Completato|
## 01 - Primo Pod
Pod con un container nginx e le label `app: nginx` e `tier: frontend`.

## 02 - Replica Pod
Replica di un Pod con "selector" e "replicas" stato desiderato.

```bash
kubectl apply -f 01-pod-yaml/pod.yaml
kubectl create -f 02-replicas-yaml/replicaset.yaml
kubectl get pods
```
Risultato: `1/1 Running`

## Errori incontrati
- **`apiVersion not set`**: avevo scritto `apiVerions`.
- **`git push` rifiutato**: il remote era HTTPS; sono passato a SSH.
- **Password Ubuntu dimenticata** (VM VirtualBox): reimpostata da recovery mode. Chi ha accesso alla console può farlo, quindi contano il controllo degli accessi e la cifratura del disco.
