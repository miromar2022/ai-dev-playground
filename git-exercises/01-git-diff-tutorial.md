# Git Diff - Praktický tutoriál

## 🎯 Cíl cvičení
Naučit se prakticky používat různé varianty `git diff` a pochopit rozdíly mezi **Working Directory**, **Staging Area** a **Repository**.

## 📋 Předpoklady
- Základní znalost `git add` a `git commit`
- Terminál s přístupem k Git

## 🚀 Krok za krokem

### Příprava: Vytvoř si cvičný prostor

```bash
# 1. Vytvoř novou větev pro cvičení
git checkout -b git-diff-cviceni

# 2. Zkontroluj, že jsi na správné větvi
git branch  # * git-diff-cviceni
```

---

### Cvičení 1: Porozumění `git diff` (Working Directory vs Staging)

```bash
# Krok 1: Vytvoř nový soubor
echo "Řádek 1: Původní text" > cviceni.txt

# Krok 2: Zkontroluj stav
git status
# Výsledek: Uvidíš "Untracked files" - Git soubor ještě nesleduje

# Krok 3: Zkus git diff
git diff
# Výsledek: Prázdný! Nové soubory se neukazují v diff

# Krok 4: Přidej soubor do staging area
git add cviceni.txt

# Krok 5: Zkontroluj stav znovu
git status
# Výsledek: "Changes to be committed" - soubor je staged

# Krok 6: Zkus git diff znovu
git diff
# Výsledek: Stále prázdný! Proč? Protože diff porovnává working dir vs staging,
# a obě místa mají teď stejný obsah

# Krok 7: Commitni soubor
git commit -m "Přidán cviceni.txt s řádkem 1"

# Krok 8: Teď uprav soubor (NECOMMITUJ!)
echo "Řádek 2: Nový text" >> cviceni.txt

# Krok 9: Podívej se na rozdíl
git diff
# Výsledek: Uvidíš + Řádek 2: Nový text
# Toto je změna v working directory, která ještě není staged
```

**🧠 Co ses naučil:**
- `git diff` (bez parametrů) ukazuje změny, které NEJSOU staged
- Nové netrackované soubory se v `git diff` neobjeví
- Po `git add` zmizí změny z `git diff` (přesunuly se do staging)

---

### Cvičení 2: Použití `git diff --cached` (Staging vs Repository)

```bash
# Návaznost na předchozí stav: máš necommitnutou změnu v cviceni.txt

# Krok 1: Přidej změnu do staging
git add cviceni.txt

# Krok 2: Zkus normální diff
git diff
# Výsledek: Prázdný! Změna už je staged

# Krok 3: Použij --cached (nebo --staged)
git diff --cached
# Výsledek: Uvidíš + Řádek 2: Nový text
# Toto je změna ve staging area, která bude v příštím commitu

# Krok 4: Commitni změnu
git commit -m "Přidán řádek 2"

# Krok 5: Zkontroluj oba diff
git diff           # Prázdný
git diff --cached  # Prázdný
# Vše je commitnuté!
```

**🧠 Co ses naučil:**
- `git diff --cached` ukazuje, co BUDE v příštím commitu
- Po commitu jsou oba diff prázdné
- `--cached` a `--staged` jsou synonyma (dělají totéž)

---

### Cvičení 3: Kombinace změn (Staged + Unstaged současně)

```bash
# Krok 1: Uprav soubor a přidej ho do staging
echo "Řádek 3: Staged změna" >> cviceni.txt
git add cviceni.txt

# Krok 2: Hned potom přidej další řádek (NEPŘIDÁVEJ do staging!)
echo "Řádek 4: Unstaged změna" >> cviceni.txt

# Krok 3: Teď máš DVOJE změny najednou!
git status
# Výsledek: Uvidíš soubor v "Changes to be committed" I v "Changes not staged"

# Krok 4: Porovnej různé diff
git diff
# Výsledek: Uvidíš JEN řádek 4 (unstaged změna)

git diff --cached
# Výsledek: Uvidíš JEN řádek 3 (staged změna)

git diff HEAD
# Výsledek: Uvidíš OBA řádky (3 i 4) - vše oproti poslednímu commitu
```

**🧠 Co ses naučil:**
- Můžeš mít STAGED i UNSTAGED změny současně ve stejném souboru
- `git diff` = unstaged pouze
- `git diff --cached` = staged pouze
- `git diff HEAD` = VŠECHNY změny oproti poslednímu commitu

---

### Cvičení 4: Vizualizace se symboly +/-

```bash
# Krok 1: Commitni všechny změny
git add cviceni.txt
git commit -m "Přidány řádky 3 a 4"

# Krok 2: Uprav existující řádek
# Původně: "Řádek 1: Původní text"
# Nově: "Řádek 1: Upravený text"

# Použij editor nebo sed:
sed -i 's/Původní text/Upravený text/' cviceni.txt

# Krok 3: Podívej se na diff
git diff

# Výsledek bude vypadat nějak takto:
# -Řádek 1: Původní text
# +Řádek 1: Upravený text
```

