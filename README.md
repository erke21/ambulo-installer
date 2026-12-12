# Installationsassistent für Ambulo

Hier liegen nur die Releases des Installationsassistenten: das Startskript `install.sh`, die Programme für amd64 und arm64,
ihre Prüfsummen (`SHA256SUMS`) und die Unterschrift dazu (`SHA256SUMS.sig`, Ed25519).

## Start auf einem neuen Server (Ubuntu)

```bash
curl -fsSL https://github.com/erke21/ambulo-installer/releases/latest/download/install.sh | sudo bash
```

Das Skript lädt das Programm, prüft Unterschrift und Prüfsumme und startet erst dann den Assistenten.
Stimmt eine der beiden nicht, bricht es ab. Für die Installation brauchen Sie die Lizenzdatei vom Anbieter.
