# 🌳 Git Tutoriál 02: Analýza větví (Branches)

## 🎯 Co se naučíš

V tomto tutoriálu se naučíš:
- Zobrazovat a analyzovat větve
- Porovnávat větve mezi sebou
- Rozumět historii commitů
- Používat `git log` s pokročilými parametry
- Analyzovat rozdíly mezi větvemi

**Předpoklady:** Znalost základních Git příkazů (add, commit, push, pull)  
**Časová náročnost:** 20-30 minut  
**Obtížnost:** ⭐⭐ Mírně pokročilé

---

## 📚 Teoretický úvod

### Co jsou větve?

Větev (branch) v Gitu je **nezávislá vývojová linie**. Představ si ji jako kopiu tvého kódu, kde můžeš experimentovat bez ovlivnění hlavního (main) kódu.

```
      A---B---C  (main)
           \
            D---E---F  (feature)
```

- Main větev obsahuje stabilní kód (commity A, B, C)
- Feature větev obsahuje novou funkcionalitu (commity D, E, F)
- Obě větve sdílí společnou historii (commity A, B)

### Proč používat větve?

✅ **Izolace změn** - Experimentuj bez strachu pokazit hlavní kód  
✅ **Paralelní vývoj** - Více lidí může pracovat současně  
✅ **Feature development** - Každá nová funkce má svou větev  
✅ **Bug fixing** - Opravy v separátních větvích  
✅ **Code review** - Pull requesty mezi větvemi

---

## 💻 Praktická část

### Krok 1: Zjisti aktuální větev

**Příkaz:**
```bash
git branch
```

**Co dělá:**
- Zobrazí seznam všech lokálních větví
- Aktuální větev je označena hvězdičkou `*` a zelenou barvou

**Příklad výstupu:**
```
  main
* copilot/analyze-branch
  feature/new-feature
```

**Vysvětlení:**
- `*` značí, že jsi na větvi `copilot/analyze-branch`
- Ostatní větve jsou lokálně dostupné, ale nejsi na nich

---

### Krok 2: Zobraz všechny větve (včetně remote)

**Příkaz:**
```bash
git branch -a
```

**Alternativy:**
```bash
git branch --all          # Stejné jako -a
git branch -r             # Pouze remote větve
```

**Příklad výstupu:**
```
* copilot/analyze-branch
  main
  remotes/origin/copilot/analyze-branch
  remotes/origin/main
  remotes/origin/feature/old-feature
```

**Vysvětlení:**
- Větve bez prefixu `remotes/` jsou lokální
- `remotes/origin/...` jsou větve na GitHubu
- `origin` je výchozí název pro remote repozitář

---

### Krok 3: Zobraz detaily o větvích

**Příkaz:**
```bash
git branch -vv
```

**Příklad výstupu:**
```
* copilot/analyze-branch d77ceb2 [origin/copilot/analyze-branch] Initial plan
  main                   8d4dd86 [origin/main] Feature/handover skill
```

**Co vidíš:**
- Název větve
- Hash posledního commitu (d77ceb2)
- Tracking branch [origin/...]
- Zpráva posledního commitu

**Užitečné varianty:**
```bash
git branch -v            # Bez tracking informací
git branch -vv --color   # S barevným výstupem
```

---

### Krok 4: Grafická historie commitů

**Základní příkaz:**
```bash
git log --oneline --graph --all --decorate
```

**Co jednotlivé parametry dělají:**
- `--oneline` - Jeden commit = jeden řádek
- `--graph` - ASCII grafika větvení
- `--all` - Všechny větve (ne jen aktuální)
- `--decorate` - Zobrazí názvy větví a tagy

**Příklad výstupu:**
```
* d77ceb2 (HEAD -> copilot/analyze-branch, origin/copilot/analyze-branch) Initial plan
* 19794ff Přidána kompletní analýza repozitáře a Git tutoriály
* 8d4dd86 (origin/main) Feature/handover skill (#5)
* 6e0a51d Update HANDOVER.md with Session 2 progress
*   49bce71 Merge pull request #2
|\  
| * cfa681d Rephrase to natural Czech
| * f59f220 Fix Czech grammar
```

**Vysvětlení symbolů:**
- `*` - Commit
- `|` - Přímá linie historie
- `\` `/` - Větvení a spojování
- `(HEAD -> ...)` - Kde jsi právě teď
- `(origin/...)` - Remote větve

**Praktický tip - vytvoř si alias:**
```bash
git config --global alias.tree "log --oneline --graph --all --decorate"
# Nyní můžeš použít: git tree
```

---

### Krok 5: Porovnání větví - Statistiky

**Porovnej aktuální větev s main:**
```bash
git diff origin/main HEAD --stat
```

**Příklad výstupu:**
```
 .claude/commands/handover.md          |  75 ---
 HANDOVER.md                           | 239 ------
 README.md                             | 145 ++++++
 REPOSITORY_ANALYSIS.md                | 304 +++++++++
 git-exercises/01-git-diff-tutorial.md | 303 +++++++++
 7 files changed, 814 insertions(+), 318 deletions(-)