**🧠 Jak číst diff výstup:**
```
diff --git a/cviceni.txt b/cviceni.txt
index abc123..def456 100644
--- a/cviceni.txt          # Stará verze
+++ b/cviceni.txt          # Nová verze
@@ -1,4 +1,4 @@           # @ @ = rozsah změn
-Řádek 1: Původní text    # - = řádek byl odstraněn
+Řádek 1: Upravený text   # + = řádek byl přidán
 Řádek 2: Nový text       # (beze změny)
 Řádek 3: Staged změna    # (beze změny)
 Řádek 4: Unstaged změna  # (beze změny)
```

---

### Cvičení 5: Porovnání specifických commitů a větví

```bash
# Krok 1: Commitni aktuální stav
git add cviceni.txt
git commit -m "Upraven řádek 1"

# Krok 2: Zobraz historii
git log --oneline
# Uvidíš něco jako:
# abc123 Upraven řádek 1
# def456 Přidány řádky 3 a 4
# ghi789 Přidán řádek 2
# jkl012 Přidán cviceni.txt s řádkem 1

# Krok 3: Porovnej dva konkrétní commity
git diff jkl012 abc123
# Ukáže všechny změny mezi prvním a posledním commitem

# Krok 4: Porovnej s původní větví
git diff copilot/analyze-repository-state
# Ukáže všechny změny, které jsi udělal v této cvičné větvi
```

**🧠 Co ses naučil:**
- `git diff <commit1> <commit2>` porovná dva konkrétní body v historii
- `git diff <branch>` porovná aktuální větev s jinou větví
- Můžeš použít commit hashe, větve, nebo tagy

---

### Cvičení 6: Užitečné parametry git diff

```bash
# Zobraz statistiky změn
git diff --stat

# Barevný výstup (obvykle výchozí)
git diff --color

# Zobraz změny ve slovech, ne řádcích (lepší pro text)
git diff --word-diff

# Ignoruj změny v mezerách
git diff -w

# Zobraz změny v konkrétním souboru
git diff cviceni.txt

# Zobraz kontext (více řádků kolem změny)
git diff -U5  # 5 řádků kontextu místo standardních 3
```

---

## 🧹 Ukliď po sobě

```bash
# Krok 1: Vrať se na původní větev
git checkout copilot/analyze-repository-state

# Krok 2: Smaž cvičnou větev (pokud chceš)
git branch -d git-diff-cviceni
# Poznámka: použij -D místo -d, pokud větev nebyla mergnutá
```

---

## 📊 Shrnutí - Quick Reference

| Příkaz | Co porovnává | Kdy použít |
|--------|--------------|------------|
| `git diff` | Working Dir ↔️ Staging | Chci vidět, co jsem změnil, ale ještě nepřidal |
| `git diff --cached` | Staging ↔️ Last Commit | Chci vidět, co bude v příštím commitu |
| `git diff HEAD` | Working Dir ↔️ Last Commit | Chci vidět VŠECHNY změny od posledního commitu |
| `git diff <branch>` | Current ↔️ Another Branch | Chci vidět rozdíly mezi větvemi |
| `git diff <commit1> <commit2>` | Dva konkrétní commity | Chci vidět, co se změnilo mezi dvěma body |

---

## 💡 Pro tips

1. **Alias pro rychlejší práci:**
   ```bash
   git config --global alias.dc 'diff --cached'
   # Teď můžeš psát: git dc
   ```

2. **Diff před commitováním:**
   ```bash
   # Dobrý zvyk: vždy zkontroluj, co comituješ
   git diff --cached
   git commit -m "zpráva"
   ```

3. **Vizuální diff nástroje:**
   ```bash
   # Otevře grafický diff tool (pokud je nakonfigurován)
   git difftool
   ```

4. **Diff v Git logu:**
   ```bash
   # Zobraz commity i s jejich změnami
   git log -p
   
   # Pouze pro konkrétní soubor
   git log -p cviceni.txt
   ```

---

## ✅ Checklist - Zvládl jsi?

- [ ] Vytvořil jsem soubor a pochopil, proč se nezobrazuje v `git diff`
- [ ] Rozumím rozdílu mezi `git diff` a `git diff --cached`
- [ ] Dokážu mít staged i unstaged změny současně
- [ ] Umím číst diff výstup se symboly + a -
- [ ] Dokážu porovnat dva konkrétní commity
- [ ] Znám užitečné parametry jako --stat, --word-diff, -w

---

## 🎓 Další krok

Až tohle zvládneš, zkus:
- **Merge conflicts** - Co když se stejný soubor mění na více místech?
- **Git blame** - Kdo změnil konkrétní řádek a kdy?
- **Git show** - Zobrazení konkrétního commitu

**Zeptej se, pokud něco není jasné!** 🚀
