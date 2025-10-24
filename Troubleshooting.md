# 🔧 Troubleshooting Guide

## 🚨 Häufige Probleme und Lösungen

## 🔥 ACLI Rovo Dev Probleme

### 1. \"⚠️ Rovo Dev Antwort enthält kein gültiges JSON\"

**Problem:** Die JSON-Antwort von Rovo Dev kann nicht geparst werden.

**Ursachen und Lösungen:**
- **ACLI Box-Formatierung:** Rovo Dev gibt JSON in CLI-Box-Format zurück (│ Zeichen)
  - ✅ **Gelöst** durch Parsing-Strategien 1-4 im aktuellen Script
- **Unvollständige Antwort:** JSON wird durch CLI-Formatierung abgeschnitten
  - ✅ **Gelöst** durch intelligente Zeilen-Zusammenfügung
- **Debug aktivieren:** Schauen Sie in den GitHub Actions Logs nach `🔍 Debug:` Nachrichten

### 2. \"❌ ACLI Authentifizierung fehlgeschlagen\"

**Problem:** `acli rovodev auth login` schlägt fehl.

**Lösung:**
1. Überprüfen Sie Ihre GitHub Secrets:
   - `ATLASSIAN_EMAIL`: Muss exakt Ihre Atlassian-E-Mail sein
   - `ATLASSIAN_API_TOKEN`: Muss gültiger API-Token sein
2. Erstellen Sie einen neuen API-Token bei [Atlassian Account Management](https://id.atlassian.com/manage-profile/security/api-tokens)
3. Stellen Sie sicher, dass Sie Zugriff auf Rovo Dev haben

### 3. \"⏰ Rovo Dev Timeout nach 5 Minuten\"

**Problem:** ACLI antwortet nicht innerhalb des Timeouts.

**Lösungen:**
- **Zu viele Repositories:** Reduzieren Sie die Anzahl durch Filter
- **ACLI-Server überlastet:** Versuchen Sie es später erneut
- **Timeout erhöhen:** Ändern Sie `timeout=300` zu `timeout=600` im Script

### 4. \"ℹ️ Rovo Dev nicht verfügbar, verwende regelbasierte Kategorisierung\"

**Problem:** Fallback auf regelbasierte Kategorisierung.

**Das ist normal wenn:**
- ACLI-Server temporär nicht verfügbar
- JSON-Parsing nach allen Strategien fehlschlägt
- Authentifizierung nicht erfolgreich

**Lösung:** Der Fallback funktioniert, aber für optimale Ergebnisse ACLI-Probleme beheben.

## 🤖 OpenAI Probleme

### 5. \"Fehlende Umgebungsvariable: OPENAI_API_KEY\"

**Problem:** Der OpenAI API-Schlüssel ist nicht konfiguriert.

**Lösung:**
1. Gehen Sie zu Repository → Settings → Secrets and variables → Actions
2. Erstellen Sie ein neues Secret mit dem Namen `OPENAI_API_KEY` (genau so geschrieben)
3. Fügen Sie Ihren OpenAI API-Schlüssel ein

### 2. "Permission denied" beim Push

**Problem:** GitHub Action hat keine Schreibberechtigung.

**Lösung:**
1. Repository → Settings → Actions → General
2. Unter "Workflow permissions" wählen Sie "Read and write permissions"
3. Speichern Sie die Einstellungen

### 3. "No starred repositories found"

**Problem:** Keine öffentlichen starred Repositories gefunden.

**Mögliche Ursachen:**
- Ihr Profil ist privat
- Sie haben keine öffentlichen starred Repositories
- GitHub Token hat keine Berechtigung

**Lösung:**
- Überprüfen Sie Ihre GitHub-Profileinstellungen
- Stellen Sie sicher, dass starred Repositories öffentlich sichtbar sind

### 4. OpenAI API Rate Limits

**Problem:** Zu viele API-Aufrufe in kurzer Zeit.

**Symptome:**
```
RateLimitError: You exceeded your current quota
```

**Lösung:**
- Überprüfen Sie Ihr OpenAI-Guthaben
- Reduzieren Sie die Anzahl der Repositories (Filter hinzufügen)
- Erhöhen Sie das Intervall zwischen den Läufen

### 5. GitHub API Rate Limits

**Problem:** Zu viele GitHub API-Aufrufe.

**Symptome:**
```
RateLimitExceeded: API rate limit exceeded
```

**Lösung:**
- Warten Sie bis zur nächsten Rate-Limit-Zurücksetzung
- Verwenden Sie ein Personal Access Token mit höheren Limits

## 🔍 Debug-Tipps

### Logs analysieren

**Für ACLI Rovo Dev:**
1. Gehen Sie zu Actions → \"Categorize Starred Repositories (Rovo)\"
2. Klicken Sie auf den letzten Lauf
3. Schauen Sie nach diesen wichtigen Log-Nachrichten:
   - `✅ ACLI installiert: acli version X.X.X`
   - `✅ ACLI Rovo Dev Login erfolgreich`
   - `🤖 Rovo Dev Antwort erhalten (X Zeichen)`
   - `🔍 Debug: Erste 500 Zeichen der Antwort:`
   - `✅ JSON erfolgreich geparst (Strategie X)`

**Für OpenAI:**
1. Gehen Sie zu Actions → \"Categorize Starred Repositories (OpenAI)\"
2. Erweitern Sie die Schritte für Details

### Lokales Testen

**ACLI Rovo Dev lokal testen:**
```bash
# 1. ACLI installieren
curl -o acli.tar.gz -L https://github.com/atlassian/atlassian-cli/releases/latest/download/acli_linux_amd64.tar.gz
tar -xzf acli.tar.gz
sudo mv acli /usr/local/bin/

# 2. Authentifizierung testen
acli rovodev auth login --email your-email@company.com --token

# 3. Rovo Dev Test
acli rovodev run "Kategorisiere diese Repositories: ..."

# 4. Script lokal ausführen
export GITHUB_TOKEN="your_token"
export ATLASSIAN_EMAIL="your_email"
export ATLASSIAN_API_TOKEN="your_token"
export GITHUB_USERNAME="your_username"

python scripts/categorize_starred_repos_rovo.py
```

**OpenAI lokal testen:**
```bash
# Umgebungsvariablen setzen
export GITHUB_TOKEN="your_token"
export OPENAI_API_KEY="your_key"
export GITHUB_USERNAME="your_username"

# Script lokal ausführen
python scripts/categorize_starred_repos.py
```

### Debug-Modus aktivieren

**ACLI Debug-Ausgaben:**
```python
# In categorize_starred_repos_rovo.py
print(f"🔍 Debug: Rovo Dev Antwort: {stdout[:1000]}")
print(f"🔍 JSON-Parsing Strategien: {strategy_used}")
print(f"🔍 Kategorien gefunden: {list(categories.keys())}")
```

**Allgemeine Debug-Ausgaben:**
```python
print(f"Verarbeite {len(repos)} Repositories...")
print(f"Erste 5 Repos: {[r['name'] for r in repos[:5]]}")
```

## 📞 Support

Bei weiteren Problemen:

1. **Erstellen Sie ein Issue** mit:
   - Fehlermeldung (vollständig)
   - GitHub Actions Logs
   - Ihre Konfiguration (ohne Secrets!)

2. **Überprüfen Sie bestehende Issues** für ähnliche Probleme

3. **Community-Support** im Discussions-Bereich