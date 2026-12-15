# Ściąga na scenę — Argo CD

Jedna kartka do trzymania przed sobą. Pełne zdania i warianty awaryjne: `RUNBOOK.md`.

**Teza całego wystąpienia:** *nie dotykam klastra — zmieniam commit, a klaster sam się dostosowuje.*
Wszystko poniżej służy tylko temu jednemu zdaniu.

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
| `kubectl port-forward` | własne okno terminala, działa |
| Przeglądarka | zalogowana w Argo CD, kafel `kontenerki` widoczny |
| Repozytorium zdalne | na wersji **2.0** |
| Commit z 3.0 | zrobiony lokalnie, **niewypchnięty** |
| `curlbox` | `Running` w `kontenerki` |
| Czcionka w terminalu | powiększona do rzutnika |

---

## Mapa czasu

| # | Punkt | Od–do | Rola |
|---|---|---|---|
| 1 | Problem | 0:00 – 1:00 | po co to w ogóle |
| 2 | To operator | 1:00 – 1:45 | czym to jest technicznie |
| 3 | Obiekt `Application` | 1:45 – 2:45 | jak się tego używa |
| 4 | Interfejs | 2:45 – 3:45 | czym różni się od Fluxa |
| 5 | Klient `argocd` | 3:45 – 4:30 | wymóg prowadzącego |
| 6 | **Pętla GitOps** | 4:30 – 6:00 | **dowód tezy** |
| 7 | **Samonaprawa** | 6:00 – 7:00 | **dowód tezy** |
| 8 | Wycofanie | 7:00 – 7:45 | odpowiedź na punkt 1 |
| 9 | Powiązania | 7:45 – 9:00 | gdzie to stoi w ekosystemie |

---

## 1 · Problem — 0:00 → 1:00

Terminal pusty. Nic nie klikasz, patrzysz na salę.

**Mówisz**
- Ktoś robi `kubectl apply` ze swojego laptopa.
- Po miesiącu nikt nie wie, co stoi na produkcji.
- Ktoś poprawił coś ręcznie o drugiej w nocy — nigdzie tego nie ma.
- Każdy programista ma poświadczenia do klastra.
- Brak historii, brak odwrotu.

**Zdanie przejściowe (naucz się go na pamięć)**
> GitOps odwraca kierunek: stan docelowy opisuje repozytorium, a narzędzie w klastrze samo po niego sięga.

---

## 2 · To jest operator — 1:00 → 1:45

```
kubectl get crd | grep argoproj
kubectl get pods -n argocd
```

**Mówisz**
- Argo CD rejestruje własne typy zasobów: `applications`, `appprojects`, `applicationsets`.
- Dokłada kontroler, który je obserwuje.
- **CRD plus kontroler to wzorzec operatora** — stąd Argo CD na liście tematów.

---

## 3 · Obiekt Application — 1:45 → 2:45

```
cat demo-app.yaml
```

**Mówisz, wskazując linijki**
- To nie Deployment — to typ, którego w czystym Kubernetesie nie ma.
- `repoURL` + `path: app` — skąd brać stan docelowy.
- `selfHeal: true` — zgoda na cofanie ręcznych zmian.
- `prune: true` — zgoda na kasowanie tego, co zniknęło z repozytorium.
- `CreateNamespace=true` — namespace powstanie sam.

```
kubectl apply -f demo-app.yaml
kubectl get applications -n argocd
kubectl get pods -n kontenerki
```

**Puenta**
> Jedno `apply`, a namespace `kontenerki` przed chwilą nie istniał.

---

## 4 · Interfejs — 2:45 → 3:45

Przeglądarka → kafel `kontenerki` → drzewo zasobów.

**Pokazujesz palcem**
- Application → Deployment → ReplicaSet → Pody → Service.
- Serduszko = kondycja. Ptaszek = zgodność z Gitem.
- Zielone obwódki: `Healthy` i `Synced`.

**Porównanie, o które zawsze ktoś pyta**
> Flux robi dokładnie to samo i też jest w CNCF — ale nie ma wbudowanego interfejsu.

---

## 5 · Klient wiersza poleceń — 3:45 → 4:30

```
argocd app list
argocd app get kontenerki
```

**Mówisz**
- To samo, co w przeglądarce, tylko ze skryptu i z potoku CI.
- Interfejs jest dla ludzi, klient dla automatów.

---

## 6 · Pętla GitOps — 4:30 → 6:00  ⭐ NIE WYCINAJ

**Krok 1 — stan wyjściowy**
```
kubectl exec -n kontenerki curlbox -- curl -s http://kontenerki
```
> `Hello from container! Version 2.0`

