# 🔄 Git Tutoriál 04: Rebase – Přepisování historie

## 🎯 Co se naučíš

V tomto tutoriálu se naučíš:
- Co je rebase a jak se liší od merge
- Prakticky přesouvat větev na nový základ (rebase)
- Používat interaktivní rebase (squash, reword, edit, reorder)
- Porovnat výsledek merge vs. rebase na stejném příkladu
- Kdy použít rebase a kdy merge (zlaté pravidlo)
- Bezpečně pracovat s přepisováním historie

**Předpoklady:** Znalost merge (`git merge`, `--no-ff`) – viz [03-merge-tutorial.md](03-merge-tutorial.md)  
**Časová náročnost:** 30-45 minut  
**Obtížnost:** ⭐⭐⭐ Pokročilé

---

## 📚 Teoretický úvod

### Co je rebase?

Rebase (přesunutí základu) je operace, která **přesune celou větev na nový výchozí bod**. Místo vytvoření merge commitu vezme tvoje commity, „odlepí" je a znovu je „nalepí" na konec jiné větve.

### Merge vs. Rebase – vizuální srovnání

#### Výchozí stav (stejný pro oba případy):

```
          C---D  ← feature
         /
  A---B---E---F  ← main
```

#### Po merge:

```
          C---D
         /     \
  A---B---E---F---G  ← main (merge commit)
```

- ✅ Zachovává kompletní historii včetně větvení
- ✅ Nevytváří nové commity (kromě merge commitu)
- ❌ Historie může být nepřehledná u mnoha větví

#### Po rebase:

```
                  C'---D'  ← feature
                 /
  A---B---E---F  ← main
```

- ✅ Čistá, lineární historie
- ✅ Žádný merge commit
- ❌ Přepisuje historii – commity C a D se změní na C' a D' (nové hashe!)

### Jak rebase funguje krok za krokem?

```
1. Git najde společného předka (B)
2. Uloží si commity z feature větve (C, D)
3. Přesune ukazatel feature na konec main (F)
4. Znovu aplikuje uložené commity jeden po druhém → C', D'
```

⚠️ **Klíčový rozdíl:** Commity C' a D' mají **jiný hash** než C a D, protože mají jiného rodiče. Jsou to technicky **nové commity** se stejným obsahem.

### Kdy použít rebase?

✅ **Aktualizace feature větve** novými změnami z main  
✅ **Čištění historie** před merge do main  
✅ **Squashování commitů** – sloučení více commitů do jednoho  
✅ **Přepisování commit zpráv** – oprava překlepů a vylepšení popisů  

### ⛔ Kdy NEPOUŽÍVAT rebase? (Zlaté pravidlo)

> **Nikdy neprovádej rebase na větvi, kterou sdílíš s ostatními!**

Pokud někdo jiný pracuje na stejné větvi a ty provedeš rebase, přepíšeš historii a vytvoříš chaos. Rebase měň **pouze své lokální, nepublikované commity**.

```
❌ git checkout main && git rebase feature    # NIKDY na sdílené větvi!
✅ git checkout feature && git rebase main    # OK – tvoje lokální feature větev
```

---

## 💻 Praktická část

### Příprava: Vytvoř si cvičný prostor

```bash
# 1. Vytvoř novou větev pro cvičení
git checkout -b rebase-cviceni

# 2. Zkontroluj, že jsi na správné větvi
git branch  # * rebase-cviceni
```

---

### Cvičení 1: Základní rebase (přesunutí větve na nový základ)

```bash
# Krok 1: Vytvoř výchozí soubor a commitni ho
echo "Hlavní aplikace v1" > app.txt
git add app.txt
git commit -m "Počáteční verze aplikace"

# Krok 2: Vytvoř feature větev
git checkout -b feature/login

# Krok 3: Přidej commity na feature větvi
echo "Přihlašovací formulář" > login.txt
git add login.txt
git commit -m "Přidán přihlašovací formulář"

echo "Validace hesla" >> login.txt
git add login.txt
git commit -m "Přidána validace hesla"

# Krok 4: Vrať se na rebase-cviceni a přidej nový commit
git checkout rebase-cviceni
echo "Hlavní aplikace v2 - aktualizace" > app.txt
git add app.txt
git commit -m "Aktualizována hlavní aplikace na v2"

# Krok 5: Podívej se na historii – dvě divergentní větve
git log --oneline --graph --all
# * aaa1111 (HEAD -> rebase-cviceni) Aktualizována hlavní aplikace na v2
# | * bbb2222 (feature/login) Přidána validace hesla
# | * ccc3333 Přidán přihlašovací formulář
# |/
# * ddd4444 Počáteční verze aplikace

# Krok 6: Přepni se na feature větev a proveď rebase
git checkout feature/login
git rebase rebase-cviceni

# Git přesune commity z feature/login na konec rebase-cviceni
# Výstup:
# Successfully rebased and updated refs/heads/feature/login.

# Krok 7: Zkontroluj výsledek – lineární historie!
git log --oneline --graph --all
# * eee5555 (HEAD -> feature/login) Přidána validace hesla
# * fff6666 Přidán přihlašovací formulář
# * aaa1111 (rebase-cviceni) Aktualizována hlavní aplikace na v2
# * ddd4444 Počáteční verze aplikace

# Krok 8: Nyní můžeš provést fast-forward merge
git checkout rebase-cviceni
git merge feature/login
# Fast-forward – čistá lineární historie!
```

