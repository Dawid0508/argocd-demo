# Ściąga na scenę — Argo CD

Jedna kartka do trzymania przed sobą. Pełne zdania: `SKRYPT.md`. Sprzęt: `RUNBOOK.md`, część A.

**Teza całego wystąpienia:** *nie dotykam klastra — zmieniam commit, a klaster sam się dostosowuje.*

**Cel:** zaznajomienie sali z narzędziem, nie szkolenie. Nie wchodź w szczegóły konfiguracji.

---

## Zanim wejdziesz

```
export AD="/Users/dawidgruszecki/Documents/Klastry i Konteneryzacja/argocd-demo"
kubectl config use-context kind-argocd-demo
kubectl config set-context --current --namespace=kontenerki
```

| Sprawdź | Ma być |
|---|---|
| Klaster | `kind-argocd-demo`, jedyny uruchomiony |
| `kubectl port-forward` | **własne okno terminala**, nie czyjaś sesja |
| Przeglądarka | zalogowana, kafel `kontenerki` widoczny |
| Klient `argocd` | `argocd app list` działa, token nie wygasł |
| Repozytorium zdalne | na wersji **2.0** |
| Commit z 3.0 | lokalnie, **niewypchnięty** (`git status` = `ahead 1`) |
| Namespace `kontenerki` | **nie istnieje** — punkt 3 tworzy go na żywo |
| `kontenerki-staging` | stoi `Synced`/`Healthy`, nie ruszasz |
| Czcionka w terminalu | powiększona do rzutnika |

---

## Mapa czasu — 9:00

| # | Punkt | Od–do | Wymaganie prowadzącego |
|---|---|---|---|
| 1 | Problem | 0:00 – 1:00 | jakie problemy rozwiązuje |
| 2 | Operator + gdzie się używa | 1:00 – 2:00 | gdzie się tego używa |
| 3 | Obiekt `Application` | 2:00 – 3:00 | demo na żywo |
| 4 | Interfejs | 3:00 – 3:45 | demo na żywo |
| 5 | **Klient `argocd`** | 3:45 – 5:00 | **jakie jest CLI** |
| 6 | **Pętla GitOps** | 5:00 – 6:30 | **dowód tezy** |
| 7 | **Samonaprawa** | 6:30 – 7:15 | **dowód tezy** |
| 8 | Wycofanie | 7:15 – 8:00 | domknięcie punktu 1 |
| 9 | Powiązania | 8:00 – 9:00 | z czym się łączy |

---

## 1 · Problem — 0:00 → 1:00

Terminal pusty, nic nie klikasz.

**Cztery problemy — wymień na palcach, wrócisz do nich w punkcie 8**
- nie wiadomo, co stoi na produkcji
- ręczne zmiany nie zostawiają śladu
- poświadczenia do klastra ma każdy
- nie ma wycofania

**Zdanie przejściowe, na pamięć**
> GitOps odwraca kierunek: stan opisuje repozytorium, a narzędzie w klastrze samo po niego sięga.

---

## 2 · Operator + gdzie się używa — 1:00 → 2:00

```
kubectl get crd | grep argoproj
kubectl get pods -n argocd
```

**Mówisz**
- Własne typy zasobów: `applications`, `appprojects`, `applicationsets`.
- CRD plus kontroler = wzorzec operatora.

**Gdzie się używa (25 sekund, bez komend)**
- Na końcu potoku: CI buduje obraz, Argo CD wdraża.
- Zespół platformowy obsługujący wiele zespołów produktowych.
- `dev` / `staging` / `prod` jako katalogi jednego repozytorium.
- Firmy z kilkunastoma klastrami — klikanie w każdym z osobna odpada.
- CNCF Graduated. Powstało w Intuit, Red Hat sprzedaje to jako OpenShift GitOps.

---

## 3 · Obiekt Application — 2:00 → 3:00

```
cat demo-app.yaml
```

- `repoURL` + `path: app` — skąd brać stan docelowy
- `selfHeal: true` — cofanie ręcznych zmian
- `prune: true` — kasowanie tego, co zniknęło z repozytorium
- `CreateNamespace=true` — namespace powstanie sam

```
kubectl apply -f demo-app.yaml
kubectl get applications -n argocd
kubectl get pods -n kontenerki
kubectl run curlbox -n kontenerki --image=curlimages/curl:8.11.1 --restart=Never --command -- sleep 86400
```

> Namespace `kontenerki` przed chwilą nie istniał.

*Ostatnia komenda to pod do `curl`, potrzebny w punkcie 6. Nie komentuj go.*

---

## 4 · Interfejs — 3:00 → 3:45

Przeglądarka → kafel `kontenerki` → drzewo zasobów.

- Application → Deployment → ReplicaSet → Pody → Service
- Serduszko = kondycja. Ptaszek = zgodność z Gitem. Mogą się różnić — w tym rzecz.
- Flux robi to samo i też jest w CNCF, ale nie ma interfejsu.

