# Kartka operatora — Argo CD

Dla osoby, która udostępnia ekran i wpisuje polecenia. **Nie mówisz nic.** Czekasz na sygnał
od mówiącego, wpisujesz, czekasz na wynik, nie komentujesz.

Mówiący mają `SKRYPT.md` i `SCIAGA.md`. Ty masz tylko to.

---

## Zanim udostępnisz ekran

```
export AD="/Users/dawidgruszecki/Documents/Klastry i Konteneryzacja/argocd-demo"
kubectl config use-context kind-argocd-demo
kubectl config set-context --current --namespace=kontenerki
```

| Sprawdź | Ma być |
|---|---|
| Czcionka w terminalu | powiększona, minimum 18 pkt |
| Drugie okno terminala | `kubectl port-forward svc/argocd-server -n argocd 8080:443`, zostawione w tle |
| Przeglądarka | **już zalogowana** w Argo CD, kafel `kontenerki` widoczny |
| Powiadomienia systemowe | wyłączone (tryb skupienia) |
| Hasło do Argo CD | nigdzie na ekranie, nie loguj się przy ludziach |
| `argocd app list` | działa, token nie wygasł |
| Repozytorium | na **2.0**, commit z 3.0 lokalnie, `git status` = `ahead 1` |
| Namespace `kontenerki` | **nie istnieje** — `kubectl get ns kontenerki` ma dać `NotFound`, punkt 3 tworzy go na żywo |
| Aplikacja `kontenerki-staging` | `Synced`/`Healthy`, stoi i jej nie ruszasz |

Udostępniaj **pojedyncze okno**, nie cały pulpit. Mniej wpadek.

---

## Jak to prowadzisz

- Wpisujesz dopiero, gdy mówiący dojdzie do swojego sygnału. Nie wyprzedzaj.
- Po wyniku odczekaj sekundę, nie przewijaj od razu.
- Czyścisz ekran między punktami: `Ctrl+L`.
- Nie poprawiaj mówiącego na głos. Jak pomyli numer, wpisz to, co ma być.
- Jak coś się wysypie, nie debuguj. Wpisz kolejne polecenie z listy, mówiący ma zapasowe zdania.

---

## Lista poleceń w kolejności

### Punkt 1 — problem (0:00 → 1:00)

Nic nie wpisujesz. Terminal pusty na ekranie.

---

### Punkt 2 — operator i gdzie się używa (1:00 → 2:00)

Sygnał: *„Argo CD nie jest zwykłą aplikacją w klastrze"*

```
kubectl get crd | grep argoproj
```

Sygnał: *„a tutaj kontrolery, które tych obiektów pilnują"*

```
kubectl get pods -n argocd
```

Potem mówiący mówi 25 sekund bez komend. Zostaw ekran w spokoju.

---

### Punkt 3 — obiekt Application (2:00 → 3:00)

Sygnał: *„to nie jest Deployment ani Service"*

```
cat demo-app.yaml
```

Zostaw plik na ekranie — mówiący wskazuje pola.

Sygnał: *„wydałem jedno polecenie"* albo gdy skończy omawiać pola

```
kubectl apply -f demo-app.yaml
kubectl get applications -n argocd
kubectl get pods -n kontenerki
```

Namespace i pody powstają na żywo — to ma być widać. Jeśli `get pods` zwróci
`No resources found`, odczekaj 3 sekundy i wpisz drugi raz.

Zaraz po tym, bez zapowiedzi, postaw pod do `curl`. Nikt nie pyta, co to jest:

```
kubectl run curlbox -n kontenerki --image=curlimages/curl:8.11.1 --restart=Never --command -- sleep 86400
```

Jeśli wyskoczy `namespaces "kontenerki" not found`, Argo CD jeszcze nie zdążył —
odczekaj 3 sekundy i wpisz drugi raz.

---

### Punkt 4 — interfejs (3:00 → 3:45)

**Przełącz na przeglądarkę.** Kafel `kontenerki`, wejdź w drzewo zasobów.

Rozwiń drzewo tak, żeby było widać Deployment, ReplicaSet, pody i Service.
Jak mówiący powie o serduszku i ptaszku — najedź kursorem na ikonki, nie klikaj.

---

### Punkt 5 — klient wiersza poleceń (3:45 → 5:00)

**Wróć do terminala.**

Sygnał: *„klient nazywa się po prostu argocd"*

```
argocd version --short
```

Sygnał: *„lista wszystkich aplikacji"*

```
argocd app list
```

Sygnał: *„szczegóły jednej aplikacji"*

```
argocd app get kontenerki
```

Sygnał: *„logi aplikacji przez Argo CD, bez kubectl"*

```
argocd app logs kontenerki --tail 5
```

