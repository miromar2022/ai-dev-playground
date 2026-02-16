# HANDOVER.md

## Co jsme dělali v tomto sezení

### ✅ SESSION 3 - Branching, PR Workflow & Git Tools
**2026-02-16**

1. **Přidání `/handover` commandu** ✅
   - Implementace handover skill podle návrhu pro aktualizaci HANDOVER.md
   - Procvičení CLI příkazů a dokumentace

2. **Branching praktika** ✅
   - Vytvoření a správa feature branchí
   - Praktické cvičení s `git checkout -b`, správa lokálních branchí
   - Lepší pochopení workflow větvení

3. **PR vytvoření a zpracování** ✅
   - Tvorba pull requestů z příkazové řádky a GitHub webového rozhraní
   - Procvičení merge/request changes rozhodování
   - Interakce s GitHub workflow

4. **Git Graph rozšíření** ✅
   - Instalace Git Graph extension ve VS Code
   - Vizualizace commit historie a branchí
   - Užitečný nástroj pro pochopení Git struktury

5. **GitHub Copilot code review** ✅
   - Vyzkoušení automatického code review od Copilota na GitHub
   - Pochopení AI asistence v review procesu
   - Srovnání AI a ručního review

**Klíčová pozorování:**
- Git Graph výrazně pomáhá vizualizovat historii a branche
- GitHub Copilot poskytuje užitečné automatické review insights
- Branching a PR workflow je nyní prakticky pochopen

---

### ✅ SESSION 1 - GitHub & CLI Setup
1. **Kontrola VS Code workspace nastavení**
   - Zkontrolovali jsme `/vscode/ai-dev-playground.code-workspace`
   - Workspace má základní konfiguraci (title bar barva, WSL terminál)

2. **Instalace GitHub CLI (gh)**
   - Nainstalovali jsme GitHub CLI v2.86.0
   - Autentifikovali jsme se k GitHubu (miromar2022 account)

3. **Vytvoření GitHub repozitáře**
   - Vytvořili jsme repozitář `ai-dev-playground` přes `gh repo create`
   - Pushli jsme kód do `main` branche
   - Repozitář je na: https://github.com/miromar2022/ai-dev-playground

4. **Změna viditelnosti**
   - Změnili jsme repozitář ze `public` na `private`
   - Použili jsme: `gh repo edit ... --visibility private --accept-visibility-change-consequences`

