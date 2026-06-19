# Schmetterlings - Community Health Files

Dieses Verzeichnis enthält Community Health Files für das Schmetterlings Projekt.

## Inhalt

- **CONTRIBUTING.md** - Richtlinien für Beiträge
- **workflows/** - GitHub Actions Automatisierung
  - `ci.yml` - Continuous Integration (Tests + Linting)

## GitHub Actions

Unsere CI/CD Pipeline läuft automatisch bei:
- Push zu `main` oder `develop` Branch
- Pull Requests zu `main` oder `develop` Branch

Siehe `.github/workflows/ci.yml` für Details.
