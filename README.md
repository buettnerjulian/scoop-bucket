# Windows-Tools für Scoop

Gemeinsamer öffentlicher Bucket für Windows-Tools. Mit Scoop und Git einmalig in PowerShell hinzufügen. Ein GitHub-Konto ist nicht erforderlich.

```powershell
scoop bucket add tools https://github.com/buettnerjulian/scoop-bucket.git
scoop install vault-launcher
```

[Vault Launcher](https://github.com/buettnerjulian/vault-launcher) durchsucht KeePass und Vaultwarden und öffnet Ziele im Browser oder in SAP GUI. Die App veröffentlicht ihr Manifest automatisch nach erfolgreichen Builds.

Für bestehende Installationen kann der bisherige Bucket-Name `privat` bleiben. Zum Aktualisieren genügt `scoop update vault-launcher`.