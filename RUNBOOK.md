# Argo CD — runbook demonstracji

Czas na scenie: 8–10 minut. Demo na żywo, bez prezentacji, obraz z rzutnika.

Instalacja klastra i Argo CD **nie odbywa się na scenie** — pierwsze pobranie obrazów
trwa od 3 do 15 minut. Wszystko z części A musi być zrobione wcześniej.

## Układ repozytoriów

| Repozytorium | Zawartość | Kto zmienia |
|---|---|---|
| `Dawid0508/kontenerki` | kod aplikacji, Dockerfile, GitHub Actions | programista |
| `Dawid0508/argocd-demo` | manifesty Kubernetesa | Argo CD czyta, człowiek edytuje tag |

Rozdzielenie repozytorium aplikacji od repozytorium konfiguracji to standardowy układ
GitOps i warto to powiedzieć na scenie — odpowiada na pytanie „gdzie się tego używa".

Aplikacja: Flask na porcie 8080, zwraca `Hello from container! Version 2.0`.
Obraz: `ghcr.io/dawid0508/kontenerki`, tag to pełny identyfikator commitu.

---

## Część A — Przed zajęciami

### A1. Obrazy — gotowe, do sprawdzenia przed zajęciami

Oba obrazy są zbudowane, publiczne i wieloplatformowe (`linux/amd64` oraz
`linux/arm64`). Wieloplatformowość jest konieczna, bo runnery GitHuba są x86,
a węzły kind na Macu z Apple Silicon są arm64.

| Wersja | Tag obrazu |
|---|---|
| 2.0 — stan początkowy | `1054c226b0e8cb31fed2064db623ebd443a2b5e6` |
| 3.0 — po zmianie na scenie | `2071a627828b489515e2fefdf6ce6da328582048` |

Sprawdzenie bez logowania:

```
docker logout ghcr.io
docker pull ghcr.io/dawid0508/kontenerki:1054c226b0e8cb31fed2064db623ebd443a2b5e6
docker pull ghcr.io/dawid0508/kontenerki:2071a627828b489515e2fefdf6ce6da328582048
```

Oba muszą pobrać warstwy. Błąd `no matching manifest for linux/arm64/v8` oznacza,
że obraz nie ma warstwy arm64 i pody wpadną w `ImagePullBackOff`.

### A2. Stan bazowy repozytorium konfiguracji

W `argocd-demo` na gałęzi `main` ma stać wersja **2.0**:

```
cd "/Users/dawidgruszecki/Documents/Klastry i Konteneryzacja/argocd-demo"
grep image: app/deployment.yaml
```

Oczekiwany wynik: tag `1054c226b0e8cb31fed2064db623ebd443a2b5e6`.

### A3. Przygotowany commit w argocd-demo (nie wypychać!)

W `app/deployment.yaml` podmień tag obrazu na wersję 3.0:

```
cd "/Users/dawidgruszecki/Documents/Klastry i Konteneryzacja/argocd-demo"
sed -i '' 's/1054c226b0e8cb31fed2064db623ebd443a2b5e6/2071a627828b489515e2fefdf6ce6da328582048/' app/deployment.yaml
git add app/deployment.yaml
git commit -m "bump kontenerki do wersji 3.0"
```

**Nie rób `git push`.** To jest materiał na punkt 6 demonstracji.

Sprawdzenie, że commit czeka:

```
git log origin/main..HEAD --oneline
```

Powinien pokazać dokładnie jeden commit.

### A4. Klaster i Argo CD

```
kind create cluster --name argocd-demo
kubectl create namespace argocd
kubectl apply -n argocd --server-side -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.2.2/manifests/install.yaml
```

Wersja przypięta celowo — `stable` to ruchomy cel i może się zmienić między próbą
a pokazem.

Czekaj, aż wszystkie pody (jest ich siedem) będą w stanie `Running`:

```
kubectl get pods -n argocd -w
```

