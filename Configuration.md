# ⚙️ Konfiguration

## 🚀 KI-Engine auswählen

### ACLI Rovo Dev vs OpenAI Vergleich

| Feature | ACLI Rovo Dev | OpenAI GPT-4 |
|---------|---------------|--------------|
| **Setup** | 🔧 Atlassian-Zugangsdaten | 🔧 API-Key erforderlich |
| **Kategorien-Navigation** | ✅ Automatisch | ❌ Manuell |
| **Geschwindigkeit** | 🐌 Langsamer (5-10 Min) | ⚡ Schneller (1-3 Min) |
| **Zuverlässigkeit** | ✅ Robust mit Fallback | ✅ Sehr zuverlässig |
| **Anpassbarkeit** | 🔧 Begrenzt | ✅ Voll anpassbar |
| **Integration** | 🏢 Enterprise-fokussiert | 🤖 API-fokussiert |

**Wählen Sie die Engine, die am besten zu Ihren Anforderungen passt.**

## 🕐 Zeitplan anpassen

**Für ACLI Rovo Dev** - Bearbeiten Sie `.github/workflows/categorize-starred-repos-rovo.yml`:
**Für OpenAI** - Bearbeiten Sie `.github/workflows/categorize-starred-repos-openai.yml`:

```yaml
on:
  schedule:
    # Täglich um 02:00 UTC (Standard)
    - cron: '0 2 * * *'
    
    # Alternativ: Wöchentlich Sonntags um 06:00 UTC
    # - cron: '0 6 * * 0'
    
    # Alternativ: Monatlich am 1. um 08:00 UTC
    # - cron: '0 8 1 * *'
```

## 🎯 Kategorisierung anpassen

### ACLI Rovo Dev Prompt anpassen

Bearbeiten Sie `scripts/categorize_starred_repos_rovo.py` in der `create_categorization_prompt` Funktion:

```python
def create_categorization_prompt(self, repos: List[Dict[str, Any]]) -> str:
    prompt = f"""
    Analysiere diese {len(repos)} GitHub Repositories und kategorisiere sie intelligent.
    
    ANPASSUNG HIER:
    - Fokus auf spezifische Technologien (z.B. nur Web-Development)
    - Eigene Kategorienamen (z.B. "Frontend Magic" statt "Frontend")
    - Spezielle Filterkriterien (z.B. nur aktive Projekte)
    
    Erstelle sinnvolle Kategorien basierend auf:
    - Hauptzweck und Anwendungsbereich
    - Technologie-Stack und Programmiersprachen  
    - Zielgruppe (Entwickler, Lernende, Enterprise)
    - IHRE EIGENEN KRITERIEN HIER
    
    Antworte NUR mit gültigem JSON in diesem Format:
    {{
      "Kategorie 1": ["repo1", "repo2"],
      "Kategorie 2": ["repo3", "repo4"]
    }}
    """
```

### OpenAI Prompt anpassen

Bearbeiten Sie `scripts/categorize_starred_repos.py` in der `categorize_with_ai` Funktion:

```python
prompt = f"""
Analysiere die folgenden {len(repos)} GitHub Repositories und kategorisiere sie.

DEINE ANPASSUNGEN HIER:
- Fokus auf spezifische Technologien
- Eigene Kategorienamen
- Spezielle Filterkriterien

Erstelle Kategorien basierend auf:
- Programmiersprachen (JavaScript, Python, Go, etc.)
- Frameworks (React, Vue, Django, etc.) 
- Anwendungsbereich (Web, Mobile, Desktop, etc.)
- IHRE EIGENEN KRITERIEN HIER

Repositories:
{''.join(repo_summaries)}
"""
```

### Beispiel-Anpassungen

**Fokus auf Web-Development:**
```python
prompt = """
Kategorisiere diese Repositories für einen Frontend-Entwickler:
- Frontend Frameworks (React, Vue, Angular)
- CSS & Styling (Tailwind, Bootstrap, etc.)
- Build Tools (Webpack, Vite, etc.)
- Backend APIs (Node.js, Express, etc.)
- Learning Resources
"""
```

**Fokus auf Data Science:**
```python
prompt = """
Kategorisiere für einen Data Scientist:
- Machine Learning (TensorFlow, PyTorch, etc.)
- Data Analysis (Pandas, NumPy, etc.)
- Visualization (Matplotlib, D3.js, etc.)
- Databases (PostgreSQL, MongoDB, etc.)
- Research Papers & Datasets
"""
```

## 🔍 Filterung hinzufügen

### Nach Mindest-Stars filtern

```python
def fetch_starred_repos(self) -> List[Dict[str, Any]]:
    MIN_STARS = 100  # Nur Repos mit 100+ Stars
    
    for repo in user.get_starred():
        if repo.stargazers_count >= MIN_STARS:
            # ... Repository hinzufügen
```

### Nach Sprachen filtern

```python
ALLOWED_LANGUAGES = ['Python', 'JavaScript', 'TypeScript', 'Go']

for repo in user.get_starred():
    if repo.language in ALLOWED_LANGUAGES:
        # ... Repository hinzufügen
```

### Nach Aktualität filtern

```python
from datetime import datetime, timedelta

# Nur Repos, die in den letzten 2 Jahren aktualisiert wurden
cutoff_date = datetime.now() - timedelta(days=730)

for repo in user.get_starred():
    if repo.updated_at > cutoff_date:
        # ... Repository hinzufügen
```

## 📊 Report-Format anpassen

### Sortierung ändern

In `generate_markdown_report`:

```python
# Nach Stars sortieren (Standard)
sorted_repos = sorted(repos, key=lambda x: x['stars'], reverse=True)

# Nach Datum sortieren (neueste zuerst)
sorted_repos = sorted(repos, key=lambda x: x['updated_at'], reverse=True)

# Nach Name sortieren (alphabetisch)
sorted_repos = sorted(repos, key=lambda x: x['name'].lower())
```

### Zusätzliche Informationen

```python
# Weitere Repository-Details hinzufügen
details.append(f"📅 **Letzte Aktualisierung:** {repo['updated_at'][:10]}")
details.append(f"📝 **Issues:** {repo.get('open_issues', 0)}")
details.append(f"👥 **Contributors:** {repo.get('contributors_count', 'N/A')}")
```

## 🔐 Sicherheit

### API-Limits respektieren

```python
import time

# Pause zwischen API-Calls
time.sleep(0.1)  # 100ms Pause

# Batch-Processing für große Mengen
def process_in_batches(repos, batch_size=50):
    for i in range(0, len(repos), batch_size):
        batch = repos[i:i + batch_size]
        # ... verarbeiten
        time.sleep(1)  # Pause zwischen Batches
```

### Error Handling verbessern

```python
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

try:
    # ... API calls
except Exception as e:
    logger.error(f"Fehler: {e}")
    # Fallback-Verhalten
```

## 🚀 Performance-Optimierung

### Caching implementieren

```python
import json
from pathlib import Path

def load_cache():
    cache_file = Path("repo_cache.json")
    if cache_file.exists():
        return json.loads(cache_file.read_text())
    return {}

def save_cache(data):
    Path("repo_cache.json").write_text(json.dumps(data))
```

### Parallele Verarbeitung

```python
from concurrent.futures import ThreadPoolExecutor

def process_repo_batch(repo_batch):
    # ... verarbeiten
    return results

with ThreadPoolExecutor(max_workers=5) as executor:
    futures = [executor.submit(process_repo_batch, batch) for batch in batches]
    results = [future.result() for future in futures]
```