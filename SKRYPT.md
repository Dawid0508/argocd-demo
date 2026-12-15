# Rozszerzony skrypt do mówienia — Argo CD

Pełny tekst wystąpienia, zdanie po zdaniu. Tekst zwykły to to, co mówisz na głos.
Tekst w nawiasach kwadratowych to wskazówka sceniczna — czego **nie** mówisz, tylko robisz.

Skrócona wersja na jedną kartkę: `SCIAGA.md`. Przygotowanie sprzętu: `RUNBOOK.md`, część A.

Całość liczy około 9 minut przy spokojnym tempie. Nie czytaj z kartki — przeczytaj to dwa
razy wcześniej, a na scenie trzymaj przed sobą `SCIAGA.md`.

---

## Zasady na scenę

- Mów do sali, nie do rzutnika. Komendę wklejasz, patrzysz na ludzi, potem komentujesz wynik.
- Po każdym poleceniu zrób sekundę przerwy, zanim zaczniesz mówić. Ludzie muszą zobaczyć wynik.
- Nie czytaj wyjścia terminala na głos linijka po linijce. Powiedz, co z niego wynika.
- Jeśli coś się sypie, nie debuguj przy publiczności. Masz gotowe zdania w ostatniej sekcji.

---

## 1 · Problem — 0:00 → 1:00

[Pusty terminal na rzutniku. Nic nie klikasz. Patrzysz na salę.]

Zacznę od tego, jak wygląda wdrażanie na Kubernetesa, zanim ktokolwiek wprowadzi GitOps.

Ktoś pisze `kubectl apply` ze swojego laptopa. Działa, więc idzie dalej. Dwa tygodnie później
ktoś inny poprawia coś ręcznie o drugiej w nocy, bo produkcja leży. Nie zapisuje tego nigdzie,
bo gasi pożar. Po miesiącu nikt w zespole nie potrafi odpowiedzieć na jedno proste pytanie:
co dokładnie w tej chwili stoi na produkcji.

Do tego każdy programista musi mieć poświadczenia do klastra, bo każdy czasem coś wdraża.
Nie ma historii zmian. Nie ma czegoś takiego jak „wróćmy do stanu sprzed godziny".

[Pauza. To jest moment, w którym sala ma poczuć problem.]

GitOps odwraca kierunek tego procesu. Nikt nie wypycha zmian do klastra. Stan docelowy
opisuje repozytorium Git, a narzędzie zainstalowane w klastrze samo po ten stan sięga
i pilnuje, żeby klaster się z nim zgadzał.

Narzędziem, które pokażę, jest Argo CD. To projekt CNCF na poziomie Graduated,
czyli najwyższym — razem z Kubernetesem, Prometheusem i Helmem.

---

## 2 · Argo CD jest operatorem — 1:00 → 1:45

[Teraz pierwsza komenda.]

```
kubectl get crd | grep argoproj
```

[Czekasz na wynik, dopiero potem mówisz.]

Argo CD nie jest zwykłą aplikacją działającą w klastrze. Przy instalacji rejestruje własne
typy zasobów: `applications`, `appprojects`, `applicationsets`. To są Custom Resource
Definitions — rozszerzenia API Kubernetesa, których w czystej instalacji nie ma.

```
kubectl get pods -n argocd
```

A tutaj kontrolery, które tych obiektów pilnują. Najważniejszy jest
`argocd-application-controller` — to on porównuje repozytorium z klastrem.

Własne typy zasobów plus kontroler, który je obserwuje, to dokładnie definicja wzorca
operatora. Dlatego Argo CD jest na naszej liście tematów.

---

## 3 · Obiekt Application — 1:45 → 2:45

```
cat demo-app.yaml
```

[Wskazujesz palcem kolejne pola na ekranie, mówiąc o nich.]

To nie jest Deployment ani Service. To obiekt typu `Application`, który istnieje tylko
dlatego, że Argo CD dołożył go do API.

W środku są cztery rzeczy warte uwagi.

`repoURL` i `path` mówią, skąd brać stan docelowy — z mojego repozytorium konfiguracji,
z katalogu `app`.

`selfHeal: true` to zgoda na cofanie ręcznych zmian w klastrze. Za chwilę to wykorzystam.

`prune: true` to zgoda na kasowanie zasobów, które zniknęły z repozytorium. Bez tego
usunięcie pliku z Gita nic by nie zrobiło.

`CreateNamespace=true` oznacza, że Argo CD sam utworzy brakujący namespace.

```
kubectl apply -f demo-app.yaml
kubectl get applications -n argocd
kubectl get pods -n kontenerki
```

[Pauza na wynik.]

Namespace `kontenerki` przed chwilą nie istniał, a aplikacja już się wdraża. Wydałem jedno
polecenie, które nie opisuje aplikacji — opisuje, gdzie szukać jej opisu.

---

## 4 · Interfejs graficzny — 2:45 → 3:45

[Przełączasz na przeglądarkę. Kafel `kontenerki`, wejście w drzewo zasobów.]

