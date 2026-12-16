# Rozszerzony skrypt do mówienia — Argo CD

Pełny tekst wystąpienia, zdanie po zdaniu. Tekst zwykły to to, co mówisz na głos.
Tekst w nawiasach kwadratowych to wskazówka sceniczna — czego **nie** mówisz, tylko robisz.

Skrócona wersja na jedną kartkę: `SCIAGA.md`. Przygotowanie sprzętu: `RUNBOOK.md`, część A.
W razie rozbieżności w czasach obowiązuje ten plik.

Całość liczy około 9 minut przy spokojnym tempie. Nie czytaj z kartki — przeczytaj to dwa
razy wcześniej, a na scenie trzymaj przed sobą `SCIAGA.md`.

---

## Wymagania prowadzącego i gdzie są spełnione

| Wymaganie | Punkt skryptu |
|---|---|
| Czas 8–10 minut | cała ścieżka: 9:00, z zapasem na pytania |
| Demo na żywo, bez prezentacji | wszystkie punkty poza 1 i 9 dzieją się na rzutniku |
| Jakie jest CLI | punkt 5 — osobny, najdłuższy blok z terminalem |
| Gdzie się tego używa | punkt 2, druga połowa |
| Jakie problemy rozwiązuje | punkt 1, domknięte w punkcie 8 |
| Z czym to się łączy | punkt 9 |
| Cel: zaznajomienie, nie nauczenie wszystkiego | patrz zasady niżej — nie wchodź w szczegóły konfiguracji |

---

## Zasady na scenę

- Mów do sali, nie do rzutnika. Komendę wklejasz, patrzysz na ludzi, potem komentujesz wynik.
- Po każdym poleceniu zrób sekundę przerwy, zanim zaczniesz mówić. Ludzie muszą zobaczyć wynik.
- Nie czytaj wyjścia terminala na głos linijka po linijce. Powiedz, co z niego wynika.
- Celem jest zaznajomienie, nie szkolenie. Jeśli łapiesz się na tłumaczeniu pola z YAML-a,
  którego nie ma na ekranie — skracaj i idź dalej.
- Jeśli coś się sypie, nie debuguj przy publiczności. Masz gotowe zdania w ostatniej sekcji.

---

## 1 · Jakie problemy to rozwiązuje — 0:00 → 1:00

[Pusty terminal na rzutniku. Nic nie klikasz. Patrzysz na salę.]

Zacznę od tego, jak wygląda wdrażanie na Kubernetesa, zanim ktokolwiek wprowadzi GitOps.

Ktoś pisze `kubectl apply` ze swojego laptopa. Działa, więc idzie dalej. Dwa tygodnie później
ktoś inny poprawia coś ręcznie o drugiej w nocy, bo produkcja leży. Nie zapisuje tego nigdzie,
bo gasi pożar. Po miesiącu nikt w zespole nie potrafi odpowiedzieć na jedno proste pytanie:
co dokładnie w tej chwili stoi na produkcji.

Do tego każdy programista musi mieć poświadczenia do klastra, bo każdy czasem coś wdraża.
Nie ma historii zmian. Nie ma czegoś takiego jak „wróćmy do stanu sprzed godziny".

[Pauza. To jest moment, w którym sala ma poczuć problem. Wymień cztery problemy na palcach —
sala je zapamięta, a w punkcie 8 do nich wrócisz.]

Cztery problemy: nie wiadomo, co stoi na produkcji; ręczne zmiany nie zostawiają śladu;
poświadczenia ma każdy; nie ma wycofania.

GitOps odwraca kierunek tego procesu. Nikt nie wypycha zmian do klastra. Stan docelowy
opisuje repozytorium Git, a narzędzie zainstalowane w klastrze samo po ten stan sięga
i pilnuje, żeby klaster się z nim zgadzał.

---

## 2 · Czym to jest i gdzie się tego używa — 1:00 → 2:00

[Pierwsza komenda.]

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

