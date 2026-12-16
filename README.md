# Privater Scoop-Bucket

Dieser Bucket bündelt die Manifeste privater Windows-Tools. Pro Windows-Konto genügt die einmalige Registrierung. Git benötigt Lesezugriff auf dieses Repository. Für private Releases muss die GitHub CLI mit Leserechten für das jeweilige App-Repository angemeldet sein.

```powershell
scoop bucket add privat https://github.com/buettnerjulian/scoop-bucket.git
```

## Verfügbare Pakete

| Paket | Installation | Quellcode |
| --- | --- | --- |
| Vault Launcher | `scoop install vault-launcher` | [vault-launcher](https://github.com/buettnerjulian/vault-launcher) |

Start im Startmenü oder mit `vault-launcher`. Bei aktiviertem Autostart prüft die App bei Windows-Anmeldung auf Aktualisierungen.

## Weitere Tools

Für jedes weitere Tool ein eigenes Manifest unter `bucket/<name>.json` veröffentlichen. Die Dateinamen müssen eindeutig sein. Versionsnummer und SHA-256-Prüfsummen mit jedem Release aktualisieren. Nur vertrauenswürdige Projekte und Personen mit Schreibzugriff ausstatten. Jeder schreibberechtigte Deploy-Key kann alle Manifeste dieses Buckets ändern.

Das Manifest `bucket/vault-launcher.json` veröffentlicht der Windows-Release-Workflow des App-Repositories automatisch.