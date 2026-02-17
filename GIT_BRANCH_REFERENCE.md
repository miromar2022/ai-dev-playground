# 🚀 Git Branch - Rychlá Referenční Příručka

Kompaktní přehled nejčastějších příkazů pro práci s větvemi v Gitu.

---

## 📋 Základní operace s větvemi

### Zobrazení větví

```bash
# Zobraz lokální větve
git branch

# Zobraz všechny větve (lokální + remote)
git branch -a

# Zobraz větve s detaily
git branch -vv

# Zobraz remote větve
git branch -r
```

### Vytvoření větve

```bash
# Vytvoř novou větev (nezpůsobí switch)
git branch nazev-vetve

# Vytvoř větev a přepni se na ni
git checkout -b nazev-vetve

# Moderní syntax (Git 2.23+)
git switch -c nazev-vetve
```

### Přepínání mezi větvemi

```bash
# Přepni se na existující větev
git checkout nazev-vetve

# Moderní syntax (Git 2.23+)
git switch nazev-vetve

# Přepni se na předchozí větev
git checkout -
git switch -
```

### Smazání větve

```bash
# Smaž lokální větev (bezpečné - chrání nepřipojené změny)
git branch -d nazev-vetve

# Vynuceně smaž větev
git branch -D nazev-vetve

# Smaž remote větev
git push origin --delete nazev-vetve
```

---

## 🔍 Analýza a porovnávání

### Historie commitů

```bash
# Grafická historie všech větví
git log --oneline --graph --all --decorate

# Historie pouze aktuální větve
git log --oneline -10

# Commity na vetve1, které nejsou ve vetve2
git log vetve2..vetve1 --oneline

# Zobraz detaily konkrétního commitu
git show hash_commitu
git show HEAD
```

### Porovnání větví

```bash
# Statistiky rozdílů mezi větvemi
git diff vetev1 vetev2 --stat

# Detailní rozdíly
git diff vetev1 vetev2

# Rozdíly v konkrétním souboru
git diff vetev1 vetev2 -- cesta/k/souboru

# Porovnání s main větví
git diff main HEAD --stat
git diff origin/main HEAD --stat
```

### Informace o větvích

```bash
# Zobraz remote konfiguraci
git remote -v

# Detaily o origin
git remote show origin

# Na které větvi jsem?
git branch --show-current

# Hash aktuálního commitu
git rev-parse HEAD
```

---

## 🔄 Synchronizace s remote

### Fetch vs Pull

```bash
# Stáhni změny BEZ merge (bezpečné)
git fetch origin

# Stáhni změny a mergni do aktuální větve
git pull origin nazev-vetve

# Pull s rebase místo merge
git pull --rebase origin nazev-vetve
```

### Push

```bash
# Nahraj aktuální větev
git push

# Nahraj konkrétní větev
git push origin nazev-vetve

# První push nové větve (nastav tracking)
git push -u origin nazev-vetve
git push --set-upstream origin nazev-vetve

# Vynucené nahrání (POZOR! Používej opatrně)
git push --force-with-lease origin nazev-vetve
```

---

## 🌿 Merge a Rebase

### Merge (spojení větví)

```bash
# Mergni vetev-zdroj do aktuální větve
git merge vetev-zdroj

# Merge bez fast-forward (vytvoří merge commit)
git merge --no-ff vetev-zdroj

# Zruš merge (pokud vznikly konflikty)
git merge --abort
```

### Rebase (přesunutí větve na jiný základ)

```bash
# Rebasuj aktuální větev na main
git rebase main

# Interaktivní rebase (editace historie)
git rebase -i HEAD~3

# Pokračuj po vyřešení konfliktů
git rebase --continue

# Zruš rebase
git rebase --abort
```

---

## 🔧 Pokročilé operace

### Tracking větví

```bash
# Nastav tracking pro aktuální větev
git branch --set-upstream-to=origin/nazev-vetve

# Zobraz tracking informace
git branch -vv
```

### Přejmenování větve

```bash
# Přejmenuj aktuální větev
git branch -m novy-nazev

# Přejmenuj jinou větev
git branch -m stary-nazev novy-nazev

# Přejmenuj i na remote
git push origin :stary-nazev novy-nazev
git push origin -u novy-nazev
```

### Cherry-pick (přenes konkrétní commit)