A tutaj kontrolery, które tych obiektów pilnują. Własne typy zasobów plus kontroler
to definicja wzorca operatora. Dlatego Argo CD jest na naszej liście tematów.

[Teraz druga połowa punktu — gdzie się tego faktycznie używa. Bez komend, 25 sekund.]

Gdzie się tego używa w praktyce. Argo CD stoi na końcu potoku dostarczania oprogramowania:
potok CI buduje obraz i wypycha go do rejestru, a od tego miejsca wdrożeniem zajmuje się
już Argo CD. Typowe zastosowania to jeden zespół platformowy obsługujący wiele zespołów
produktowych, środowiska `dev`, `staging` i `prod` opisane w osobnych katalogach tego samego
repozytorium, oraz firmy, które mają nie jeden klaster, tylko kilkanaście — bo wtedy
klikanie w każdym z osobna przestaje być możliwe.

To projekt CNCF na poziomie Graduated, czyli najwyższym — tym samym co Kubernetes,
Prometheus czy Helm. Używają go między innymi Intuit, skąd projekt pochodzi, oraz Red Hat,
który dostarcza go w OpenShift pod nazwą OpenShift GitOps.

---

## 3 · Obiekt Application — 2:00 → 3:00

```
cat demo-app.yaml
```

[Wskazujesz palcem kolejne pola na ekranie, mówiąc o nich. Nie czytaj całego pliku.]

To nie jest Deployment ani Service. To obiekt typu `Application`, który istnieje tylko
dlatego, że Argo CD dołożył go do API.

`repoURL` i `path` mówią, skąd brać stan docelowy — z mojego repozytorium konfiguracji,
z katalogu `app`.

`selfHeal: true` to zgoda na cofanie ręcznych zmian w klastrze. Za chwilę to wykorzystam.

`prune: true` to zgoda na kasowanie zasobów, które zniknęły z repozytorium.

`CreateNamespace=true` oznacza, że Argo CD sam utworzy brakujący namespace.

```
kubectl apply -f demo-app.yaml
kubectl get applications -n argocd
kubectl get pods -n kontenerki
kubectl run curlbox -n kontenerki --image=curlimages/curl:8.11.1 --restart=Never --command -- sleep 86400
```

[Pauza na wynik. Ostatnia komenda stawia pod pomocniczy do `curl`, potrzebny w punkcie 6 —
nie komentuj go, nikt o niego nie zapyta.]

Namespace `kontenerki` przed chwilą nie istniał, a aplikacja już się wdraża. Wydałem jedno
polecenie, które nie opisuje aplikacji — opisuje, gdzie szukać jej opisu.

---

## 4 · Interfejs graficzny — 3:00 → 3:45

[Przełączasz na przeglądarkę. Kafel `kontenerki`, wejście w drzewo zasobów.]

To jest to samo wdrożenie widziane od strony Argo CD. Widać pełne drzewo: obiekt
Application, pod nim Deployment, pod nim ReplicaSet, a na końcu pody i Service.

Argo CD pokazuje dwa niezależne stany każdego zasobu. Serduszko to kondycja — czy pody
wstały i przechodzą próby gotowości. Ptaszek to zgodność z repozytorium. Te dwa stany mogą
być różne i to jest cała istota tego narzędzia.

Drugim dojrzałym projektem GitOps w CNCF jest Flux i robi w zasadzie to samo. Główna różnica
praktyczna: Flux nie ma wbudowanego interfejsu, konfiguruje się go wyłącznie plikami.

---

## 5 · Klient wiersza poleceń — 3:45 → 5:00

[To jest punkt, o który prowadzący prosił wprost. Nie skracaj go. Wracasz do terminala.]

Teraz klient wiersza poleceń, bo Argo CD to nie tylko ta kolorowa strona.

```
argocd version --short
```

Klient nazywa się po prostu `argocd`, instaluje się go z Homebrew albo jako jeden plik
binarny z wydania na GitHubie. Rozmawia z tym samym serwerem, co przeglądarka, przez gRPC —
czyli nie obchodzi Kubernetesa bokiem, tylko korzysta z API Argo CD.

