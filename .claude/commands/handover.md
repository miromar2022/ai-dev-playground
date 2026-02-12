# HANDOVER.md

## Co jsme dělali v tomto sezení

### ✅ Hotovo
1. **Kontrola VS Code workspace nastavení**
   - Zkontrolovali jsme `/vscode/ai-dev-playground.code-workspace`
   - Workspace má základní konfiguraci (title bar barva, WSL terminal)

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

### Priorita 1️⃣
1. **Rozšířit .gitignore** – případně doplnit další pravidla ignorování
2. **Vytvořit README.md** – dokumentace projektu
3. **Vyzkoušet branching**
   - Feature branch: `git checkout -b feature/something`
   - Push: `git push -u origin feature/something`

### Priorita 2️⃣
4. **Git merge vs rebase praktika**
   - Vytvořit konflikt a vyřešit ho
   - Vyzkoušet oba workflows

5. **GitHub workflow**
   - Pull request (PR) praktika
   - Code review (vlastní review)
   - Merge strategie

### Priorita 3️⃣
6. **Pokročilé Git**
   - `git cherry-pick`
   - `git bisect`
   - `git reflog`
   - `git rebase -i` (interactive)

---

## Mapy důležitých souborů

```
ai-dev-playground/
├── CLAUDE.md                           # Kontext a instrukce pro AI
├── .vscode/
│   └── ai-dev-playground.code-workspace # VS Code workspace config
├── .git/                               # Git repository
└── .gitignore                          # Soubor pro ignorování souborů v Git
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

## Poznámky pro příští session

- ✅ Repozitář je hotový a čekající na kód
- ✅ GitHub CLI je nainstalován a funguje
- ✅ Autentifikace je nastavena
- ⚠️ VS Code workspace by mohl mít lepší nastavení (extensions, formáter, atd.)
- 💡 Příští krok: Zkontrolovat existující .gitignore a vytvořit README pro projekt

---

**Session skončen:** 2026-02-09
**Trvání:** ~30 minut
**Výsledek:** ✅ Repozitář ready na GitHubu, CLI nastavený, připravený na Git learning