```bash
# Aplikuj commit z jiné větve
git cherry-pick hash_commitu

# Aplikuj rozsah commitů
git cherry-pick hash1..hash2
```

---

## 📊 Užitečné aliasy

Přidej si tyto aliasy do `~/.gitconfig`:

```ini
[alias]
    # Grafická historie
    tree = log --oneline --graph --all --decorate
    
    # Kompaktní status
    st = status -sb
    
    # Seznam větví s popisem
    br = branch -vv
    
    # Rychlé přepínání
    sw = switch
    swc = switch -c
    
    # Poslední commit
    last = log -1 HEAD --stat
    
    # Historie aktuální větve
    hist = log --oneline --graph --decorate -10
    
    # Porovnání s main
    diffm = diff origin/main HEAD --stat
```

Použití:
```bash
git tree    # Místo git log --oneline --graph --all --decorate
git st      # Místo git status
git br      # Místo git branch -vv
```

---

## 💡 Časté situace

### Zapomněl jsem na jaké větvi jsem

```bash
git branch --show-current
# nebo
git status
```

### Chci vidět změny před merge

```bash
git diff main...feature --stat
git log main..feature --oneline
```

### Chci začít znovu (reset větve)

```bash
# Reset na konkrétní commit (POZOR! Ztratíš změny)
git reset --hard hash_commitu

# Reset na origin (zahoď lokální změny)
git reset --hard origin/nazev-vetve
```

### Změny nejsou na správné větvi

```bash
# Ulož změny
git stash

# Přepni na správnou větev
git switch spravna-vetev

# Aplikuj změny
git stash pop
```

### Chci aktualizovat svou větev o změny z main

```bash
# Varianta 1: Merge
git checkout moje-vetev
git merge main

# Varianta 2: Rebase (čistší historie)
git checkout moje-vetev
git rebase main
```

---

## ⚠️ Důležitá upozornění

### ❌ NIKDY nedělej na veřejných větvích:
- `git push --force` (jen `--force-with-lease` pokud je to nutné)
- `git rebase` po pushnutí
- `git reset --hard` na sdílené větvi

### ✅ VŽDY před push:
- `git status` - Zkontroluj stav
- `git log --oneline -5` - Zkontroluj commity
- `git diff origin/vetev` - Zkontroluj rozdíly

### 💾 Bezpečnostní síť:
```bash
# Git uchovává vše v reflog 30-90 dní
git reflog

# Vrať se k předchozímu stavu
git reset --hard HEAD@{1}
```

---

## 🎯 Best Practices

### Pojmenování větví

```
feature/login-system        # Nová funkce
bugfix/api-timeout          # Oprava bugu
hotfix/security-patch       # Urgentní oprava
docs/update-readme          # Dokumentace
refactor/user-service       # Refaktoring
test/add-unit-tests         # Testy
```

### Workflow větví

```
main (produkce)
  ├── develop (vývoj)
  │     ├── feature/feature-1
  │     ├── feature/feature-2
  │     └── bugfix/bug-1
  └── hotfix/critical-fix
```

### Před merge do main:

1. ✅ Aktualizuj větev: `git pull origin main`
2. ✅ Vyřeš konflikty lokálně
3. ✅ Spusť testy
4. ✅ Code review přes Pull Request
5. ✅ Merge po schválení

---

## 🔗 Související dokumenty

- **[BRANCH_ANALYSIS.md](BRANCH_ANALYSIS.md)** - Detailní analýza aktuální větve
- **[02-branch-analysis-tutorial.md](git-exercises/02-branch-analysis-tutorial.md)** - Kompletní tutoriál
- **[REPOSITORY_ANALYSIS.md](REPOSITORY_ANALYSIS.md)** - Analýza celého repozitáře

---

## 📚 Další odkazy

- [Pro Git - Branching](https://git-scm.com/book/cs/v2/V%C4%9Btve-v-syst%C3%A9mu-Git-V%C4%9Btve-v-kostce)
- [Git Branch Docs](https://git-scm.com/docs/git-branch)
- [Atlassian Git Branching](https://www.atlassian.com/git/tutorials/using-branches)

---

**Vytvořeno:** 2026-02-17  
**Pro rychlý přístup:** Vytvoř si záložku nebo zkopíruj užitečné příkazy!
