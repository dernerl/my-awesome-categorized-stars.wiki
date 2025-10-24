# 🤖 GitHub Starred Repositories Categorizer - Setup Guide

Eine GitHub Action, die automatisch Ihre gelikten (starred) Repositories mit KI kategorisiert und einen übersichtlichen Report erstellt.

## ✨ Features

- 🔄 **Automatische Kategorisierung** Ihrer starred Repositories
- 🔥 **ACLI Rovo Dev Integration** (kostenlos, empfohlen)
- 🤖 **Alternative OpenAI GPT-4** (kostenpflichtig)
- 📊 **Übersichtliche Reports** in Markdown-Format mit **Kategorien-Navigation**
- ⏰ **Tägliche Updates** oder manuelle Ausführung
- 🏷️ **Intelligente Kategorien** basierend auf Technologie, Zweck und Domain
- 📈 **Statistiken** zu Stars, Forks und Sprachen
- 📂 **Automatische Kategorien-Übersicht** für bessere Navigation

## 🚀 Einrichtung

### 1. Repository Setup

1. **Forken Sie dieses Repository** oder erstellen Sie ein neues
2. **Klonen Sie es lokal:**
   ```bash
   git clone https://github.com/IHR-USERNAME/starred-repos-categorizer.git
   cd starred-repos-categorizer
   ```

### 2. KI-Engine wählen und konfigurieren

#### Option A: ACLI Rovo Dev

**Secrets konfigurieren:**
Gehen Sie zu Ihren Repository-Einstellungen → Secrets and variables → Actions:

- **`ATLASSIAN_EMAIL`**: Ihre Atlassian-E-Mail-Adresse
- **`ATLASSIAN_API_TOKEN`**: Ihr Atlassian API-Token
  - Erstellen Sie einen bei [Atlassian Account Management](https://id.atlassian.com/manage-profile/security/api-tokens)
  - Label: "GitHub Actions Repository Categorizer"

**Workflow-Datei:** `.github/workflows/categorize-starred-repos-rovo.yml`

#### Option B: OpenAI GPT-4

**Secrets konfigurieren:**
- **`OPENAI_API_KEY`**: Ihr OpenAI API-Schlüssel
  - Erstellen Sie einen bei [OpenAI Platform](https://platform.openai.com/api-keys)
  - Benötigt Zugriff auf GPT-4 Modell

**Workflow-Datei:** `.github/workflows/categorize-starred-repos-openai.yml`

#### Automatisch bereitgestellt:
- **`GITHUB_TOKEN`**: Wird automatisch von GitHub bereitgestellt

### 3. Workflow aktivieren

**Für ACLI Rovo Dev:**
- 🕐 **Täglich um 02:00 UTC** (automatisch)
- 🔧 **Manuell:** Repository → Actions → \"Categorize Starred Repositories (Rovo)\" → \"Run workflow\"

**Für OpenAI:**
- 🕐 **Täglich um 02:00 UTC** (automatisch)
- 🔧 **Manuell:** Repository → Actions → \"Categorize Starred Repositories (OpenAI)\" → \"Run workflow\"

## 📋 Was passiert?

### ACLI Rovo Dev Workflow:
1. **ACLI Installation**: Lädt und installiert Atlassian CLI
2. **Authentifizierung**: `acli rovodev auth login` mit Ihren Zugangsdaten
3. **Repository-Sammlung**: Lädt alle Ihre starred Repositories via GitHub API
4. **KI-Analyse**: Sendet Repositories an Rovo Dev im **non-interaktiven Modus**
5. **JSON-Parsing**: Extrahiert Kategorien aus ACLI Box-formatierter Antwort
6. **README-Generierung**: Erstellt formatierte README mit **Kategorien-Navigation**
7. **Commit & Push**: Speichert beide Dateien automatisch

### Kategorisierung erfolgt nach:
- 💻 **Programmiersprachen** (Python, JavaScript, Go, etc.)
- 🛠️ **Technologie-Stacks** (Web, Mobile, AI/ML, DevOps)
- 🎯 **Anwendungsbereich** (Learning, Tools, Frameworks)
- 🏗️ **Domain** (Frontend, Backend, Data Science, Security)

## 📁 Ausgabe-Dateien

Nach der Ausführung finden Sie:

### ACLI Rovo Dev:
- **`README.md`**: Formatierter Markdown-Report mit **Kategorien-Übersicht**
- **`starred_repos_categorized_rovo.json`**: Rohdaten im JSON-Format

### OpenAI:
- **`README.md`**: Formatierter Markdown-Report  
- **`starred_repos_categorized.json`**: Rohdaten im JSON-Format

### README-Features:
- 📂 **Kategorien-Übersicht** am Anfang mit klickbaren Links
- 📊 **Statistik-Tabelle** nach Kategorien sortiert
- ⭐ **Repository-Details** (Stars, Sprache, Topics)
- 🕐 **Letzte Aktualisierung** und Metadaten

## 🎯 Beispiel-Kategorien

Die KI erstellt intelligente Kategorien wie:

- **🐍 Python & Data Science**
- **⚛️ React & Frontend**
- **🔧 DevOps & Infrastructure**
- **🤖 Machine Learning & AI**
- **📱 Mobile Development**
- **🎮 Game Development**
- **📚 Learning Resources**
- **🛠️ Developer Tools**

## ⚙️ Konfiguration

### Workflow anpassen

Bearbeiten Sie `.github/workflows/categorize-starred-repos.yml`:

```yaml
on:
  schedule:
    # Ändern Sie die Zeit (aktuell 02:00 UTC täglich)
    - cron: '0 2 * * *'
```

### Script-Parameter

Das Python-Script unterstützt Umgebungsvariablen:

- `GITHUB_USERNAME`: Ihr GitHub-Benutzername (automatisch gesetzt)
- `GITHUB_TOKEN`: GitHub API Token (automatisch gesetzt)
- `OPENAI_API_KEY`: OpenAI API-Schlüssel (manuell konfigurieren)

## 🔍 Troubleshooting

### Häufige Probleme:

1. **"Keine starred Repositories gefunden"**
   - Überprüfen Sie, ob Sie öffentliche starred Repositories haben
   - GitHub Token muss Berechtigung haben, Ihre starred Repos zu lesen

2. **"OpenAI API Fehler"**
   - Überprüfen Sie Ihren API-Schlüssel
   - Stellen Sie sicher, dass Sie Guthaben/Credits haben
   - GPT-4 Zugang erforderlich

3. **"Permission denied"**
   - Repository-Einstellungen → Actions → General → Workflow permissions → "Read and write permissions"

### Logs überprüfen:

Gehen Sie zu Actions → "Categorize Starred Repositories" → Letzter Run für Details

## 📊 Kosten

- **GitHub Actions**: Kostenlos für öffentliche Repositories
- **OpenAI API**: ~$0.01-0.05 pro Durchlauf (abhängig von Anzahl der Repositories)

## 🤝 Beitragen

1. Fork des Repositories
2. Feature Branch erstellen
3. Änderungen committen
4. Pull Request erstellen

## 📄 Lizenz

MIT License - siehe [LICENSE](LICENSE) für Details