**Krok 2 — zmiana wyłącznie w repozytorium**
```
git -C "$AD" show --stat HEAD
git -C "$AD" push
```

Powiedz **wyraźnie**, zanim klikniesz cokolwiek:
> Zmieniłem jedną linię — tag obrazu. Klastra nie dotykam.

**Krok 3 — przeglądarka, przycisk Refresh**
Pokaż wymianę podów i nowy numer rewizji.

**Krok 4 — dowód**
```
kubectl exec -n kontenerki curlbox -- curl -s http://kontenerki
```
> `Hello from container! Version 3.0`

**Puenta całego wystąpienia**
> Nowa wersja weszła na produkcję, bo zmienił się commit. Nic więcej się nie wydarzyło.

---

## 7 · Samonaprawa — 6:00 → 7:00  ⭐ NIE WYCINAJ

```
kubectl delete deployment kontenerki -n kontenerki
```

> Symuluję awarię: ktoś wszedł na produkcję i skasował zasób ręcznie.

Przełącz na przeglądarkę. Zasób wraca w kilka sekund.

**Mówisz**
- Kontroler zobaczył rozbieżność repozytorium ↔ klaster i odtworzył zasób.
- Nikt nie wydał `kubectl apply`.
- To jest ta część, której zwykły `kubectl` nie umie w ogóle.

*Gdyby zawisło:* **Refresh**, potem **Sync**. Nie mów „w ułamek sekundy" — samonaprawa ma własny czas zwłoki.

---

## 8 · Wycofanie — 7:00 → 7:45

```
argocd app history kontenerki
```
> Każda synchronizacja zapisana razem z identyfikatorem commitu.

**Teraz celowo nieudane polecenie — zapowiedz, że tak ma być:**
```
argocd app rollback kontenerki 0
```
```
rollback cannot be initiated when auto-sync is enabled
```

**Mówisz**
- Argo CD odmawia i ma rację: automatyczna synchronizacja i tak przywróciłaby stan z repozytorium.
- Źródłem prawdy jest Git, więc wycofanie też idzie przez Git.

```
git -C "$AD" revert --no-edit HEAD
git -C "$AD" push
```

**Domknięcie klamry z punktu 1**
> Wycofanie to nowy commit, nie skasowana historia. Widać kto, kiedy i co dokładnie cofnął.

*Jeśli ktoś dopyta:* `argocd app rollback` działa przy aplikacjach **bez** automatycznej synchronizacji.

---

## 9 · Z czym się łączy — 7:45 → 9:00

Bez komend, same hasła — po jednym zdaniu na każde.

| Narzędzie | Jedno zdanie |
|---|---|
| Helm, Kustomize | Argo CD czyta je prosto z repozytorium, nic nie renderujesz wcześniej |
| SSO i RBAC | logowanie dostawcą tożsamości firmy, uprawnienia per projekt i klaster |
| Vault, External Secrets | sekrety nie leżą w Git, dociągane przy synchronizacji |
| Image Updater | sam podbija tag w repozytorium — zastąpiłby ręczny krok z punktu 6 |
| Backstage | Argo CD wdraża, Backstage pokazuje — razem platforma developerska |
| ApplicationSet | jedna instancja, dziesiątki klastrów, obiekty z szablonu |

**Ostatnie zdanie — powiedz je i przestań mówić**
> Argo CD to operator, który pilnuje, żeby klaster wyglądał tak, jak repozytorium. Cała reszta to szczegóły konfiguracji.

---

## Gdy czasu zabraknie

Tnij **w tej kolejności**: `9` → `8` → skróć `5` i `2`.

Punkty **1, 3, 4, 6, 7** zostają zawsze. Bez 6 i 7 nie ma dowodu tezy — reszta jest wtedy opowieścią o kolorowym interfejsie.

## Gdy coś padnie

| Objaw | Ruch |
|---|---|
| Synchronizacja stoi | **Refresh**, potem **Sync** |
| Pod w `ImagePullBackOff` | `kubectl describe pod -n kontenerki <nazwa>` |
| `kubectl` szuka `localhost:8080` | `kubectl config use-context kind-argocd-demo` |
| Interfejs nie odpowiada | sprawdź okno z `kubectl port-forward` |
| `curl` nie odpowiada | `kubectl get pod curlbox -n kontenerki` |
| Nic nie działa, czas leci | mów dalej po punktach z przeglądarki, nie debuguj na scenie |

## Po zajęciach

```
kind delete cluster --name argocd-demo
```
