# Vault w home labie: projekt

Status: czeka na akceptację

## Po co

Vault ma przechowywać sekrety, z których skorzystają kolejne etapy konfiguracji
Kubernetesa. Ten etap stawia samego Vaulta, gotowego do użycia.

## Cele

- Vault działa na klastrze i jest wdrażany przez Argo CD, jak reszta labu.
- Dane przeżywają restart poda i węzła.
- Da się zrobić backup i sprawdzić, że powstał.
- KV v2 i logowanie przez Kubernetes są włączone.

## Poza zakresem

- Dostarczanie sekretów do aplikacji (później, propozycja: External Secrets Operator).
- HA, auto-unseal, Ingress, automatyczne backupy.

## Czego nie wolno

- Klucz unseal, root token i snapshoty nie trafiają do repo ani do czatu.

## Podejścia

| Podejście | Zysk | Koszt |
|---|---|---|
| **A. Jedna instancja, ręczny unseal** (wybrane) | najprostsze, mało zasobów | odblokowanie po każdym restarcie |
| B. Jedna instancja, auto-unseal | wstaje sama | wymaga KMS w chmurze lub drugiego Vaulta |
| C. HA, 3 instancje | przetrwa awarię węzła | 3 pody do odblokowania, więcej RAM-u |

Wybrano A: na razie nic nie zależy od Vaulta, a Raft pozwala później przejść na B lub C.

## Projekt

Decyzje niżej, poza wariantem A, to propozycje do zatwierdzenia.

**Pliki**
- `argocd-apps/vault.yml`: Application w tym samym układzie co pozostałe.
- `vault/vault-values.yaml`: ustawienia charta.
- `vault/README.md`: instrukcja init, unseal, backup, odtworzenie, aktualizacja.

**Wdrożenie**
- Oficjalny chart `hashicorp/vault` 0.35.0 (Vault 2.2.2), wersja przypięta.
- Namespace `vault`. Aplikację nadrzędną `observability-stack` zasila katalog
  `argocd-apps` z `main`, więc push do `main` oznacza wdrożenie.
- Agent Injector wyłączony: do zapisania sekretów nie jest potrzebny.

**Instancja i dane**
- Tryb Raft z 1 repliką, żeby późniejsze HA nie wymagało zmiany magazynu.
- PodDisruptionBudget wyłączony: przy 1 replice blokowałby `kubectl drain`.
- PVC 2Gi na `local-path`. Po utworzeniu wolumenu jego reclaim policy zmieniamy
  na `Retain`, bo domyślne `Delete` kasuje dane razem z PVC.
- Pod przypięty do `rke2-agent2`: ma najwięcej pamięci i najmniej rezerwacji.
  `local-path` i tak wiąże dane z jednym węzłem.
- Rezerwacja 256Mi RAM, limit 512Mi.

**Dostęp**
- UI i API przez NodePort 30820 po HTTP, jak Grafana (zmiana po wdrożeniu,
  decyzja właściciela; pierwotnie ClusterIP i `kubectl port-forward`).
- Bez TLS wewnątrz klastra. Ruch do Vaulta jest nieszyfrowany; TLS trzeba
  rozważyć przed wystawieniem Vaulta poza sieć labu.

**Init i unseal**
- Wykonuje właściciel labu we własnym terminalu.
- Jeden klucz unseal (1 z 1). Wszystkie części i tak leżałyby w tym samym
  menedżerze haseł, a jeden klucz upraszcza ręczne odblokowanie.
  Można to później zmienić przez `vault operator rekey`.
- Zablokowany Vault nie jest Ready, więc Argo CD nie pokaże `Healthy` do
  czasu odblokowania. To oczekiwane.

**Konfiguracja po starcie**
- KV v2 pod ścieżką `kv/`, metoda logowania `kubernetes/` bez ról. Role
  powstaną razem z pierwszą aplikacją.
- Ustawiana komendami z README, nie przez Argo CD.

**Backup**
- Ręczny `vault operator raft snapshot save`, plik kopiowany poza klaster.
- Do odtworzenia potrzebny jest też klucz unseal.

## Kiedy uznajemy, że działa

1. Aplikacja `vault` w Argo CD jest `Synced` i `Healthy` po odblokowaniu.
2. Testowy sekret zapisany w `kv/` da się odczytać po usunięciu poda i unsealu.
3. PV ma reclaim policy `Retain`.
4. Snapshot istnieje poza klastrem i przechodzi `vault operator raft snapshot inspect`.
5. W repo nie ma klucza, tokena ani snapshotu.

## Dla wykonawcy

Dokładne nazwy wartości charta i składnię komend sprawdzić dla wersji 0.35.0 / 2.2.2.
