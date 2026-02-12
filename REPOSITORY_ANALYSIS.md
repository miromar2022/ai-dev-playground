# Analýza stavu repozitáře ai-dev-playground

**Datum analýzy:** 2026-02-12  
**Analyzovaná větev:** `copilot/analyze-repository-state`

## 📊 Aktuální stav repozitáře

### Základní informace
- **Repository:** `miromar2022/ai-dev-playground`
- **Aktuální větev:** `copilot/analyze-repository-state`
- **Poslední commit:** `3959425 - Initial plan`
- **Working tree:** ✅ Clean (žádné neuložené změny)
- **Staging area:** ✅ Prázdná (žádné změny připravené k commitu)

### Struktura souborů
```
ai-dev-playground/
├── .git/              # Git metadata
├── .gitignore         # Pravidla pro ignorované soubory
├── .vscode/           # VS Code konfigurace
└── CLAUDE.md          # Instrukce pro AI asistenta
```

## 🔍 Co znamená "Clean working tree"?

Když Git hlásí **"nothing to commit, working tree clean"**, znamená to:

1. ✅ **Všechny změny jsou commitnuté** - Není žádný rozdíl mezi tvým working directory a posledním commitem
2. ✅ **Staging area je prázdná** - Nemáš žádné soubory připravené k commitu pomocí `git add`
3. ✅ **Žádné nesledované soubory** - Všechny soubory jsou buď commitnuté, nebo ignorované (.gitignore)

### Vizualizace Git stavů

```
┌──────────────────────┐
│  Working Directory   │ ← Tady měníš soubory
└──────────────────────┘
          │
          │ git add
          ▼
┌──────────────────────┐
│   Staging Area       │ ← Příprava na commit
│   (Index)            │
└──────────────────────┘
          │
          │ git commit
          ▼
┌──────────────────────┐
│  Local Repository    │ ← Uložené commity
│  (.git directory)    │
└──────────────────────┘
          │
          │ git push
          ▼
┌──────────────────────┐
│  Remote Repository   │ ← GitHub
│  (origin)            │
└──────────────────────┘
```

## 📚 Vysvětlení Git diff příkazů

### `git diff` (bez parametrů)
**Porovnává:** Working Directory ↔️ Staging Area

```bash
git diff
```

**Ukáže ti:**
- Změny v souborech, které jsi upravil, ale ještě jsi je nepřidal (`git add`)
- Pokud je výstup prázdný = žádné necommitnuté změny v pracovním adresáři

**Příklad:**
```bash
# Upravíš soubor
echo "nový text" >> file.txt

# Uvidíš změny
git diff  # Ukáže ti, co jsi přidal

# Přidáš do staging
git add file.txt

# Už neuvidíš nic
git diff  # Prázdný výstup (změny jsou ve staging area)
```

### `git diff --cached` (nebo `git diff --staged`)
**Porovnává:** Staging Area ↔️ Poslední commit

```bash
git diff --cached
```

**Ukáže ti:**
- Změny, které jsi přidal do staging area (`git add`), ale ještě jsi necommitl
- Co se dostane do příštího commitu

**Příklad:**
```bash
# Změny ve staging area
git add file.txt

# Uvidíš, co bude v příštím commitu
git diff --cached  # Ukáže změny
```

### `git diff HEAD`
**Porovnává:** Working Directory ↔️ Poslední commit

```bash
git diff HEAD
```

**Ukáže ti:**
- VŠECHNY změny (staged i unstaged) oproti poslednímu commitu
- Kombinace předchozích dvou příkazů

### `git diff <branch1> <branch2>`
**Porovnává:** Dvě větve nebo commity mezi sebou

```bash
git diff main feature-branch
```

**Ukáže ti:**
- Rozdíly mezi dvěma větvemi
- Co se změnilo mezi dvěma konkrétními commity

## 🌳 Stav větví

### Dostupné větve
- `copilot/analyze-repository-state` (aktuální)
  - Poslední commit: `3959425 - Initial plan`
  - Synchronizována s remote: ✅ Up to date

### Historie commitů
```
* 3959425 (HEAD → copilot/analyze-repository-state, origin/copilot/analyze-repository-state) Initial plan
* 92c2020 (grafted) test 2026-02-10_211633
```

**Co znamená `HEAD`?**
- HEAD je ukazatel na aktuální pozici ve tvé Git historii
- Ukazuje na commit, na kterém právě pracuješ
- Obvykle ukazuje na vrchol aktuální větve

## 📝 Obsah klíčových souborů

### CLAUDE.md
Tento soubor obsahuje:
- ✅ Tvůj profil jako studenta Gitu
- ✅ Cíle učení (branching, merge, rebase, PR workflow...)
- ✅ Instrukce pro AI, jak s tebou pracovat
- ✅ Aktuální úroveň znalostí

### .gitignore
Soubor konfiguruje, které soubory Git ignoruje:
- OS specifické soubory (.DS_Store, Thumbs.db)
- IDE konfigurace (.idea/, *.swp)
- Citlivé soubory (.env)
- Dependencies (node_modules/, __pycache__)
- Build artifacts (dist/, build/)
- Dočasné soubory (*.tmp, *.bak)