**🧠 Co ses naučil:**
- `git rebase <cílová-větev>` přesune aktuální větev na konec cílové větve
- Po rebase jsou commity přepsané (nové hashe)
- Výsledek je čistá lineární historie bez merge commitů
- Po rebase lze provést jednoduchý fast-forward merge

---

### Cvičení 2: Interaktivní rebase (squash, reword, edit, reorder)

```bash
# Krok 1: Vytvoř sérii commitů, které budeme upravovat
git checkout -b feature/dashboard

echo "Dashboard - záhlaví" > dashboard.txt
git add dashboard.txt
git commit -m "wip: začátek dashboardu"

echo "Dashboard - grafy" >> dashboard.txt
git add dashboard.txt
git commit -m "Přidány grafy"

echo "Dashboard - tabulky" >> dashboard.txt
git add dashboard.txt
git commit -m "pridal jsem tabulky (preklep v zprave)"

echo "Dashboard - export do PDF" >> dashboard.txt
git add dashboard.txt
git commit -m "Přidán export do PDF"

echo "Dashboard - oprava chyby v grafech" >> dashboard.txt
git add dashboard.txt
git commit -m "fix: oprava chyby v grafech"

# Krok 2: Podívej se na historii – 5 commitů
git log --oneline -5
# 111aaaa fix: oprava chyby v grafech
# 222bbbb Přidán export do PDF
# 333cccc pridal jsem tabulky (preklep v zprave)
# 444dddd Přidány grafy
# 555eeee wip: začátek dashboardu

# Krok 3: Spusť interaktivní rebase pro posledních 5 commitů
git rebase -i HEAD~5

# Otevře se editor s tímto obsahem:
# pick 555eeee wip: začátek dashboardu
# pick 444dddd Přidány grafy
# pick 333cccc pridal jsem tabulky (preklep v zprave)
# pick 222bbbb Přidán export do PDF
# pick 111aaaa fix: oprava chyby v grafech
```

**Dostupné příkazy v interaktivním rebase:**

| Příkaz | Zkratka | Co dělá |
|--------|---------|---------|
| `pick` | `p` | Ponechá commit beze změny |
| `reword` | `r` | Změní commit zprávu |
| `edit` | `e` | Zastaví se pro úpravy commitu |
| `squash` | `s` | Sloučí commit s předchozím (zachová obě zprávy) |
| `fixup` | `f` | Sloučí s předchozím (zahodí zprávu tohoto commitu) |
| `drop` | `d` | Smaže commit úplně |

```bash
# Krok 4: Uprav příkazy v editoru takto:
# reword 555eeee wip: začátek dashboardu     ← přepíšeme zprávu
# pick   444dddd Přidány grafy
# reword 333cccc pridal jsem tabulky          ← opravíme překlep
# pick   222bbbb Přidán export do PDF
# fixup  111aaaa fix: oprava chyby v grafech  ← sloučíme s předchozím

# Krok 5: Po uložení se otevře editor pro každý "reword" commit
# Pro první commit změň zprávu na:
#   "Vytvořena základní struktura dashboardu"
# Pro třetí commit změň zprávu na:
#   "Přidány datové tabulky"

# Krok 6: Zkontroluj výsledek
git log --oneline -4
# aaa0001 Přidán export do PDF
# bbb0002 Přidány datové tabulky
# ccc0003 Přidány grafy
# ddd0004 Vytvořena základní struktura dashboardu
# Všimni si:
# - "wip" commit má lepší zprávu
# - Překlep je opraven
# - fix commit je sloučen s "export do PDF" (4 commity místo 5)
```

