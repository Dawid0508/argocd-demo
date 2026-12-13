# Ściąga na scenę — Argo CD

Pełna wersja z tekstem do mówienia: `RUNBOOK.md`, część B.

Przed wejściem: klaster działa, `port-forward` chodzi, przeglądarka zalogowana,
repozytorium na wersji 2.0, commit z 3.0 przygotowany i **niewypchnięty**.

Skrót do repozytorium konfiguracji:

```
export AD="/Users/dawidgruszecki/Documents/Klastry i Konteneryzacja/argocd-demo"
```

---

## 1. Problem (1:00) — bez komend

Wdrożenia z laptopów. Nikt nie wie, co stoi na produkcji. Ręczne poprawki bez śladu.
Poświadczenia u każdego. Brak historii i brak odwrotu.

GitOps odwraca kierunek: stan opisuje Git, narzędzie w klastrze sam go pobiera.

---

## 2. To operator (0:45)

```
kubectl get crd | grep argoproj
kubectl get pods -n argocd
```

Własne typy zasobów plus kontroler = wzorzec operatora.

---

## 3. Obiekt Application (1:00)

```
cat demo-app.yaml
kubectl apply -f demo-app.yaml
kubectl get applications -n argocd
kubectl get pods -n kontenerki
```

To nie Deployment, tylko `Application`. `selfHeal` cofa ręczne zmiany, `prune` kasuje
usunięte z repozytorium, `CreateNamespace=true` tworzy namespace.

---

## 4. Interfejs (1:00)

Przeglądarka, kafel `kontenerki`, drzewo zasobów.
Serduszko = kondycja, ptaszek = zgodność z Gitem.
Flux robi to samo, ale bez interfejsu.

---

## 5. Klient (0:45)

```
argocd app list
argocd app get kontenerki
```

---

## 6. Pętla GitOps (1:30) — NAJWAŻNIEJSZE

```
kubectl exec -n kontenerki curlbox -- curl -s http://kontenerki
```
→ `Version 2.0`

```
git -C "$AD" show --stat HEAD
git -C "$AD" push
```

Przeglądarka: **Refresh**. Pokaż wymianę podów i `rev:2`.

```
kubectl exec -n kontenerki curlbox -- curl -s http://kontenerki
```
→ `Version 3.0`

Klastra nie dotknąłem. Zmienił się commit.

---

## 7. Samonaprawa (1:00) — NAJWAŻNIEJSZE

```
kubectl delete deployment kontenerki -n kontenerki
```

Przeglądarka — wraca w ~1 sekundę.

Gdyby zawisło: **Refresh**, potem **Sync**.

---

## 8. Wycofanie (0:45)

```
argocd app history kontenerki
argocd app rollback kontenerki 0
```
→ celowy błąd: `rollback cannot be initiated when auto-sync is enabled`

Argo CD odmawia, bo źródłem prawdy jest Git.

```
git -C "$AD" revert --no-edit HEAD
git -C "$AD" push
```

---

## 9. Powiązania (1:00) — bez komend

Helm i Kustomize jako źródła. SSO i RBAC. Vault na sekrety.
Image Updater — sam podbija tag w repozytorium konfiguracji.
Backstage — portal, Argo CD wdraża, Backstage pokazuje.
ApplicationSet — jedna instancja, dziesiątki klastrów.

---

## Po zajęciach

```
kind delete cluster --name argocd-demo
```

---

## Gdy czasu zabraknie

Tnij w tej kolejności: **9**, potem **8**, potem skróć **5** i **2**.
Punkty **1, 3, 4, 6, 7** zostają zawsze — bez 6 i 7 nie ma dowodu tezy.

## Gdy coś padnie

| Objaw | Ruch |
|---|---|
| Synchronizacja stoi | **Refresh**, potem **Sync** |
| Pody w `ImagePullBackOff` | `kubectl describe pod -n kontenerki <nazwa>` |
| `kubectl` szuka `localhost:8080` | `kubectl config use-context kind-argocd-demo` |
| Interfejs nie odpowiada | sprawdź okno z `kubectl port-forward` |
