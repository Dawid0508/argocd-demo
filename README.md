# argocd-demo

Repozytorium konfiguracji dla demonstracji Argo CD.

Trzyma wylacznie manifesty Kubernetesa. Kod aplikacji i pipeline budujacy obraz
leza osobno, w repozytorium `kontenerki`.

| Repozytorium | Zawartosc | Kto zmienia |
|---|---|---|
| `kontenerki` | kod aplikacji, Dockerfile, GitHub Actions | programista |
| `argocd-demo` | manifesty Kubernetesa | Argo CD czyta, czlowiek edytuje tag |

Rozdzielenie repozytorium aplikacji od repozytorium konfiguracji to standardowy
uklad GitOps. Gdyby manifesty lezaly razem z kodem, pipeline commitowalby do
repozytorium, ktore sam obserwuje.

## Zawartosc

- `app/deployment.yaml` — Deployment aplikacji, 2 repliki, obraz przypiety do pelnego
  identyfikatora commitu z repozytorium `kontenerki`
- `app/service.yaml` — Service typu ClusterIP, port 80 na 8080 kontenera

## Wdrozenie

Obiekt `Application` wskazuje na katalog `app` w tym repozytorium. Zmiana tagu obrazu
w `app/deployment.yaml` i wypchniecie commitu powoduje wdrozenie nowej wersji przez
Argo CD, bez dotykania klastra.