[Logowanie pokaż tylko, jeśli masz je już wykonane i chcesz pokazać polecenie w historii.
Na scenie go nie wykonuj — ekran wtedy prosi o hasło.]

Logowanie wygląda tak: `argocd login`, adres serwera, użytkownik i hasło albo token.
W firmie w tym miejscu wchodzi logowanie przez dostawcę tożsamości.

```
argocd app list
```

Lista wszystkich aplikacji z ich stanem synchronizacji i kondycją — to samo, co kafle
w przeglądarce, tylko w jednej linii.

```
argocd app get kontenerki
```

Szczegóły jednej aplikacji: repozytorium, ścieżka, rewizja i lista wszystkich zasobów,
którymi ta aplikacja zarządza.

```
argocd app logs kontenerki --tail 5
```

[To zwykle robi największe wrażenie — pokaż, że logi lecą bez użycia kubectl.]

I rzecz, która bywa zaskoczeniem: logi aplikacji przez Argo CD, bez `kubectl` i bez dostępu
do klastra. Programista dostaje dostęp do swojej aplikacji w Argo CD i tyle mu wystarczy —
nie musi mieć poświadczeń do klastra. To jest odpowiedź na trzeci problem z mojej listy.

Do czego to służy poza wygodą. Po pierwsze, do potoków CI: po wdrożeniu odpala się
`argocd app wait` i potok czeka, aż aplikacja faktycznie będzie zdrowa, zanim pójdzie dalej.
Po drugie, do skryptów — stan dziesięciu aplikacji sprawdza się jedną pętlą, a nie dziesięcioma
kliknięciami. Interfejs graficzny jest dla ludzi, klient dla automatów.

---

## 6 · Pętla GitOps — 5:00 → 6:30

[Najważniejszy punkt wystąpienia. Nie spiesz się tutaj.]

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

Argo CD domyślnie odpytuje repozytorium co trzy minuty, a w prawdziwym wdrożeniu podpina się
webhook z GitHuba i reaguje natychmiast. Ja klikam Refresh, żeby nie czekać na scenie.

[Pokaż, jak powstaje nowy ReplicaSet, a stare pody znikają. Pokaż numer rewizji.]

```
kubectl exec -n kontenerki curlbox -- curl -s http://kontenerki
```

[Wynik: `Hello from container! Version 3.0`]

Nowa wersja aplikacji weszła na produkcję dlatego, że zmienił się commit w repozytorium.
Nic poza tym się nie wydarzyło. To jest cała pętla GitOps.

---

## 7 · Samonaprawa — 6:30 → 7:15

[Drugi najważniejszy punkt. Tego kubectl sam nie potrafi.]

Teraz zasymuluję awarię. Ktoś wchodzi na produkcję i kasuje zasób ręcznie.

```
kubectl delete deployment kontenerki -n kontenerki
```

[Natychmiast przełącz się na przeglądarkę i mów dalej, patrząc na drzewo.]

W normalnym klastrze w tym miejscu zaczyna się awaria i telefon do dyżurnego.

[Zasób wraca po kilku sekundach.]

I wrócił. Kontroler zauważył rozbieżność między repozytorium a stanem klastra i odtworzył
zasób. Nikt nie wydał polecenia `kubectl apply`. To działa, bo w obiekcie Application
ustawiłem `selfHeal: true`.

To jest rzecz, której sam `kubectl` nie potrafi w ogóle — `kubectl` wykonuje polecenia,
a nie pilnuje stanu.

---

## 8 · Wycofanie wersji — 7:15 → 8:00

```
argocd app history kontenerki
```

Każda synchronizacja jest zapisana razem z identyfikatorem commitu, z którego powstała.

[Zapowiedz, że następne polecenie celowo się nie uda — inaczej sala pomyśli, że coś zepsułeś.]

Spróbuję teraz wycofać wdrożenie klientem. To polecenie zakończy się błędem i o to chodzi.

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