**🧠 Co ses naučil:**
- `git rebase -i HEAD~N` spustí interaktivní rebase pro posledních N commitů
- `reword` změní commit zprávu bez změny obsahu
- `squash`/`fixup` sloučí commit s předchozím
- `fixup` zahodí zprávu sloučeného commitu (čistší výsledek)
- Commity můžeš přeřazovat změnou pořadí řádků v editoru

**💡 Tip – nastavení editoru:**
```bash
# Pokud chceš používat VS Code jako editor pro rebase:
git config --global core.editor "code --wait"

# Pro nano (jednodušší):
git config --global core.editor "nano"

# Pro vim (výchozí na většině systémů):
git config --global core.editor "vim"
```

---

### Cvičení 3: Rebase vs. Merge – přímé srovnání

```bash
# === PŘÍPRAVA: Vytvoř společný výchozí bod ===
git checkout rebase-cviceni

echo "Sdílený soubor" > shared.txt
git add shared.txt
git commit -m "Přidán sdílený soubor"

# Zapamatuj si tento commit jako výchozí bod
ZAKLAD=$(git rev-parse HEAD)

# === VARIANTA A: MERGE ===

# Vytvoř větev pro merge experiment
git checkout -b experiment/merge

# Přidej commit na experiment/merge
echo "Feature A" > feature-a.txt
git add feature-a.txt
git commit -m "Feature A: nová funkce"

# Vrať se a přidej commit na rebase-cviceni
git checkout rebase-cviceni
echo "Aktualizace sdíleného souboru" >> shared.txt
git add shared.txt
git commit -m "Aktualizace sdíleného souboru"

# Proveď merge
git merge experiment/merge -m "Merge: Feature A"

# Podívej se na výsledek
echo "=== VÝSLEDEK MERGE ==="
git log --oneline --graph -6

# === VARIANTA B: REBASE ===

# Vrať se na výchozí bod
git checkout $ZAKLAD -b experiment/rebase-base

# Vytvoř stejnou situaci
echo "Feature B" > feature-b.txt
git add feature-b.txt
git commit -m "Feature B: nová funkce"

# Vytvoř divergentní commit na base větvi
git checkout experiment/rebase-base~1 -b experiment/rebase-main
echo "Aktualizace sdíleného souboru (rebase)" >> shared.txt
git add shared.txt
git commit -m "Aktualizace sdíleného souboru (rebase)"

# Přepni na feature a proveď rebase
git checkout experiment/rebase-base
git rebase experiment/rebase-main

# Proveď fast-forward merge
git checkout experiment/rebase-main
git merge experiment/rebase-base

# Podívej se na výsledek
echo "=== VÝSLEDEK REBASE ==="
git log --oneline --graph -6

# === SROVNÁNÍ ===
echo ""
echo "MERGE: Vidíš větvení a merge commit (diamantový tvar)"
echo "REBASE: Vidíš čistou lineární historii (rovná čára)"
```

**🧠 Co ses naučil:**
- Merge zachovává historii větvení – vidíš, kdy se větev oddělila a kdy se sloučila
- Rebase vytvoří lineární historii – vypadá, jako by se vše dělo na jedné větvi
- Obě metody dostanou stejný kód do stejného stavu
- Rozdíl je pouze v tom, jak vypadá historie

**Vizuální srovnání výsledků:**

```
MERGE výsledek:                    REBASE výsledek:
                                   
  * G  Merge: Feature A            * D' Feature A: nová funkce
  |\                                * C  Aktualizace sdíleného souboru
  | * D Feature A: nová funkce     * B  Přidán sdílený soubor
  * | C Aktualizace sdíleného      * A  ...
  |/                               
  * B  Přidán sdílený soubor       
  * A  ...                         
```

---

### Cvičení 4: Kdy použít rebase vs. merge (zlaté pravidlo)

```bash
# === SCÉNÁŘ 1: Aktualizace feature větve (✅ REBASE) ===
# Jsi na feature větvi a main se posunul dopředu.
# Chceš dostat nové změny z main do své feature větve.

git checkout rebase-cviceni
echo "Nový konfigurační soubor" > config.txt
git add config.txt
git commit -m "Přidána konfigurace"

git checkout -b feature/settings
echo "Nastavení uživatele" > settings.txt
git add settings.txt
git commit -m "Přidána nastavení"

# Main se mezitím posunul (simulace)
git checkout rebase-cviceni
echo "Aktualizace konfigurace" >> config.txt
git add config.txt
git commit -m "Aktualizace konfigurace"

# ✅ SPRÁVNĚ: Rebase tvé feature větve na aktuální main
git checkout feature/settings
git rebase rebase-cviceni
# Tvoje feature větev je teď aktuální a historie je čistá

echo "✅ Scénář 1: Rebase feature větve na main – SPRÁVNÉ použití"

# === SCÉNÁŘ 2: Integrace feature do main (✅ MERGE) ===
# Feature je hotová a chceš ji dostat do main.

git checkout rebase-cviceni
git merge --no-ff feature/settings -m "Merge: přidána nastavení uživatele"

echo "✅ Scénář 2: Merge feature do main – SPRÁVNÉ použití"

# === SCÉNÁŘ 3: Rebase veřejné větve (❌ NIKDY!) ===
# TOTO NESPOUŠTĚJ – jen pro ilustraci!
# git checkout main
# git rebase feature/neco
# ❌ Přepsal bys historii sdílenou s ostatními!
# ❌ Ostatní by nemohli pullnout bez konfliktů!

echo "❌ Scénář 3: Rebase veřejné větve – NIKDY to nedělej!"
```

