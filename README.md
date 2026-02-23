# stsai-skills

Kolekcja skilli dla Claude Code od [STSAI](https://stsai.pl)

## Instalacja

### Claude Code (CLI)

Dodaj marketplace:

```bash
/plugin marketplace add stsai-pl/stsai-skills
```

Zainstaluj plugin:

```bash
/plugin install stsai@stsai-skills
```

### Codex CLI

Skopiuj zawartość /skills do katalogu skilli Codex (zwykle `~/.codex/skills`)


### Dostępne skille

| Skill | Description |
|-------|-------------|
| analysis-to-prd | Pozwala metodycznie przekształcić odpowiedzi dostarczone przez analizę wymagań w możliwie kompletny szkic Product Requirements Document (PRD). |


### Przykład użycia

```cmd
Stwórz PRD na podstawie @analiza_wymagan.md oraz pozostałych dokumentwów /analysis-to-prd
```