[Tu domykasz klamrę z punktu 1 — wróć do czterech problemów.]

Wersja druga wróciła. I zwróćcie uwagę, czym jest to wycofanie: nowym commitem, a nie
skasowaniem historii. Widać, kto cofnął, kiedy i co dokładnie.

To zamyka listę z początku. Co stoi na produkcji — widać w repozytorium i w interfejsie.
Ręczne zmiany — cofane same. Poświadczenia — tylko dla Argo CD, reszta przez jego API.
Wycofanie — jedno polecenie Gita.

---

## 9 · Z czym to się łączy — 8:00 → 9:00

[Bez komend, same hasła. Po jednym zdaniu na każde, nie rozwijaj.]

Na koniec, z czym Argo CD się łączy.

**Helm i Kustomize** — Argo CD czyta je prosto z repozytorium, nie trzeba niczego
renderować wcześniej we własnym potoku.

**SSO i RBAC** — logowanie przez firmowego dostawcę tożsamości, uprawnienia nadawane
na poziomie projektu i klastra.

**Vault i External Secrets** — sekrety nie leżą w repozytorium, Argo CD pobiera je
dopiero w momencie synchronizacji.

**Argo CD Image Updater** — sam wykrywa nowy obraz w rejestrze i commituje podbity tag
do repozytorium konfiguracji. To zastąpiłoby ręczną zmianę z punktu szóstego.

**Backstage** — portal dla programisty. Argo CD wdraża, Backstage pokazuje, co i gdzie stoi.
Razem tworzą wewnętrzną platformę developerską.

**ApplicationSet** — jedna instancja Argo CD wdraża do dziesiątek klastrów, a obiekty
Application generują się z szablonu.

[Ostatnie zdanie. Powiedz je i przestań mówić.]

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
Jedno z kodem aplikacji i Dockerfile, drugie z manifestami. Zmiana konfiguracji nie uruchamia
wtedy budowania obrazu, a historia wdrożeń jest osobno od historii kodu.

**Flux czy Argo CD?**
Oba Graduated w CNCF, oba robią to samo. Argo CD ma interfejs graficzny i jest wygodniejszy,
gdy na klaster patrzy wiele osób. Flux jest lżejszy i lepiej składa się z narzędziami
w podejściu czysto plikowym.

**Ile to kosztuje zasobów?**
W tym demo cały Argo CD to siedem podów na jednym węźle kind. W produkcji skalują się
głównie kontroler i serwer repozytoriów.

**Czy programista musi mieć dostęp do klastra?**
Nie i o to chodzi. Dostaje konto w Argo CD z uprawnieniami do swoich aplikacji — widzi stan,
czyta logi, może wymusić synchronizację. Poświadczeń do Kubernetesa nie dostaje wcale.

---

## Gdy coś padnie na scenie

Nie debuguj przy publiczności. Masz dwa wyjścia: jedno kliknięcie albo zdanie i idziesz dalej.

| Objaw | Co robisz | Co mówisz |
|---|---|---|
| Synchronizacja stoi | **Refresh**, potem **Sync** | „Argo CD domyślnie odpytuje repozytorium co trzy minuty, wymuszam odświeżenie" |
| Pod w `ImagePullBackOff` | nic | „Rejestr nie odpowiada, pokażę to na stanie bieżącym" i przechodzisz do punktu 7 |
| `kubectl` szuka `localhost:8080` | `kubectl config use-context kind-argocd-demo` | nic, pisz dalej |
| Klient mówi `token is expired` | `argocd login localhost:8080 --username admin --password "$PW" --insecure` | „Sesja wygasła, loguję się ponownie" |
| Interfejs nie odpowiada | sprawdź okno z `kubectl port-forward` | „Przekierowanie portu padło, wracam do wiersza poleceń" |
| Wszystko leży | zostaw terminal | kończ punktami 8 i 9 z samego mówienia — one nie wymagają działającego klastra |