## 🎯 Praktická cvičení

### Cvičení 1: Experimentuj s `git diff`
```bash
# 1. Vytvoř nový soubor
echo "První řádek" > test.txt

# 2. Zkontroluj stav
git status  # Uvidíš "untracked file"
git diff    # Neuvidíš nic (nové soubory se neobjevují v diff)

# 3. Přidej soubor
git add test.txt
git diff         # Stále nic (je ve staging)
git diff --cached # Uvidíš nový soubor!

# 4. Uprav soubor
echo "Druhý řádek" >> test.txt
git diff         # Uvidíš nový řádek
git diff --cached # Uvidíš původní verzi (staged)

# 5. Ukliď
git restore test.txt  # Zruší změny
git restore --staged test.txt  # Odebere ze staging
rm test.txt
```

### Cvičení 2: Prozkoumej historii
```bash
# Zobraz historii s grafy
git log --oneline --graph --all

# Zobraz konkrétní commit
git show 3959425

# Zobraz, co se změnilo v posledním commitu
git show HEAD
```

### Cvičení 3: Vytvoř si pokusnou větev
```bash
# Vytvoř novou větev pro experimenty
git checkout -b moje-prvni-vetev

# Udělej nějaké změny
echo "# Můj první experiment" > experiment.md
git add experiment.md
git commit -m "První commit v nové větvi"

# Vrať se zpět
git checkout copilot/analyze-repository-state

# Smaž pokusnou větev
git branch -d moje-prvni-vetev
```

## 📖 Další kroky v učení

Podle tvého profilu v CLAUDE.md chceš zvládnout:

### Hned teď můžeš zkusit:
1. ✅ **Branching** - Vytvoření, přepínání a mazání větví
2. ✅ **Staging area** - Práce s `git add`, `git restore --staged`
3. ✅ **Git diff** - Různé varianty porovnávání změn

### Další témata k prozkoumání:
1. 🔄 **Merge vs Rebase** - Dva způsoby začlenění změn
2. ⚔️ **Řešení konfliktů** - Co dělat, když se stejný kód mění na více místech
3. 🔖 **Tagy** - Značkování důležitých commitů (např. releases)
4. 📝 **Pull Request workflow** - Jak přispívat do projektů
5. 🤖 **GitHub Actions** - Automatizace (CI/CD)

## 🔗 Užitečné příkazy - cheatsheet

```bash
# Status
git status                  # Aktuální stav repozitáře
git log --oneline -10      # Posledních 10 commitů
git branch -a              # Všechny větve

# Porovnávání
git diff                   # Working dir vs staging
git diff --cached          # Staging vs last commit
git diff HEAD              # Working dir vs last commit
git diff main feature      # Mezi větvemi

# Staging
git add file.txt           # Přidat soubor do staging
git add .                  # Přidat všechny změny
git restore --staged file  # Odebrat ze staging
git restore file           # Zrušit změny v working dir

# Commits
git commit -m "zpráva"     # Commitnout staged změny
git commit -am "zpráva"    # Add + commit v jednom

# Větve
git branch                 # Seznam lokálních větví
git branch nova-vetev      # Vytvořit novou větev
git checkout vetev         # Přepnout na větev
git checkout -b nova       # Vytvořit a přepnout
git branch -d vetev        # Smazat větev

# Remote
git push                   # Poslat změny na GitHub
git pull                   # Stáhnout změny z GitHubu
git fetch                  # Stáhnout info bez merge
```

## 💡 Tipy a triky

1. **Používej `git status` často** - Je to bezpečný příkaz, který ti vždy řekne, kde se nacházíš
2. **Před commitováním zkontroluj diff** - `git diff --cached` ti ukáže, co přesně comituješ
3. **Piš popisné commit zprávy** - "Přidán login formulář" je lepší než "změny"
4. **Experimentuj bez obav** - V nové větvi můžeš zkoušet cokoliv a pak ji prostě smazat
5. **Git reflog je tvůj záchranný kruh** - Pokud něco pokazíš, `git reflog` ti ukáže historii všech operací

## ❓ FAQ

**Q: Ztratil jsem změny, co teď?**  
A: `git reflog` + `git checkout <commit-hash>`

**Q: Jak vrátím poslední commit?**  
A: `git reset --soft HEAD~1` (vrátí commit, ale zachová změny)

**Q: Jak změním zprávu posledního commitu?**  
A: `git commit --amend -m "Nová zpráva"`

**Q: Jak zjistím, kdo změnil konkrétní řádek?**  
A: `git blame file.txt`

**Q: Rozdíl mezi merge a rebase?**  
A: Merge vytvoří merge commit, rebase přepíše historii. O tom více v dalším cvičení!

---

**Vytvořeno:** AI asistent pro učení Gitu  
**Pro další dotazy:** Ptej se, neboj se experimentovat! 🚀