### ✅ SESSION 2 - PR Workflow & Branching Practice
5. **Vytvoření HANDOVER.md dokumentace** ✅ MERGED (PR #2)
   - Dokumentace prvního sezení s analýzou, lekce a příští kroky
   - Branch: `docs/handover` → `main` (merge commit `49bce71`)

6. **Copilot SWE Agent aktivace** ✅ MERGED (PR #3)
   - Copilot automaticky fixnul češtinu: "pushen" → "automaticky nahraje"
   - Branch: `copilot/sub-pr-2` → `main` (merge commit `7e44c45`)
   - Učební bod: Jak AI asistent přispívá k projektu

7. **Nová PR od Copilota** (PR #4) 🔄 OPEN
   - "Add repository analysis and Git diff learning materials"
   - Branch: `copilot/analyze-repository-state`
   - Zaměření: Repository analysis a Git diff praktika

8. **Lokální nastavení CLI** (nové)
   - Vytvořen `.claude/settings.local.json` pro local config
   - Permissions: `Bash(gh pr list:*)`

---

## Co fungovalo a co ne

### ✅ Fungovalo
- `gh` instalace a setup s personal access tokenem
- `gh repo create` s local source a automatic push
- `gh auth status` ověření přihlášení
- `gh repo edit` pro změnu viditelnosti

### ⚠️ Problémy a řešení
| Problém | Příčina | Řešení |
|---------|--------|--------|
| `sudo` vyžadoval heslo | CLI nemá interaktivní terminal | Uživatel spustil instalaci ručně v terminálu |
| `gh auth login` timeout | Browser authentication failover | Pokus znovu + personal access token |
| `gh repo edit --private` unknown flag | Špatný flag | Použili jsme `--visibility private` |
| Merge konflikty v docs/handover | Branch zaostával za main | Synchronizace branche a rebase |
| Copilot PR reviews | Copilot dělal automatické opravy | Přehodnocení a schválení/mergování |

---

## Klíčová rozhodnutí a proč

1. **GitHub CLI namísto webového rozhraní**
   - Důvod: Uživatel chce učit se Git/GitHub ze CLI, ne GUI
   - Výhoda: Praktické cvičení pro reálný workflow

2. **Private repository**
   - Důvod: Lepší pro učební prostor (experimenty bez veřejnosti)
   - Flexibilita: Můžeme změnit později

3. **Personal access token pro auth**
   - Důvod: Browser timeout s device flow
   - Alternativa: Token je stabilnější pro CLI

---

## Lekce a gotchas

### 📚 Naučili jsme se
- `gh` je mocný nástroj pro automatizaci GitHub workflow
- GitHub CLI má svoje vlastní flaky – `gh auth login` může mít problémy
- Token-based auth je spolehlivější než browser device flow v WSL2

### ⚠️ Gotchas
- `gh` v WSL2 někdy má problémy s device flow authentication
- `gh repo edit` má spoustu flagů – `--visibility` je ten správný
- Personal access tokens mají expiraci – nezapomenout je obnovit
- Repozitář se automaticky nahraje s `gh repo create` – žádné manuální `git push`

---

## Příští kroky

### ✅ Již zvládnuté
- ✅ GitHub CLI instalace a setup
- ✅ Vytvoření GitHub repozitáře
- ✅ Feature branch workflow (docs/handover)
- ✅ Pull request vytvoření a review
- ✅ Git merge do main branche
- ✅ Práce s Copilot AI agentem

### Priorita 1️⃣ - Aktuálně (SESSION 3+)
1. **Merge konflikt - praktické cvičení** ⏳
   - Vytvoření dvou branchí s konfliktem ve stejném souboru
   - Vyzkoušení řešení konfliktu (`git merge`)
   - Cíl: Pochopit konflikt resolution workflow

2. **Rebase vs Merge srovnání** ⏳
   - Aplikace obou metod na stejné scenario
   - Porovnání Git historie mezi oběma přístupy
   - Cíl: Vědět kdy použít který postup

3. **PR #4 - Repository Analysis** 🔄
   - Review Copilota analýzu a Git diff materiály
   - Rozhodnout merge/request changes
   - Praktika: Porozumění vlastnímu kódu

4. **Repository cleanup** (pokud čas)
   - Smazat staré/closed branche
   - Verifikovat .gitignore nastavení

### Priorita 2️⃣ (SESSION 4+)
5. **Git tagging**
   - `git tag` pro označení verzí
   - Lightweight vs annotated tags
   - Praktika: Označení verzí v projektu

6. **.gitignore pokročilejší**
   - Procvičení pattern matchingu
   - Verifikace správnosti ignorování souborů

7. **Vytvořit README.md** – dokumentace projektu
8. **GitHub Actions** – CI/CD basic setup

### Priorita 3️⃣
6. **Pokročilé Git**
   - `git cherry-pick`
   - `git bisect`
   - `git reflog`
   - `git rebase -i` (interactive)
7. **Advanced Copilot workflows** – CLI customization

---

## Mapy důležitých souborů

```
ai-dev-playground/
├── CLAUDE.md                           # Kontext a instrukce pro AI
├── .vscode/
│   └── ai-dev-playground.code-workspace # VS Code workspace config
├── .git/                               # Lokální metadata Gitu (není verzovaná součást projektu)
└── .gitignore                          # Konfigurace ignorovaných souborů pro Git
```

### Remote repozitář
```
GitHub: https://github.com/miromar2022/ai-dev-playground
Status: PRIVATE
Main branch: main
Auth method: Personal access token
```

---

## Příkazy na reference

### GitHub CLI
```bash
# Kontrola autentifikace
gh auth status

# Vytvoření repozitáře
gh repo create ai-dev-playground --public --source=. --remote=origin --push

# Změna viditelnosti
gh repo edit miromar2022/ai-dev-playground --visibility private

# Kontrola detailů repozitáře
gh repo view miromar2022/ai-dev-playground --json visibility
```

### Git (příště)
```bash
# Kontrola remote
git remote -v

# Vytvoření a pushnutí branche
git checkout -b feature/name
git push -u origin feature/name

# Kontrola statusu
git status
git log --oneline
```

---

## Aktuální stav (2026-02-16 - Session 3)

### Repository Status
- **Branch:** main (aktuální)
- **Commits:** Celkem 19+ commits (aktualizace HANDOVER.md)
- **Merged PRs:** 2 (docs/handover + copilot/sub-pr-2)
- **Open PRs:** 1 (Copilot repository analysis)
- **Remote:** origin (GitHub - private)
- **Tools:** Git Graph extension installed, GitHub Copilot code review active

### Lokální větvě
```
- main (tracking origin/main) ✅
- docs/handover (merged ✓)
- sandbox/temp (stale - kandidát na smazání)
- copilot/* (remote - od AI agenta)
```

### Files Status
- `.claude/settings.local.json` - Nový, untracked (local permissions config)
- `.claude/commands/handover.md` - Aktualizován (tato session)
- CLAUDE.md, .vscode/*, .git/ - Standardní

## Poznámky pro příští session

- ✅ Repozitář je aktivní s pravidelnými PRs
- ✅ GitHub CLI je nainstalován a funguje
- ✅ Autentifikace je nastavena + local CLI config
- ✅ Copilot SWE agent je integrován a přispívá
- ✅ Git Graph extension je nainstalován pro vizualizaci
- ✅ /handover skill je implementován a funkční
- ⚠️ PR #4 čeká na review a rozhodnutí merge
- ⚠️ Staré branche (sandbox/temp) čekají na cleanup
- 💡 Příští kroky: Merge konflikt praktika → Rebase vs Merge srovnání → Git tagging

---

## Git Statistics

| Metrika | Hodnota |
|---------|---------|
| **Total Commits** | 18 |
| **Merged PRs** | 2 |
| **Open PRs** | 1 |
| **Branches** | 3 local + 4 remote |
| **Last update** | 2026-02-12 20:12 UTC |
| **Repository** | Private, GitHub |

---

**Sessions průběh:**
- Session 1 (2026-02-09): Repo setup, GitHub CLI, PR creation
- Session 2 (2026-02-12): PR merging, AI integration, branching practice
- Session 3 (2026-02-16): /handover skill, branching practice, Git Graph, Copilot review

**Aktuální status:** 🚀 Repository fully operational with Git tools & AI integration, moving to intermediate Git techniques

**Co dělat dál:** 📋 Merge conflict resolution → Rebase vs Merge comparison → Git tagging → GitHub Actions
