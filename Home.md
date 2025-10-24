# 🌟 GitHub Starred Repositories Categorizer Wiki

Willkommen zum Wiki des GitHub Starred Repositories Categorizer! Hier finden Sie alle Informationen zur Einrichtung, Nutzung und Anpassung der KI-gestützten Repository-Kategorisierung.

## 🚀 Verfügbare KI-Engines

### 🔥 **Atlassian CLI (ACLI) Rovo Dev**
- 🏢 **Enterprise-Ready** - Bewährte Atlassian-Lösung
- ✅ **Robust** - Automatische Fallback-Kategorisierung
- ✅ **Automatische Navigation** - Kategorien-Übersicht
- 🔧 **Einfache Einrichtung** - Atlassian-Zugangsdaten erforderlich

### 🤖 **OpenAI GPT-4** 
- ⚡ **Schnell** - Direkte API-Integration
- 🎯 **Anpassbar** - Custom Prompts möglich
- 🔧 **API-basiert** - OpenAI-Account erforderlich

## 📚 Dokumentation

### 🚀 [Setup Guide](SETUP.md)
Vollständige Anleitung zur Einrichtung beider Engines:
- Repository-Setup
- **ACLI Rovo Dev Konfiguration** (empfohlen)
- OpenAI API-Konfiguration (alternative)
- GitHub Secrets einrichten
- Workflow-Berechtigungen

### 🔧 [Konfiguration](Configuration.md)
Erweiterte Konfigurationsmöglichkeiten:
- Zeitplan anpassen
- Kategorien customizen
- Filter einrichten
- **ACLI vs OpenAI Vergleich**

### 🐛 [Troubleshooting](Troubleshooting.md)
Häufige Probleme und Lösungen:
- **ACLI JSON-Parsing-Probleme**
- **ACLI Authentifizierungs-Fehler**
- OpenAI API-Fehler beheben
- Permission-Probleme
- Workflow-Debugging

### 🎯 [Examples](Examples.md)
Beispiele und Anwendungsfälle:
- **ACLI Rovo Dev Prompts**
- OpenAI Custom Prompts
- Integration mit anderen Tools
- Community-Beispiele

## 🤖 Wie es funktioniert

Die GitHub Action läuft automatisch und:

1. **Sammelt** alle Ihre starred Repositories
2. **Analysiert** sie mit **ACLI Rovo Dev** oder OpenAI GPT-4
3. **Kategorisiert** sie intelligent mit **automatischer Navigation**
4. **Erstellt** einen übersichtlichen Report mit **Kategorien-Übersicht**
5. **Aktualisiert** automatisch Ihr Repository

## 📊 Aktuelle Kategorien

Die KI erstellt dynamische Kategorien basierend auf:
- **Technologie-Stack** (React, Python, Docker, etc.)
- **Anwendungsbereich** (Web, Mobile, AI/ML, DevOps)
- **Repository-Typ** (Framework, Tool, Learning Resource)
- **Popularität** und **Aktualität**

## 🔗 Quick Links

- 📋 [Vollständige Setup-Anleitung](SETUP.md)
- 🐛 [Häufige Probleme](Troubleshooting.md)
- 🎯 [Beispiele](Examples.md)
- 📝 [Contributing Guidelines](../CONTRIBUTING.md)

## 💡 Tipps

- **Regelmäßige Ausführung**: Die Action läuft täglich automatisch
- **Manuelle Ausführung**: Über GitHub Actions → "Run workflow"
- **Kategorien anpassen**: Bearbeiten Sie den KI-Prompt im Python-Script
- **Kosten optimieren**: Filtern Sie nach Mindest-Stars oder Sprachen

---

*Diese Dokumentation wird kontinuierlich aktualisiert. Bei Fragen erstellen Sie gerne ein Issue!*