---

## 5 · Klient `argocd` — 3:45 → 5:00  ⭐ WYMÓG PROWADZĄCEGO

```
argocd version --short
argocd app list
argocd app get kontenerki
argocd app logs kontenerki --tail 5
```

**Mówisz**
- Klient `argocd`, z Homebrew albo jeden plik binarny z GitHuba.
- Gada przez gRPC z tym samym serwerem, co przeglądarka — nie z API Kubernetesa.
- Logowanie: `argocd login <adres>`, w firmie przez dostawcę tożsamości.
- **Logi bez `kubectl`** — programista nie potrzebuje poświadczeń do klastra. To trzeci problem z punktu 1.
- W CI: `argocd app wait` wstrzymuje potok, aż aplikacja będzie zdrowa.
- Interfejs dla ludzi, klient dla automatów.

*Nie loguj się na scenie — ekran poprosi o hasło.*

---

## 6 · Pętla GitOps — 5:00 → 6:30  ⭐ NIE WYCINAJ

```
kubectl exec -n kontenerki curlbox -- curl -s http://kontenerki
```
> `Version 2.0`

```
git -C "$AD" show --stat HEAD
git -C "$AD" push
```

Powiedz **wyraźnie**, zanim klikniesz: *zmieniam jedną linię, klastra nie dotykam.*

Przeglądarka → **Refresh**. Pokaż wymianę podów i nowy numer rewizji.
Dodaj: *odpytywanie co 3 minuty, w produkcji webhook — klikam, żeby nie czekać.*

```
kubectl exec -n kontenerki curlbox -- curl -s http://kontenerki
```
> `Version 3.0`

**Puenta:** nowa wersja weszła, bo zmienił się commit. Nic więcej.

---

## 7 · Samonaprawa — 6:30 → 7:15  ⭐ NIE WYCINAJ

```
kubectl delete deployment kontenerki -n kontenerki
```

Przeglądarka — zasób wraca w kilka sekund.

- Kontroler zobaczył rozbieżność i odtworzył zasób, bez `kubectl apply`.
- Tego `kubectl` nie umie w ogóle: wykonuje polecenia, nie pilnuje stanu.

*Gdyby zawisło:* **Refresh**, potem **Sync**.

---

## 8 · Wycofanie — 7:15 → 8:00

```
argocd app history kontenerki
argocd app rollback kontenerki 0
```
> celowy błąd: `rollback cannot be initiated when auto-sync is enabled` — **zapowiedz go**

Argo CD odmawia, bo i tak przywróciłby stan z repozytorium. Źródłem prawdy jest Git.

```
git -C "$AD" revert --no-edit HEAD
git -C "$AD" push
```

**Domknij klamrę — cztery problemy z punktu 1**
co stoi na produkcji → widać · ręczne zmiany → cofane · poświadczenia → tylko Argo CD · wycofanie → jeden commit

---

## 9 · Z czym się łączy — 8:00 → 9:00

| Narzędzie | Jedno zdanie |
|---|---|
| Helm, Kustomize | czytane prosto z repozytorium, nic nie renderujesz wcześniej |
| SSO i RBAC | dostawca tożsamości firmy, uprawnienia per projekt i klaster |
| Vault, External Secrets | sekrety poza Gitem, dociągane przy synchronizacji |
| Image Updater | sam podbija tag — zastąpiłby ręczny krok z punktu 6 |
| Backstage | Argo CD wdraża, Backstage pokazuje — platforma developerska |
| ApplicationSet | jedna instancja, dziesiątki klastrów, obiekty z szablonu |

**Ostatnie zdanie — powiedz i przestań mówić**
> Argo CD to operator, który pilnuje, żeby klaster wyglądał tak, jak repozytorium. Reszta to szczegóły konfiguracji.

---

## Gdy czasu zabraknie

Tnij **w tej kolejności**: `9` → `8` → skróć `4` i `2`.

Zostają zawsze: **1, 3, 5, 6, 7**. Punkt 5 to wprost wymóg prowadzącego, 6 i 7 to jedyny dowód tezy.

## Gdy coś padnie

| Objaw | Ruch |
|---|---|
| Synchronizacja stoi | **Refresh**, potem **Sync** |
| Pod w `ImagePullBackOff` | nie debuguj, przejdź do punktu 7 |
| `kubectl` szuka `localhost:8080` | `kubectl config use-context kind-argocd-demo` |
| `token is expired` | `argocd login localhost:8080 --username admin --password "$PW" --insecure` |
| Interfejs nie odpowiada | sprawdź okno z `port-forward` |
| Wszystko leży | punkty 8 i 9 dowozisz samym mówieniem |

## Po zajęciach

```
kind delete cluster --name argocd-demo
```
