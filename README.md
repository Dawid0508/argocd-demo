# argocd-demo

Repozytorium konfiguracji i materiałów do demonstracji Argo CD
(TI II — Kontenery i klastry komputerowe, projekt CNCF).

## Zawartość

| Plik | Do czego |
|---|---|
| `app/deployment.yaml` | Deployment aplikacji, 2 repliki, obraz przypięty do identyfikatora commitu |
| `app/service.yaml` | Service ClusterIP, port 80 na 8080 kontenera |
| `demo-app.yaml` | obiekt `Application` — mówi Argo CD, co ma obserwować |
| `RUNBOOK.md` | przygotowanie przed zajęciami plus tekst do mówienia |
| `SCIAGA.md` | same komendy po kolei, na scenę |

Argo CD synchronizuje **wyłącznie katalog `app/`**. Pozostałe pliki są dokumentacją
i nie trafiają do klastra.

## Układ repozytoriów

| Repozytorium | Zawartość | Kto zmienia |
|---|---|---|
| `Dawid0508/kontenerki` | kod aplikacji, Dockerfile, GitHub Actions | programista |
| `Dawid0508/argocd-demo` | manifesty Kubernetesa | Argo CD czyta, człowiek edytuje tag |

Rozdzielenie repozytorium aplikacji od repozytorium konfiguracji to standardowy
układ GitOps. Gdyby manifesty leżały razem z kodem, pipeline commitowałby do
repozytorium, które sam obserwuje.

## Obrazy

Aplikacja: Flask na porcie 8080, zwraca `Hello from container! Version X`.
Obraz: `ghcr.io/dawid0508/kontenerki`, publiczny, wieloplatformowy
(`linux/amd64` oraz `linux/arm64`), tag równy identyfikatorowi commitu.

| Wersja | Tag |
|---|---|
| 2.0 — stan początkowy | `1054c226b0e8cb31fed2064db623ebd443a2b5e6` |
| 3.0 — po zmianie na scenie | `2071a627828b489515e2fefdf6ce6da328582048` |

## Szybki start

```
kind create cluster --name argocd-demo
kubectl create namespace argocd
kubectl apply -n argocd --server-side -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.2.2/manifests/install.yaml
kubectl apply -f demo-app.yaml
```

Reszta w `RUNBOOK.md`.