To jest to samo wdrożenie widziane od strony Argo CD. Widać pełne drzewo: obiekt
Application, pod nim Deployment, pod nim ReplicaSet, a na końcu konkretne pody i Service.

Argo CD pokazuje dwa niezależne stany każdego zasobu.

Serduszko to kondycja — czy pody wstały, czy przechodzą próby gotowości.

Ptaszek to zgodność z repozytorium — czy to, co stoi w klastrze, odpowiada temu,
co jest w Git. Te dwa stany mogą być różne i to jest cała istota tego narzędzia.

[Jeśli masz czas, kliknij w pojedynczy pod i pokaż manifest albo logi.]

Warto wiedzieć, że Argo CD nie jest jedyny. Drugim dojrzałym projektem GitOps w CNCF jest
Flux i robi w zasadzie to samo. Główna różnica praktyczna jest taka, że Flux nie ma
wbudowanego interfejsu graficznego — konfiguruje się go i obserwuje z wiersza poleceń.

---

## 5 · Klient wiersza poleceń — 3:45 → 4:30

[Wracasz do terminala.]

```
argocd app list
```

To samo, co przed chwilą w przeglądarce, tylko w jednej linii.

```
argocd app get kontenerki
```

Tu widać stan synchronizacji, kondycję, adres repozytorium i listę zasobów, którymi
ta aplikacja zarządza.

Interfejs graficzny jest dla ludzi, a klient `argocd` dla automatów. Tym poleceniem
sprawdza się w potoku CI, czy wdrożenie faktycznie doszło do skutku, zanim potok pójdzie dalej.

---

## 6 · Pętla GitOps — 4:30 → 6:00

[To jest najważniejszy punkt wystąpienia. Nie spiesz się tutaj.]

Teraz najważniejsza rzecz. Najpierw sprawdźmy, co aplikacja odpowiada w tej chwili.

```
kubectl exec -n kontenerki curlbox -- curl -s http://kontenerki
```

[Wynik: `Hello from container! Version 2.0`]

Wersja druga. Mam przygotowany commit, który zmienia w repozytorium konfiguracji
dokładnie jedną linię — tag obrazu.

```
git -C "$AD" show --stat HEAD
```

[Teraz powiedz to zdanie wyraźnie, zanim wypchniesz.]

Zwróćcie uwagę: ja w tej chwili nie dotykam klastra. Nie wydaję żadnego polecenia
`kubectl apply`. Wypycham commit do repozytorium.

```
git -C "$AD" push
```

[Przełącz na przeglądarkę. Kliknij Refresh.]

Argo CD domyślnie odpytuje repozytorium co trzy minuty, a w prawdziwym wdrożeniu
podpina się webhook z GitHuba. Ja klikam Refresh, żeby nie czekać na scenie.

[Pokaż, jak powstaje nowy ReplicaSet, a stare pody znikają. Pokaż numer rewizji.]

Widać wymianę podów i nowy identyfikator commitu przy aplikacji.

```
kubectl exec -n kontenerki curlbox -- curl -s http://kontenerki
```

[Wynik: `Hello from container! Version 3.0`]

Nowa wersja aplikacji weszła na produkcję dlatego, że zmienił się commit w repozytorium.
Nic poza tym się nie wydarzyło. To jest cała pętla GitOps.

---

## 7 · Samonaprawa — 6:00 → 7:00

[Drugi najważniejszy punkt. Tego kubectl sam nie potrafi.]

Teraz zasymuluję awarię. Ktoś wchodzi na produkcję i kasuje zasób ręcznie.

```
kubectl delete deployment kontenerki -n kontenerki
```

[Natychmiast przełącz się na przeglądarkę i mów dalej, patrząc na drzewo.]

W normalnym klastrze w tym miejscu zaczyna się awaria i telefon do dyżurnego.

[Zasób wraca po kilku sekundach.]

I wrócił. Kontroler zauważył rozbieżność między repozytorium a stanem klastra
i odtworzył zasób. Nikt nie wydał polecenia `kubectl apply`, nikt nie dostał powiadomienia.

To działa, bo w obiekcie Application ustawiłem `selfHeal: true`. I to jest rzecz, której
sam `kubectl` nie potrafi w ogóle — `kubectl` wykonuje polecenia, a nie pilnuje stanu.

---

## 8 · Wycofanie wersji — 7:00 → 7:45

```
argocd app history kontenerki
```

Każda synchronizacja jest zapisana razem z identyfikatorem commitu, z którego powstała.

Spróbuję teraz wycofać wdrożenie klientem. [Zapowiedz, że to się nie uda — inaczej sala
pomyśli, że coś zepsułeś.] To polecenie celowo zakończy się błędem.

```
argocd app rollback kontenerki 0
```

[Wynik: `rollback cannot be initiated when auto-sync is enabled`]

Argo CD odmawia i ma rację. Gdyby cofnął stan klastra, automatyczna synchronizacja
w ciągu kilku sekund przywróciłaby to, co stoi w repozytorium. Źródłem prawdy jest Git,
więc wycofanie też musi przejść przez Git.

