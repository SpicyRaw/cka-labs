# CKA Labs

Esercizi pratici di Kubernetes per preparare la certificazione CKA (da dicembre 2026).

## Metodo
Scrivo i file YAML a mano, li provo su un cluster locale e annoto cosa imparo e gli errori incontrati.

## Ambiente
- Lab: Ubuntu 24.04 su WSL2, con Docker, kubectl e minikube
- VM di prova: Ubuntu Server 26.04 LTS su VirtualBox

## Esercizi
| # | Esercizio | Stato |
|---|-----------|-------|
| 01 | [Primo Pod con YAML](01-pod-yaml/) | Completato |
| 02 | [ReplicaSet con YAML](02-replicas-yaml/) | Completato |

## 01 - Primo Pod
Pod con un container nginx e le label `app: nginx` e `tier: frontend`.

```bash
kubectl apply -f 01-pod-yaml/pod.yaml
kubectl get pods
```
Risultato: il Pod `nginx` è `1/1 Running`.

## 02 - ReplicaSet
ReplicaSet che tiene sempre attivi 5 Pod nginx: con `replicas` dichiaro lo stato desiderato, con `selector` indico quali Pod deve controllare (quelli con la label `type: front-end`).

```bash
kubectl apply -f 02-replicas-yaml/replicaset.yaml
kubectl get pods
```
Risultato: 5 Pod `myapp-replicaset-…` in `Running`. Se un Pod viene cancellato, la ReplicaSet ne crea subito un altro.

## Errori incontrati
- **`apiVersion not set`**: avevo scritto `apiVerions`.
- **`git push` rifiutato**: il remote era HTTPS; sono passato a SSH.
- **Password Ubuntu dimenticata** (VM VirtualBox): reimpostata da recovery mode. Chi ha accesso alla console può farlo, quindi contano il controllo degli accessi e la cifratura del disco.