**🧠 Co ses naučil:**
- **Rebase** používej pro aktualizaci **své lokální** feature větve
- **Merge** používej pro integraci feature větve **do main/sdílené** větve
- **Nikdy** neprováděj rebase na větvi, kterou sdílíš s ostatními
- Typický workflow: rebase lokálně → push → merge přes Pull Request

**📋 Rozhodovací tabulka:**

| Situace | Použij | Důvod |
|---------|--------|-------|
| Aktualizace feature větve z main | `rebase` | Čistá historie, lokální větev |
| Integrace feature do main | `merge --no-ff` | Zachování kontextu, sdílená větev |
| Čištění commitů před PR | `rebase -i` | Přehledná historie pro review |
| Spojení práce více lidí | `merge` | Bezpečné, neměnní historii |
| Oprava commit zprávy | `rebase -i` + `reword` | Lokální úprava |
| Větev už je na remote | `merge` | Nesmíš přepisovat sdílenou historii |

---

## 🧹 Ukliď po sobě

```bash
# Krok 1: Vrať se na původní větev
git checkout main

# Krok 2: Smaž všechny cvičné větve
git branch -D rebase-cviceni
git branch -D feature/login
git branch -D feature/dashboard
git branch -D feature/settings
git branch -D experiment/merge
git branch -D experiment/rebase-base
git branch -D experiment/rebase-main
# Poznámka: -D (velké D) smaže větev i pokud nebyla mergnutá do main
# Některé větve nemusí existovat – to je v pořádku, Git jen vypíše chybu
```

---

## 🛡️ Bezpečnostní sekce: Když se něco pokazí

### Záchrana pomocí `git reflog`

```bash
# Pokud rebase dopadne špatně, reflog je tvůj záchranný kruh!
git reflog
# Výstup:
# eee5555 HEAD@{0}: rebase (finish): ...
# ddd4444 HEAD@{1}: rebase (start): ...
# bbb2222 HEAD@{2}: commit: Přidána validace hesla
# ...

# Vrať se do stavu PŘED rebase
git reset --hard HEAD@{2}
# Vše je zpět jako před rebase!
```

### Záchrana pomocí `git rebase --abort`

```bash
# Pokud jsi uprostřed rebase a chceš ho zrušit
git rebase --abort
# Vrátí vše do stavu před zahájením rebase
```

### ORIG_HEAD – automatická záloha

```bash
# Git si před rebase automaticky uloží pozici HEAD
# Po rebase se můžeš vrátit zpět:
git reset --hard ORIG_HEAD
```

---

## 📊 Shrnutí – Quick Reference

| Příkaz | Co dělá | Kdy použít |
|--------|---------|------------|
| `git rebase <větev>` | Přesune aktuální větev na konec cílové | Aktualizace feature větve |
| `git rebase -i HEAD~N` | Interaktivní rebase posledních N commitů | Čištění historie |
| `git rebase --abort` | Přeruší probíhající rebase | Něco se pokazilo |
| `git rebase --continue` | Pokračuje po vyřešení konfliktu | Konflikt během rebase |
| `git rebase --skip` | Přeskočí aktuální commit | Commit už není potřeba |
| `git reflog` | Zobrazí historii všech operací | Záchrana po nechtěném rebase |
| `git reset --hard ORIG_HEAD` | Vrátí stav před posledním rebase | Rychlá záchrana |
| `git rebase -i` + `squash` | Sloučí commity do jednoho | Čistší historie před PR |
| `git rebase -i` + `reword` | Přepíše commit zprávu | Oprava překlepů |
| `git rebase -i` + `fixup` | Sloučí commit, zahodí zprávu | Začlenění oprav |

---

## 💡 Tipy a best practices