```
git -C "$AD" revert --no-edit HEAD
git -C "$AD" push
```

[Refresh w przeglądarce, potem sprawdzenie.]

```
kubectl exec -n kontenerki curlbox -- curl -s http://kontenerki
```

[Wynik: `Hello from container! Version 2.0`]

Wersja druga wróciła. I zwróćcie uwagę, czym to wycofanie jest: nowym commitem, a nie
skasowaniem historii. Widać, kto cofnął, kiedy i co dokładnie. To jest odpowiedź na brak
historii i brak odwrotu, od którego zacząłem.

---

## 9 · Z czym się łączy — 7:45 → 9:00

[Bez komend, same hasła. Po jednym zdaniu na każde, nie rozwijaj.]

Na koniec, gdzie Argo CD stoi w większej całości.

**Helm i Kustomize** — Argo CD czyta je prosto z repozytorium, nie trzeba niczego
renderować wcześniej we własnym potoku.

**SSO i RBAC** — logowanie przez firmowego dostawcę tożsamości, uprawnienia nadawane
na poziomie projektu i klastra. To rozwiązuje problem poświadczeń u każdego programisty.

**Vault i External Secrets** — sekrety nie leżą w repozytorium, Argo CD pobiera je
dopiero w momencie synchronizacji.

**Argo CD Image Updater** — sam wykrywa nowy obraz w rejestrze i commituje podbity tag
do repozytorium konfiguracji. To zastąpiłoby ręczną zmianę, którą pokazałem w pętli GitOps.

**Backstage** — portal dla programisty. Argo CD wdraża, Backstage pokazuje, co i gdzie stoi.
Razem tworzą wewnętrzną platformę developerską.

**ApplicationSet** — jedna instancja Argo CD wdraża do dziesiątek klastrów, a obiekty
Application generują się z szablonu.

[Ostatnie zdanie. Powiedz je i przestań mówić — nie dopowiadaj „to tyle", „dziękuję za uwagę"
wymówione w trakcie zbierania kartek brzmi gorzej niż cisza.]

Argo CD to operator, który pilnuje, żeby klaster wyglądał tak, jak repozytorium.
Cała reszta to szczegóły konfiguracji.

---

## Pytania, które mogą paść

**Czym to się różni od zwykłego potoku CI, który robi `kubectl apply`?**
Kierunkiem. Potok CI wypycha zmiany do klastra i musi mieć do niego poświadczenia. Argo CD
działa wewnątrz klastra i sam pobiera stan z repozytorium, więc na zewnątrz nie wychodzą
żadne klucze. Poza tym potok CI działa raz, w momencie wdrożenia. Argo CD pilnuje stanu
cały czas — to była ta samonaprawa.

**Czy `argocd app rollback` jest w takim razie do czegoś?**
Tak, przy aplikacjach bez automatycznej synchronizacji, gdzie wdrożeniem steruje się ręcznie.
Mój przykład miał automat włączony, dlatego odmówił.

**Co z obrazami — trzeba ręcznie podbijać tag?**
W tym demo tak, żeby było widać, co się dzieje. W praktyce robi to Argo CD Image Updater
albo potok CI, który commituje nowy tag do repozytorium konfiguracji.

**Dlaczego dwa repozytoria?**
Jedno z kodem aplikacji i Dockerfile, drugie z manifestami. Zmiana konfiguracji nie
uruchamia wtedy budowania obrazu, a historia wdrożeń jest osobno od historii kodu.

**Flux czy Argo CD?**
Oba Graduated w CNCF, oba robią to samo. Argo CD ma interfejs graficzny i jest wygodniejszy,
gdy na klaster patrzy wiele osób. Flux jest lżejszy i lepiej składa się z innymi narzędziami
w podejściu czysto plikowym.

**Ile to kosztuje zasobów?**
W tym demo cały Argo CD to siedem podów na jednym węźle kind. W produkcji skalują się
głównie kontroler i serwer repozytoriów.

---

## Gdy coś padnie na scenie

Nie debuguj przy publiczności. Masz dwa wyjścia: jedno kliknięcie albo zdanie i idziesz dalej.

| Objaw | Co robisz | Co mówisz |
|---|---|---|
| Synchronizacja stoi | **Refresh**, potem **Sync** | „Argo CD domyślnie odpytuje repozytorium co trzy minuty, wymuszam odświeżenie" |
| Pod w `ImagePullBackOff` | nic | „Rejestr nie odpowiada, pokażę to na stanie bieżącym" i przechodzisz do punktu 7 |
| `kubectl` szuka `localhost:8080` | `kubectl config use-context kind-argocd-demo` | nic, pisz dalej |
| Interfejs nie odpowiada | sprawdź okno z `kubectl port-forward` | „Przekierowanie portu padło, wracam do wiersza poleceń" |
| Wszystko leży | zostaw terminal | kończ punktami 8 i 9 z samego mówienia — one nie wymagają działającego klastra |