Jeśli któryś utknie na `Error` lub `PodInitializing`, skasuj go — kontroler utworzy nowy:

```
kubectl delete pod <nazwa-poda> -n argocd
```

### A5. Hasło i przekierowanie portu

macOS, zsh. Apostrofy są konieczne, bo `{}` to w zsh rozwinięcie nawiasowe:

```
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d; echo
```

Windows PowerShell:

```
$encoded = kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}"; [System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String($encoded))
```

Przekierowanie zostaw w osobnym oknie na cały czas pokazu:

```
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

### A6. Pod z curlem do pokazów

Na scenie sprawdzasz odpowiedź aplikacji dwa razy. Jednorazowy `kubectl run --rm`
dorzuca do wyjścia ostrzeżenia o dołączaniu, więc lepiej mieć gotowy pod i tylko
wykonywać w nim polecenie.

```
kubectl run curlbox -n kontenerki --image=curlimages/curl:8.11.1 --restart=Never --command -- sleep 86400
kubectl exec -n kontenerki curlbox -- curl -s http://kontenerki
```

Argo CD go nie rusza — pod nie ma etykiety śledzącej, więc `prune` go nie skasuje.
Utwórz go dopiero **po** wdrożeniu aplikacji, bo wcześniej namespace nie istnieje.

### A7. Klient wiersza poleceń

```
brew install argocd
argocd login localhost:8080 --username admin --password <haslo> --insecure
```

### A8. Próba generalna

Przejdź całą część B od początku do końca. Potem posprzątaj aplikację, żeby wejść
na scenę z czystym stanem:

```
kubectl delete -f demo-app.yaml
git -C "/Users/dawidgruszecki/Documents/Klastry i Konteneryzacja/argocd-demo" reset --hard origin/main
```

Następnie odtwórz commit z kroku A3.

### A9. Lista kontrolna tuż przed wejściem

- [ ] Pakiet `kontenerki` w GHCR publiczny
- [ ] Oba obrazy zbudowane, identyfikatory zapisane pod ręką
- [ ] Klaster działa, siedem podów `Running` w `argocd`
- [ ] `kubectl port-forward` uruchomiony w osobnym oknie
- [ ] Przeglądarka otwarta na `https://localhost:8080`, **zalogowana**, ostrzeżenie
      o certyfikacie zaakceptowane
- [ ] `argocd app list` odpowiada bez błędu
- [ ] Pod `curlbox` działa i odpowiada (`kubectl exec -n kontenerki curlbox -- curl -s http://kontenerki`)
- [ ] W `argocd-demo` czeka jeden niewypchnięty commit
- [ ] Aplikacja `kontenerki` **nie jest** jeszcze wdrożona
- [ ] Czcionka w terminalu powiększona do rozmiaru czytelnego z sali

---

## Część B — Na scenie

### 1. Problem (0:00–1:00)

Mówione nad pustym terminalem, bez komend.

> Typowe wdrożenie wygląda tak: ktoś odpala `kubectl apply` ze swojego laptopa. Po
> miesiącu nikt nie wie, co dokładnie stoi na produkcji. Ktoś poprawił coś ręcznie
> o drugiej w nocy i nie zapisał tego nigdzie. Każdy programista ma poświadczenia
> do klastra. Nie ma historii zmian ani możliwości wycofania.
>
> GitOps odwraca kierunek. Stan docelowy opisuje repozytorium Git, a narzędzie
> w klastrze samo pobiera z niego zmiany i pilnuje zgodności. Nikt nie wdraża ręcznie.

### 2. Argo CD jest operatorem (1:00–1:45)

```
kubectl get crd | grep argoproj
kubectl get pods -n argocd
```

> Argo CD nie jest zwykłą aplikacją w klastrze. Rejestruje własne typy zasobów —
> `applications`, `appprojects`, `applicationsets` — i dokłada kontroler, który te
> obiekty obserwuje. CRD plus kontroler to wzorzec operatora.

### 3. Obiekt Application (1:45–2:45)

