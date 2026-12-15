# Podział demo na trzy osoby

Całość 9:00. Pełny tekst: `SKRYPT.md`. Kartka na scenę: `SCIAGA.md`.
Tutaj jest tylko to, kto co mówi, kiedy oddaje głos i czego potrzebuje przed swoim blokiem.

## Podział w skrócie

| Osoba | Punkty | Czas | Rola bloku |
|---|---|---|---|
| **A** | 1, 2, 3 | 3:00 | problem, czym to jest, pierwsze wdrożenie |
| **B** | 4, 5, 6 | 3:30 | interfejs, klient wiersza poleceń, pętla GitOps |
| **C** | 7, 8, 9 | 2:30 + pytania | samonaprawa, wycofanie, powiązania |

Blok C jest o minutę krótszy od B, bo C odpowiada na pytania sali. W praktyce wychodzi równo.

## Kto siedzi przy klawiaturze

Laptop stoi w jednym miejscu, osoby zmieniają się przy nim. Każdy wpisuje polecenia
swojego bloku — nikt nie dyktuje drugiemu, co napisać, bo to zjada czas i wygląda chaotycznie.

Zmianę przećwiczcie raz na sucho. Osoba schodząca robi krok w lewo, nie zasłania ekranu.

---

## Osoba A — 0:00 → 3:00

**Punkty 1, 2, 3 ze `SKRYPT.md`.**

Przed blokiem sprawdź: terminal pusty, powiększona czcionka, kontekst `kind-argocd-demo`.

Co robisz:

```
kubectl get crd | grep argoproj
kubectl get pods -n argocd
cat demo-app.yaml
kubectl apply -f demo-app.yaml
kubectl get applications -n argocd
kubectl get pods -n kontenerki
```

Twoje trzy rzeczy do powiedzenia:

1. Cztery problemy wyliczone na palcach: nie wiadomo, co stoi na produkcji; ręczne zmiany
   bez śladu; poświadczenia u każdego; brak wycofania.
2. CRD plus kontroler to wzorzec operatora.
3. Gdzie się tego używa: koniec potoku CI, zespół platformowy, `dev`/`staging`/`prod`,
   firmy z kilkunastoma klastrami. CNCF Graduated, Intuit, OpenShift GitOps.

**Zdanie oddające głos**
> Namespace `kontenerki` przed chwilą nie istniał, a aplikacja już stoi. Jak to wygląda
> od strony Argo CD, pokaże [imię B].

---

## Osoba B — 3:00 → 6:30

**Punkty 4, 5, 6 ze `SKRYPT.md`. Najdłuższy blok i najważniejszy moment całego demo.**

Przed blokiem sprawdź: przeglądarka zalogowana, `argocd app list` działa (token nie wygasł),
commit z 3.0 jest lokalnie i **niewypchnięty**.

Co robisz:

```
argocd version --short
argocd app list
argocd app get kontenerki
argocd app logs kontenerki --tail 5
kubectl exec -n kontenerki curlbox -- curl -s http://kontenerki
git -C "$AD" show --stat HEAD
git -C "$AD" push
kubectl exec -n kontenerki curlbox -- curl -s http://kontenerki
```

Plus przeglądarka: drzewo zasobów, potem **Refresh** po wypchnięciu commitu.

Twoje trzy rzeczy do powiedzenia:

1. Serduszko to kondycja, ptaszek to zgodność z Gitem — mogą się różnić i w tym rzecz.
2. Logi przez `argocd`, bez `kubectl`: programista nie potrzebuje poświadczeń do klastra.
3. Przed wypchnięciem commitu, wyraźnie: *nie dotykam klastra, zmieniam jedną linię w repozytorium.*

**Zdanie oddające głos**
> Wersja trzecia weszła na produkcję, bo zmienił się commit. A co się stanie, jeśli ktoś
> wejdzie do klastra i skasuje to ręcznie — pokaże [imię C].

---

## Osoba C — 6:30 → 9:00 + pytania

**Punkty 7, 8, 9 ze `SKRYPT.md`.**

Przed blokiem sprawdź: nic własnego — dziedziczysz stan po B. Miej otwartą przeglądarkę.

Co robisz:

```
kubectl delete deployment kontenerki -n kontenerki
argocd app history kontenerki
argocd app rollback kontenerki 0
git -C "$AD" revert --no-edit HEAD
git -C "$AD" push
kubectl exec -n kontenerki curlbox -- curl -s http://kontenerki
```

Twoje trzy rzeczy do powiedzenia:

1. Kontroler odtworzył zasób sam — `kubectl` wykonuje polecenia, nie pilnuje stanu.
2. **Zapowiedz celowy błąd** przy `rollback`, zanim go wpiszesz: Argo CD odmówi, bo źródłem
   prawdy jest Git.
3. Domknij cztery problemy osoby A: co stoi na produkcji — widać; ręczne zmiany — cofane;
   poświadczenia — tylko Argo CD; wycofanie — jeden commit.

Potem punkt 9: Helm i Kustomize, SSO i RBAC, Vault, Image Updater, Backstage, ApplicationSet.
Po jednym zdaniu, bez rozwijania.

**Ostatnie zdanie całego wystąpienia**
> Argo CD to operator, który pilnuje, żeby klaster wyglądał tak, jak repozytorium.
> Cała reszta to szczegóły konfiguracji.

Pytania od sali prowadzisz ty. Gotowe odpowiedzi na siedem najczęstszych są w `SKRYPT.md`,
sekcja „Pytania, które mogą paść". Jeśli pytanie dotyczy cudzego bloku, oddaj je tej osobie.

---

## Co musicie przećwiczyć razem

Nie całość — na to szkoda czasu. Wystarczą trzy rzeczy:

1. **Dwa przekazania głosu.** Zdanie oddające plus krok w bok. Raz, na sucho, bez klastra.
2. **Punkt 6 w wykonaniu B.** To jedyny moment, w którym coś musi zadziałać na czas.
3. **Zapowiedź błędu w punkcie 8 przez C.** Jeśli C tego nie zapowie, sala uzna, że demo padło.

## Gdy czasu zabraknie

Tnie **osoba C**, bo jest na końcu: najpierw punkt 9 do trzech haseł, potem punkt 8.
Osoby A i B nie skracają swoich bloków w locie — zrobi się z tego bałagan.

## Gdy ktoś nie dojdzie

| Brakuje | Kto przejmuje |
|---|---|
| A | B bierze całość od 1 do 6, C bez zmian |
| B | C bierze 4–6, A bez zmian — ale B ma najtrudniejszy blok, więc ćwiczy go też C |
| C | B kończy demo, A bierze punkt 9 i pytania |