```

**Co vidíš:**
- Soubory se změnami
- `+` = přidané řádky (zelené)
- `-` = odebrané řádky (červené)
- Celkový součet na konci

**Alternativní příkazy:**
```bash
git diff main                    # Porovnej s lokální main
git diff origin/main..HEAD       # Explicitní rozsah
git diff --stat HEAD~2 HEAD      # Poslední 2 commity
```

---

### Krok 6: Porovnání větví - Konkrétní soubor

**Zobraz rozdíly v konkrétním souboru:**
```bash
git diff origin/main HEAD -- README.md
```

**Příklad výstupu:**
```diff
+# AI Dev Playground 🚀
+
+Vítej v mém učebním prostoru pro Git, GitHub a spolupráci s AI nástroji!
+
+## 📖 O tomto repozitáři
```

**Vysvětlení:**
- Řádky začínající `+` byly přidány
- Řádky začínající `-` byly odebrány
- Bez znaménka = kontext (nezměněné řádky okolo)

**Užitečné varianty:**
```bash
git diff origin/main HEAD -- README.md --color-words  # Změny po slovech
git diff origin/main HEAD -- README.md --stat         # Jen statistiky
```

---

### Krok 7: Historie commitů mezi větvemi

**Zobraz commity, které jsou na aktuální větvi, ale ne na main:**
```bash
git log origin/main..HEAD --oneline
```

**Příklad výstupu:**
```
d77ceb2 Initial plan
19794ff Přidána kompletní analýza repozitáře a Git tutoriály
```

**Opačný směr - commity na main, které nejsou na aktuální větvi:**
```bash
git log HEAD..origin/main --oneline
```

**Vysvětlení notace:**
- `A..B` - Commity v B, které nejsou v A
- `A...B` - Commity v A nebo B, ale ne v obou (symetrická diference)

---

### Krok 8: Detaily konkrétního commitu

**Zobraz detaily commitu:**
```bash
git show d77ceb2
```

**Nebo použij relativní odkazy:**
```bash
git show HEAD           # Poslední commit
git show HEAD~1         # Předposlední commit
git show HEAD~2         # Dva commity zpět
```

**Zobraz pouze změny v souborech:**
```bash
git show d77ceb2 --stat
git show HEAD --name-only    # Jen jména souborů
git show HEAD --name-status  # Jména + status (A/M/D)
```

**Status kódy:**
- `A` - Added (přidán)
- `M` - Modified (změněn)
- `D` - Deleted (smazán)
- `R` - Renamed (přejmenován)

---

### Krok 9: Informace o remote repozitáři

**Zobraz remote konfiguraci:**
```bash
git remote -v
```

**Příklad výstupu:**
```
origin  https://github.com/miromar2022/ai-dev-playground (fetch)
origin  https://github.com/miromar2022/ai-dev-playground (push)
```

**Detailní informace o remote:**
```bash
git remote show origin
```

**Co se dozvíš:**
- URL repozitáře
- HEAD branch
- Remote větve
- Tracking nastavení
- Push/pull konfigurace

---

### Krok 10: Aktualizace informací o remote větvích

**Stáhni informace bez merge:**
```bash
git fetch origin
```

**Co dělá:**
- Stáhne nové commity z GitHubu
- Aktualizuje `origin/*` větve
- NEZMĚNÍ tvůj pracovní adresář
- NEZMĚRUJE tvou aktuální větev

**Rozdíl oproti `git pull`:**
```bash
git pull origin main  = git fetch origin + git merge origin/main
```

- `fetch` - Pouze stáhne
- `pull` - Stáhne + zmerguje do aktuální větve

---

## 🎯 Praktická cvičení

### Cvičení 1: Základní analýza

Proveď následující příkazy a zamysli se nad výstupem:

```bash
# 1. Na jaké větvi jsi?
git branch

# 2. Kolik lokálních větví máš?
git branch | wc -l

# 3. Kolik remote větví existuje?
git branch -r | wc -l

# 4. Jaký je hash posledního commitu?
git rev-parse HEAD

# 5. Jaká je zpráva posledního commitu?
git log -1 --pretty=%B
```

### Cvičení 2: Porovnání větví

```bash
# 1. Zjisti, kolik commitů je na této větvi před main
git log origin/main..HEAD --oneline | wc -l

# 2. Zjisti celkový počet změněných souborů
git diff origin/main HEAD --stat | tail -1

# 3. Najdi soubory přidané v této větvi
git diff origin/main HEAD --name-status | grep "^A"

# 4. Najdi soubory odebrané v této větvi
git diff origin/main HEAD --name-status | grep "^D"
```

### Cvičení 3: Historie

```bash
# 1. Zobraz posledních 5 commitů s datem
git log -5 --pretty=format:"%h - %an, %ar : %s"

# 2. Zobraz commity za poslední týden
git log --since="1 week ago" --oneline

# 3. Zobraz commity od konkrétního autora
git log --author="copilot" --oneline

# 4. Zobraz commity, které mění konkrétní soubor
git log --oneline -- README.md
```

---

## 🔍 Pokročilé techniky

### Vlastní formát výstupu

```bash
# Vlastní formát logu
git log --pretty=format:"%C(yellow)%h%C(reset) - %C(green)%an%C(reset), %ar : %s"

# S emojis
git log --pretty=format:"📝 %h | 👤 %an | 📅 %ar%n   %s%n"

# Vytvoř si alias pro častý příkaz
git config --global alias.lg "log --graph --pretty=format:'%C(yellow)%h%C(reset) -%C(auto)%d%C(reset) %s %C(green)(%cr) %C(bold blue)<%an>%C(reset)' --abbrev-commit"
```

### Hledání v historii

```bash
# Najdi commity obsahující slovo "tutoriál"
git log --all --grep="tutoriál"

# Najdi commity, které změnily řádky obsahující "README"
git log -S "README" --oneline

# Najdi commity, které přidaly/odebrali funkci
git log -G "function.*analyze" --oneline
```

### Statistiky větve

```bash
# Počet commitů na větvi
git rev-list --count HEAD

# Počet přispěvatelů
git log --format='%an' | sort -u | wc -l

# Top přispěvatelé
git shortlog -sn --all

# Aktivita v čase
git log --pretty=format:"%ad" --date=short | uniq -c
```

---

## 📝 Shrnutí příkazů

| Příkaz | Co dělá |
|--------|---------|
| `git branch` | Seznam lokálních větví |
| `git branch -a` | Všechny větve (lokální + remote) |
| `git branch -vv` | Větve s detaily a tracking info |
| `git log --oneline --graph --all` | Grafická historie |
| `git diff branch1 branch2 --stat` | Statistiky rozdílů |
| `git diff branch1 branch2 -- file` | Rozdíly v souboru |
| `git log branch1..branch2` | Commity v branch2 ne v branch1 |
| `git show commit` | Detail commitu |
| `git remote -v` | Remote konfigurace |
| `git fetch origin` | Aktualizace remote info |

---

## ⚠️ Časté chyby a jak se jim vyhnout

### 1. Zapomenuté `--`
❌ **Špatně:**
```bash
git diff main README.md  # Git si myslí, že README.md je větev
```

✅ **Správně:**
```bash
git diff main -- README.md  # `--` odděluje větve od souborů
```

### 2. Záměna `..` a `...`
```bash
git diff A..B    # Změny mezi koncovými body
git diff A...B   # Změny od společného předka
```

- **Používej `..`** pro klasické porovnání
- **Používej `...`** když chceš vidět jen změny v jedné větvi

### 3. HEAD vs HEAD~1
```bash
HEAD     # Aktuální commit
HEAD~1   # Jeden commit zpět
HEAD~2   # Dva commity zpět
HEAD^    # První rodič (u merge commitů)
```

---

## 🎓 Klíčové poznatky

✅ **Větve jsou levné** - Neváhej vytvářet nové větve  
✅ **Historie je graf** - Ne lineární seznam, ale strom  
✅ **Remote vs Local** - Rozlišuj origin/main od main  
✅ **Fetch ≠ Pull** - Fetch je bezpečnější, pull merguje  
✅ **Aliasy šetří čas** - Vytvoř si zkratky pro časté příkazy  

---

## ➡️ Co dál?

Nyní, když umíš analyzovat větve, můžeš pokračovat na:

1. **[03-merge-tutorial.md](03-merge-tutorial.md)** - Spojování větví
2. **[04-rebase-tutorial.md](04-rebase-tutorial.md)** - Přepisování historie
3. **[05-conflict-resolution.md](05-conflict-resolution.md)** - Řešení konfliktů

Nebo se vrať na:
- **[README.md](README.md)** - Přehled všech tutoriálů
- **[BRANCH_ANALYSIS.md](../BRANCH_ANALYSIS.md)** - Praktická analýza této větve

---

## 📚 Další zdroje

- [Pro Git - Branching](https://git-scm.com/book/cs/v2/V%C4%9Btve-v-syst%C3%A9mu-Git-V%C4%9Btve-v-kostce)
- [Git Branch Documentation](https://git-scm.com/docs/git-branch)
- [Git Log Documentation](https://git-scm.com/docs/git-log)
- [Git Diff Documentation](https://git-scm.com/docs/git-diff)

---

**Vytvořeno:** 2026-02-17  
**Autor:** GitHub Copilot (Claude)  
**Úroveň:** ⭐⭐ Mírně pokročilé