```
cat demo-app.yaml
```

> To nie jest Deployment. To obiekt typu `Application`, który istnieje wyłącznie
> dlatego, że Argo CD zarejestrował go w API. Mówi: weź katalog `app` z mojego
> repozytorium konfiguracji i utrzymuj go w klastrze.
>
> `selfHeal: true` to zgoda na cofanie ręcznych zmian w klastrze.
> `prune: true` to zgoda na kasowanie zasobów, które zniknęły z repozytorium.
> `CreateNamespace=true` oznacza, że Argo CD sam utworzy brakujący namespace.

```
kubectl apply -f demo-app.yaml
kubectl get applications -n argocd
kubectl get pods -n kontenerki

kubectl run curlbox -n kontenerki --image=curlimages/curl:8.11.1 --restart=Never --command -- sleep 86400
```

> Namespace `kontenerki` przed chwilą nie istniał.

### 4. Interfejs graficzny (2:45–3:45)

Przeglądarka, kafel `kontenerki`, wejście w drzewo zasobów.

> Widać całą strukturę: Application, Deployment, ReplicaSet, Pody, Service. Zielone
> obwódki oznaczają `Healthy` i `Synced` — stan klastra zgadza się z repozytorium.
>
> To jest główna różnica wobec Fluxa, drugiego dojrzałego projektu GitOps w CNCF.
> Flux robi to samo, ale nie ma wbudowanego interfejsu.

### 5. Klient wiersza poleceń (3:45–4:30)

```
argocd app list
argocd app get kontenerki
```

> To samo, co w przeglądarce, dostępne ze skryptu i z potoku CI.

### 6. Pętla GitOps (4:30–6:00)

Najpierw pokaż, co aplikacja zwraca teraz:

```
kubectl exec -n kontenerki curlbox -- curl -s http://kontenerki
```

Wynik: `Hello from container! Version 2.0`

Teraz wypchnij przygotowany commit:

```
git -C "/Users/dawidgruszecki/Documents/Klastry i Konteneryzacja/argocd-demo" show --stat HEAD
git -C "/Users/dawidgruszecki/Documents/Klastry i Konteneryzacja/argocd-demo" push
```

> Zmieniłem jedną linię w repozytorium konfiguracji — tag obrazu. Klastra nie
> dotykałem w ogóle.

W przeglądarce klik **Refresh**. Pokaż, jak pody się wymieniają.

```
kubectl exec -n kontenerki curlbox -- curl -s http://kontenerki
```

Wynik: `Hello from container! Version 3.0`

> Nowa wersja aplikacji wjechała na produkcję, bo zmienił się commit w Git. To jest
> cała pętla GitOps.

### 7. Samonaprawa (6:00–7:00)

```
kubectl delete deployment kontenerki -n kontenerki
```

> Symuluję awarię — ktoś wszedł na produkcję i skasował zasób ręcznie.

Przełącz na przeglądarkę. Po kilku sekundach zasób wraca.

> Kontroler zauważył rozbieżność między repozytorium a klastrem i odtworzył zasób.
> Nikt nie wydał polecenia `kubectl apply`.

Gdyby zawiesiło się na scenie: klik **Refresh**, potem **Sync**. Samonaprawa ma własny
czas zwłoki i wycofywanie po serii zdarzeń, więc „ułamek sekundy" to przesada —
realnie kilka sekund.

### 8. Wycofanie wersji (7:00–7:45)

```
argocd app history kontenerki
```

> Każda synchronizacja jest zapisana razem z identyfikatorem commitu.

Teraz spróbuj wycofać przez klienta — **to polecenie celowo się nie uda**:

```
argocd app rollback kontenerki 0
```

```
rollback cannot be initiated when auto-sync is enabled
```

> Argo CD odmawia. I słusznie: gdyby cofnął klaster, automatyczna synchronizacja
> przywróciłaby stan z repozytorium w kilka sekund. Źródłem prawdy jest Git, więc
> wycofanie też musi przejść przez Git.