1. **Vždy si ověř, na které větvi jsi:**
   ```bash
   git branch
   # Rebase přepisuje AKTUÁLNÍ větev
   ```

2. **Před rebase commitni nebo stashni změny:**
   ```bash
   git stash
   git rebase main
   git stash pop
   ```

3. **Typický workflow s rebase:**
   ```bash
   # 1. Pracuješ na feature větvi
   git checkout feature/moje-funkce

   # 2. Aktualizuješ si main
   git fetch origin

   # 3. Rebase tvé feature větve na aktuální main
   git rebase origin/main

   # 4. Vyřeš případné konflikty, pak pokračuj
   git add .
   git rebase --continue

   # 5. Push (force push, protože historie se změnila)
   git push --force-with-lease
   ```

4. **Používej `--force-with-lease` místo `--force`:**
   ```bash
   # ❌ Nebezpečné – přepíše vše bez kontroly
   git push --force

   # ✅ Bezpečnější – selže, pokud někdo pushoval nové commity
   git push --force-with-lease
   ```

5. **Alias pro interaktivní rebase:**
   ```bash
   git config --global alias.ri "rebase -i"
   # Nyní můžeš použít: git ri HEAD~3
   ```

---

## ⚠️ Časté chyby a jak se jim vyhnout

### 1. Rebase veřejné/sdílené větve
❌ **Špatně:**
```bash
git checkout main
git rebase feature/moje-funkce
# Přepisuješ historii sdílenou s celým týmem!
```

✅ **Správně:**
```bash
git checkout feature/moje-funkce
git rebase main
# Přepisuješ pouze svou lokální feature větev
```

### 2. Zapomenutý `--force-with-lease` po rebase
❌ **Špatně:**
```bash
git rebase main
git push  # Selže! Remote má starou historii
```

✅ **Správně:**
```bash
git rebase main
git push --force-with-lease  # Přepíše remote bezpečně
```

### 3. Panika při konfliktu během rebase
❌ **Špatně:**
```bash
# Vznikne konflikt a nevíš, co dělat
# NIKDY nepoužívej: rm -rf .git  😱
```

✅ **Správně:**
```bash
# Máš tři bezpečné možnosti:
git rebase --abort              # 1. Zruš rebase úplně
# NEBO
# Vyřeš konflikt v souboru, pak:
git add <soubor>
git rebase --continue           # 2. Pokračuj po vyřešení
# NEBO
git rebase --skip               # 3. Přeskoč problematický commit
```

### 4. Záměna pořadí u `git rebase`
```bash
# Syntaxe: git rebase <KAM> (přesuň aktuální větev na konec <KAM>)
git checkout feature
git rebase main     # Přesune feature na konec main ✅

# POZOR: Nejsi-li na správné větvi, použij:
git rebase main feature  # Přesune feature na konec main (explicitní)
```

---

## ✅ Checklist – Zvládl jsi?

- [ ] Rozumím rozdílu mezi rebase a merge
- [ ] Umím provést základní rebase (`git rebase <větev>`)
- [ ] Umím spustit interaktivní rebase (`git rebase -i HEAD~N`)
- [ ] Znám příkazy: pick, reword, squash, fixup, drop
- [ ] Vím, kdy použít rebase a kdy merge
- [ ] Znám zlaté pravidlo: nikdy rebase na veřejné větvi
- [ ] Umím se zachránit pomocí `git rebase --abort` a `git reflog`
- [ ] Vím, že po rebase je potřeba `git push --force-with-lease`

---

## ➡️ Co dál?

Nyní, když umíš rebase i merge, můžeš pokračovat na:

1. **[05-conflict-resolution.md](05-conflict-resolution.md)** – Řešení konfliktů podrobně

Nebo se vrať na:
- **[03-merge-tutorial.md](03-merge-tutorial.md)** – Spojování větví (merge)
- **[README.md](README.md)** – Přehled všech tutoriálů

---

## 📚 Další zdroje

- [Pro Git – Rebasing](https://git-scm.com/book/cs/v2/V%C4%9Btve-v-syst%C3%A9mu-Git-P%C5%99eskl%C3%A1d%C3%A1n%C3%AD)
- [Git Rebase Documentation](https://git-scm.com/docs/git-rebase)
- [Atlassian – Git Rebase](https://www.atlassian.com/git/tutorials/rewriting-history/git-rebase)
- [Atlassian – Merge vs. Rebase](https://www.atlassian.com/git/tutorials/merging-vs-rebasing)

---

**Vytvořeno:** 2026-02-17  
**Autor:** GitHub Copilot (Claude)  
**Úroveň:** ⭐⭐⭐ Pokročilé
