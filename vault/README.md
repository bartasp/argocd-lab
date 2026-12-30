# Vault

Jedna instancja (Raft) wdrażana przez Argo CD z `argocd-apps/vault.yml`.

Klucz unseal, root token i snapshoty trzymaj poza repo. Bez klucza unseal
nie odzyskasz danych, także z backupu.

## 1. Pierwsze uruchomienie

> Jeśli Vault, który już działał, pokazuje `Initialized false`, **nie rób init**.
> Prawdopodobnie dostał nowy, pusty dysk. Sprawdź `kubectl get pv`: stare dane
> mogą być na wolumenie w stanie `Released`. Możesz też odtworzyć backup (sekcja 5).

Ustaw `Retain`, żeby usunięcie PVC nie skasowało danych:

```bash
PV=$(kubectl -n vault get pvc data-vault-0 -o jsonpath='{.spec.volumeName}')
kubectl patch pv "$PV" -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'
```

Init. Od razu zapisz `Unseal Key 1` i `Initial Root Token` w menedżerze haseł,
Vault pokazuje je tylko raz:

```bash
kubectl -n vault exec -it vault-0 -- vault operator init -key-shares=1 -key-threshold=1
```

Odblokuj Vaulta (sekcja 2), a potem wejdź do poda:

```bash
kubectl -n vault exec -it vault-0 -- sh
```

```sh
vault login
vault secrets enable -path=kv -version=2 kv
vault auth enable kubernetes
vault write auth/kubernetes/config kubernetes_host=https://kubernetes.default.svc:443
vault kv put kv/test status=dziala
rm -f ~/.vault-token
exit
```

## 2. Po restarcie: unseal

Po każdym restarcie poda lub węzła Vault jest zablokowany, a Argo CD nie
pokazuje `Healthy`. Klucz wklej dopiero po pytaniu, nie w komendzie:

```bash
kubectl -n vault exec -it vault-0 -- vault operator unseal
kubectl -n vault exec vault-0 -- vault status
```

## 3. UI

Adres: <http://192.168.64.5:30820> (NodePort, działa na każdym węźle).

Ruch idzie po HTTP, więc token i sekrety nie są szyfrowane. Nie przekierowuj
tego portu poza sieć labu bez włączenia TLS.

## 4. Backup

W podzie (`kubectl -n vault exec -it vault-0 -- sh`):

```sh
vault login
vault operator raft snapshot save /tmp/vault.snap
vault operator raft snapshot inspect /tmp/vault.snap
sha256sum /tmp/vault.snap
rm -f ~/.vault-token
exit
```

Na swoim komputerze. Obie sumy muszą być identyczne:

```bash
mkdir -p ~/vault-backups && chmod 700 ~/vault-backups
SNAP=~/vault-backups/vault-$(date +%F-%H%M).snap
kubectl -n vault exec vault-0 -- cat /tmp/vault.snap > "$SNAP"
shasum -a 256 "$SNAP"
```

Tylko gdy sumy są identyczne, usuń plik z poda:

```bash
kubectl -n vault exec vault-0 -- rm /tmp/vault.snap
```

## 5. Odtworzenie na nowej instancji

1. Ustaw `Retain`, wykonaj init i unseal **nowym** kluczem (sekcje 1 i 2).
   Pomiń konfigurację w podzie.
2. Skopiuj snapshot do poda:

   ```bash
   kubectl -n vault exec -i vault-0 -- sh -c 'cat > /tmp/vault.snap' < ~/vault-backups/PLIK.snap
   ```

3. W podzie:

   ```sh
   vault login
   vault operator raft snapshot restore -force /tmp/vault.snap
   rm -f /tmp/vault.snap ~/.vault-token
   ```

4. Poczekaj, aż `vault status` pokaże `Sealed true`, bo odtwarzanie kończy się
   chwilę po komendzie. Potem odblokuj Vaulta **starym** kluczem, tym z czasu snapshotu. Od tej chwili
   działa też stary root token, a nowy klucz i token są nieważne.

## 6. Aktualizacja lub zmiana ustawień

Sync w Argo CD nie restartuje poda (chart używa strategii `OnDelete`).

1. Zrób backup (sekcja 4) i pobierz zmiany: `git pull --rebase` (CI też
   dopisuje commity do `main`).
2. Zmień `targetRevision` w `argocd-apps/vault.yml` lub ustawienia w
   `vault/vault-values.yaml`, wypchnij do `main` i poczekaj na `Synced`.
3. `kubectl -n vault delete pod vault-0`
4. Odblokuj Vaulta (sekcja 2).