```
git -C "/Users/dawidgruszecki/Documents/Klastry i Konteneryzacja/argocd-demo" revert --no-edit HEAD
git -C "/Users/dawidgruszecki/Documents/Klastry i Konteneryzacja/argocd-demo" push
```

W przeglądarce **Refresh**, potem:

```
kubectl exec -n kontenerki curlbox -- curl -s http://kontenerki
```

Wynik: `Hello from container! Version 2.0`

> Wycofanie to nowy commit, nie skasowanie historii. Widać, kto cofnął, kiedy i co
> dokładnie. To odpowiedź na brak historii i brak odwrotu, od którego zacząłem.

Gdyby ktoś zapytał, czy `argocd app rollback` jest do czegoś: tak, przy aplikacjach
bez automatycznej synchronizacji, gdzie wdrożeniem steruje się ręcznie.

### 9. Z czym się łączy (7:45–9:00)

> **Helm i Kustomize** — Argo CD czyta je prosto z repozytorium, nie trzeba niczego
> renderować wcześniej.
>
> **SSO i RBAC** — logowanie przez dostawcę tożsamości firmy, uprawnienia na poziomie
> projektu i klastra.
>
> **Vault i External Secrets** — sekrety nie leżą w Git, Argo CD pobiera je przy
> synchronizacji.
>
> **Argo CD Image Updater** — sam wykrywa nowy obraz w rejestrze i commituje podbity
> tag do repozytorium konfiguracji. To by zastąpiło ręczną zmianę z punktu 6.
>
> **Backstage** — portal dla programisty. Argo CD wdraża, Backstage pokazuje, co i gdzie
> stoi. Razem tworzą wewnętrzną platformę developerską.
>
> **Wiele klastrów** — jedna instancja Argo CD wdraża do dziesiątek klastrów,
> a `ApplicationSet` generuje obiekty `Application` z szablonu.

---

## Część C — Po zajęciach

```
kind delete cluster --name argocd-demo
```

---

## Odpowiedzi na prawdopodobne pytania

**Czym to się różni od Fluxa?**
Oba są projektami CNCF na poziomie Graduated i robią to samo. Argo CD ma wbudowany
interfejs graficzny i model projektów, Flux jest lżejszy i sterowany wyłącznie przez CRD.

**Co, jeśli Git jest niedostępny?**
Klaster działa dalej bez zmian. Argo CD nie przeprowadzi tylko nowej synchronizacji.

**Czy to nie jest to samo, co operator z laboratorium 10?**
Ten sam wzorzec, inne źródło prawdy. Kro czyta `spec` obiektu w klastrze, Argo CD czyta
repozytorium Git. Pętla rekoncyliacji identyczna.

**Skąd Argo CD wie, że pojawił się nowy commit?**
Domyślnie odpytuje repozytorium co trzy minuty. W środowisku produkcyjnym ustawia się
webhook z GitHuba, wtedy reakcja jest natychmiastowa. W demonstracji przyspiesza to
przycisk Refresh.

**Czemu manifesty leżą w osobnym repozytorium?**
Gdyby leżały razem z kodem, pipeline budujący obraz commitowałby do repozytorium, które
sam obserwuje. Rozdzielenie daje też osobne uprawnienia — kto może zmieniać kod, a kto
to, co faktycznie stoi na produkcji.

**Czy `prune: true` jest bezpieczne?**
Oznacza, że usunięcie zasobu z repozytorium kasuje go w klastrze. Na produkcji często
zostawia się to wyłączone i kasuje ręcznie po przeglądzie.

**Czemu tag to identyfikator commitu, a nie `latest`?**
`latest` jest ruchomy — ten sam tag może jutro oznaczać inny obraz, a klaster nie
zauważy zmiany. Identyfikator commitu wskazuje dokładnie jeden obraz i łączy to,
co stoi w klastrze, z konkretnym stanem kodu.