**Nie wpisuj `argocd login`.** Ekran poprosi o hasło.

---

### Punkt 6 — pętla GitOps (5:00 → 6:30) ⭐ najważniejsze

Sygnał: *„sprawdźmy, co aplikacja odpowiada w tej chwili"*

```
kubectl exec -n kontenerki curlbox -- curl -s http://kontenerki
```

Ma wyjść `Hello from container! Version 2.0`. Zostaw na ekranie.

Sygnał: *„mam przygotowany commit"*

```
git -C "$AD" show --stat HEAD
```

Sygnał: *„wypycham commit do repozytorium"* — **dopiero teraz**

```
git -C "$AD" push
```

**Przełącz na przeglądarkę.** Kliknij **REFRESH** (górny pasek, nie SYNC).
Zostań na drzewie, aż stare pody znikną, a nowe wstaną. To trwa kilkanaście sekund.

**Wróć do terminala.**

```
kubectl exec -n kontenerki curlbox -- curl -s http://kontenerki
```

Ma wyjść `Version 3.0`. Jeśli nadal `2.0` — odczekaj 10 sekund i wpisz drugi raz.

---

### Punkt 7 — samonaprawa (6:30 → 7:15) ⭐ najważniejsze

Sygnał: *„zasymuluję awarię"*

```
kubectl delete deployment kontenerki -n kontenerki
```

**Natychmiast przełącz na przeglądarkę.** Zasób wraca sam w kilka sekund.
Jeśli po 15 sekundach nic — **REFRESH**, potem **SYNC**.

---

### Punkt 8 — wycofanie (7:15 → 8:00)

**Wróć do terminala.**

Sygnał: *„każda synchronizacja jest zapisana"*

```
argocd app history kontenerki
```

Sygnał: *„to polecenie zakończy się błędem i o to chodzi"* — **ten błąd ma wyjść, nie poprawiaj**

```
argocd app rollback kontenerki 0
```

Sygnał: *„wycofanie musi przejść przez Git"*

```
git -C "$AD" revert --no-edit HEAD
git -C "$AD" push
```

**Przeglądarka → REFRESH.** Potem wróć do terminala:

```
kubectl exec -n kontenerki curlbox -- curl -s http://kontenerki
```

Ma wyjść `Version 2.0`.

---

### Punkt 9 — powiązania (8:00 → 9:00)

Nic nie wpisujesz. Zostaw na ekranie przeglądarkę z drzewem zasobów — ładniej wygląda
przy kończeniu niż terminal.

---

## Wszystko w jednym kawałku

Do skopiowania do notatnika obok, jeśli wolisz mieć listę bez komentarzy:

```
kubectl get crd | grep argoproj
kubectl get pods -n argocd
cat demo-app.yaml
kubectl apply -f demo-app.yaml
kubectl get applications -n argocd
kubectl get pods -n kontenerki
kubectl run curlbox -n kontenerki --image=curlimages/curl:8.11.1 --restart=Never --command -- sleep 86400
                                      # przeglądarka: drzewo zasobów
argocd version --short
argocd app list
argocd app get kontenerki
argocd app logs kontenerki --tail 5
kubectl exec -n kontenerki curlbox -- curl -s http://kontenerki
git -C "$AD" show --stat HEAD
git -C "$AD" push
                                      # przeglądarka: REFRESH
kubectl exec -n kontenerki curlbox -- curl -s http://kontenerki
kubectl delete deployment kontenerki -n kontenerki
                                      # przeglądarka: zasób wraca sam
argocd app history kontenerki
argocd app rollback kontenerki 0      # ma się wysypać
git -C "$AD" revert --no-edit HEAD
git -C "$AD" push
                                      # przeglądarka: REFRESH
kubectl exec -n kontenerki curlbox -- curl -s http://kontenerki
```

---

## Gdy coś padnie

| Objaw | Co robisz | Czy mówisz |
|---|---|---|
| `token is expired` | `argocd login localhost:8080 --username admin --password "$PW" --insecure` | nie, mówiący ma zdanie |
| Synchronizacja stoi | **REFRESH**, potem **SYNC** | nie |
| `localhost:8080 connection refused` | `kubectl config use-context kind-argocd-demo` | nie |
| Interfejs nie odpowiada | sprawdź okno z `port-forward`, odpal na nowo | skiń na mówiącego, on przechodzi dalej |
| Pod w `ImagePullBackOff` | nic, idź do punktu 7 | skiń na mówiącego |
| `curl` nie odpowiada | `kubectl get pod curlbox -n kontenerki`, w razie czego postaw go jeszcze raz | nie |

Hasło pod ręką, ale **nie na ekranie**:

```
PW=$(kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d)
```
