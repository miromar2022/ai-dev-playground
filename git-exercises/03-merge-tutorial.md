# 🔀 Git Tutoriál 03: Merge – Spojování větví

## 🎯 Co se naučíš

V tomto tutoriálu se naučíš:
- Co je merge a kdy ho používat
- Rozdíl mezi fast-forward a 3-way merge
- Prakticky spojovat větve
- Používat přepínač `--no-ff`
- Zobrazovat historii merge commitů
- Přerušit merge, který nechceš dokončit

**Předpoklady:** Znalost větví (`git branch`, `git checkout`) – viz [02-branch-analysis-tutorial.md](02-branch-analysis-tutorial.md)  
**Časová náročnost:** 25-35 minut  
**Obtížnost:** ⭐⭐ Mírně pokročilé

---

## 📚 Teoretický úvod

### Co je merge?

Merge (spojení) je operace, která **sloučí změny z jedné větve do druhé**. Je to základní způsob, jak integrovat práci z feature větví zpět do hlavní větve.

### Typy merge

V Gitu existují dva hlavní typy merge:

#### 1. Fast-forward merge

Nastane, když cílová větev **nemá žádné nové commity** od vytvoření zdrojové větve. Git jednoduše posune ukazatel dopředu.

```
Před merge:
          main
           ↓
  A---B---C
           \
            D---E  ← feature

Po merge (fast-forward):
                    main
                     ↓
  A---B---C---D---E
              ↑
           (feature)
```

- ✅ Čistá, lineární historie
- ❌ Nevidíš, že změny přišly z jiné větve

#### 2. 3-way merge (true merge)

Nastane, když **obě větve mají nové commity**. Git vytvoří speciální „merge commit", který má dva rodiče.

```
Před merge:
          C---D  ← feature
         /
  A---B---E---F  ← main

Po merge (3-way):
          C---D
         /     \
  A---B---E---F---G  ← main (merge commit)
```

- ✅ Zachovává kompletní historii větvení
- ✅ Jasně vidíš, odkud změny přišly
- ❌ Historie může být složitější na čtení

### Kdy použít merge?

✅ **Integrace feature větve** do main  
✅ **Aktualizace feature větve** změnami z main  
✅ **Spolupráce v týmu** – spojování práce více lidí  
✅ **Pull requesty** na GitHubu interně používají merge

---

## 💻 Praktická část

### Příprava: Vytvoř si cvičný prostor

```bash
# 1. Vytvoř novou větev pro cvičení
git checkout -b merge-cviceni

# 2. Zkontroluj, že jsi na správné větvi
git branch  # * merge-cviceni
```

---

### Cvičení 1: Fast-forward merge (jednoduchý případ)

```bash
# Krok 1: Vytvoř výchozí soubor a commitni ho
echo "Hlavní stránka webu" > index.txt
git add index.txt
git commit -m "Přidána hlavní stránka"

# Krok 2: Vytvoř feature větev
git checkout -b feature/navbar

# Krok 3: Přidej změny na feature větvi
echo "Navigační menu: Home | About | Contact" > navbar.txt
git add navbar.txt
git commit -m "Přidána navigace"

echo "Logo webu" >> navbar.txt
git add navbar.txt
git commit -m "Přidáno logo do navigace"

# Krok 4: Zkontroluj historii – feature je PŘED merge-cviceni
git log --oneline --graph --all
# * abc1234 (HEAD -> feature/navbar) Přidáno logo do navigace
# * def5678 Přidána navigace
# * ghi9012 (merge-cviceni) Přidána hlavní stránka

# Krok 5: Vrať se na hlavní větev a mergni
git checkout merge-cviceni
git merge feature/navbar
# Výsledek: Fast-forward
# Git jen posunul ukazatel merge-cviceni dopředu

# Krok 6: Zkontroluj výsledek
git log --oneline --graph
# * abc1234 (HEAD -> merge-cviceni, feature/navbar) Přidáno logo do navigace
# * def5678 Přidána navigace
# * ghi9012 Přidána hlavní stránka
```

**🧠 Co ses naučil:**
- Fast-forward merge nastane, když hlavní větev nemá nové commity
- Git pouze posune ukazatel – nevytváří merge commit
- Po merge oba ukazatele (merge-cviceni i feature/navbar) ukazují na stejný commit
- V historii **nevidíš**, že změny vznikly na jiné větvi

---

### Cvičení 2: 3-way merge (vytvoření merge commitu)

```bash
# Krok 1: Vytvoř novou feature větev
git checkout -b feature/footer

# Krok 2: Přidej změny na feature větvi
echo "Patička: © 2025 Můj web" > footer.txt
git add footer.txt
git commit -m "Přidána patička"

# Krok 3: Vrať se na merge-cviceni a přidej JINÝ commit
git checkout merge-cviceni
echo "Obsah hlavní stránky - aktualizace" >> index.txt
git add index.txt
git commit -m "Aktualizován obsah hlavní stránky"

# Krok 4: Podívej se na historii – OBĚ větve mají nové commity
git log --oneline --graph --all
# * aaa1111 (HEAD -> merge-cviceni) Aktualizován obsah hlavní stránky
# | * bbb2222 (feature/footer) Přidána patička
# |/
# * abc1234 (feature/navbar) Přidáno logo do navigace
# ...

# Krok 5: Mergni feature/footer do merge-cviceni
git merge feature/footer -m "Merge: přidána patička z feature/footer"
# Git vytvoří merge commit, protože obě větve mají unikátní commity

# Krok 6: Zkontroluj výsledek
git log --oneline --graph
# *   ccc3333 (HEAD -> merge-cviceni) Merge: přidána patička z feature/footer
# |\
# | * bbb2222 (feature/footer) Přidána patička
# * | aaa1111 Aktualizován obsah hlavní stránky
# |/
# * abc1234 (feature/navbar) Přidáno logo do navigace
# ...

# Krok 7: Ověř, že merge commit má DVA rodiče
git cat-file -p HEAD
# tree ...
# parent aaa1111...  ← první rodič (merge-cviceni)
# parent bbb2222...  ← druhý rodič (feature/footer)
```

**🧠 Co ses naučil:**
- 3-way merge nastane, když obě větve mají nové commity
- Git vytvoří speciální merge commit se dvěma rodiči
- V historii jasně vidíš, odkud změny přišly (vidíš větvení)
- Parametr `-m` nastaví zprávu merge commitu

---

### Cvičení 3: Použití přepínače --no-ff

```bash
# Krok 1: Vytvoř novou feature větev
git checkout -b feature/sidebar

# Krok 2: Přidej změny
echo "Postranní panel: Kategorie, Archiv, Hledání" > sidebar.txt
git add sidebar.txt
git commit -m "Přidán postranní panel"

# Krok 3: Vrať se na merge-cviceni (BEZ dalších commitů na merge-cviceni)
git checkout merge-cviceni

# Krok 4: Normálně by šlo o fast-forward, ale použij --no-ff
git merge --no-ff feature/sidebar -m "Merge: přidán postranní panel"

# Krok 5: Zkontroluj výsledek – merge commit EXISTUJE, i když nebyl nutný
git log --oneline --graph
# *   ddd4444 (HEAD -> merge-cviceni) Merge: přidán postranní panel
# |\
# | * eee5555 (feature/sidebar) Přidán postranní panel
# |/
# *   ccc3333 Merge: přidána patička z feature/footer
# ...

# Pro srovnání – jak by to vypadalo BEZ --no-ff:
# * eee5555 (HEAD -> merge-cviceni, feature/sidebar) Přidán postranní panel
# * ccc3333 Merge: přidána patička z feature/footer
# (žádný merge commit, lineární historie)
```

**🧠 Co ses naučil:**
- `--no-ff` (no fast-forward) vždy vytvoří merge commit, i když není nutný
- Výhoda: v historii vždy vidíš, kde větev začala a kde skončila
- Mnoho týmů používá `--no-ff` jako standard (např. git-flow workflow)
- Na GitHubu „Merge pull request" automaticky používá `--no-ff`

**💡 Tip – nastavení jako výchozí:**
```bash
# Nastav --no-ff jako výchozí chování pro konkrétní větev
git config branch.main.mergeoptions "--no-ff"
```

---

### Cvičení 4: Zobrazení merge historie v git log

```bash
# Krok 1: Zobraz pouze merge commity
git log --merges --oneline
# ddd4444 Merge: přidán postranní panel
# ccc3333 Merge: přidána patička z feature/footer

# Krok 2: Zobraz commity BEZ merge commitů
git log --no-merges --oneline

# Krok 3: Grafická vizualizace s dekorací
git log --oneline --graph --all --decorate

# Krok 4: Zobraz, co přinesl konkrétní merge
git log ccc3333^1..ccc3333^2 --oneline
# Vysvětlení:
# ccc3333^1 = první rodič (merge-cviceni před merge)
# ccc3333^2 = druhý rodič (feature/footer)
# Zobrazí commity, které merge přinesl

# Krok 5: Podívej se na změny v merge commitu
git show ccc3333 --stat
# Ukáže, jaké soubory se změnily díky merge

# Krok 6: Praktický alias pro přehledný log
git log --oneline --graph --all --decorate --color
```

**🧠 Co ses naučil:**
- `--merges` filtruje pouze merge commity
- `--no-merges` filtruje merge commity pryč
- `^1` a `^2` přistupují k rodičům merge commitu
- `git show` na merge commitu zobrazí, co merge přinesl

---

### Cvičení 5: Přerušení merge (git merge --abort)

```bash
# Krok 1: Vytvoř situaci, kde bude merge komplikovaný
git checkout -b feature/conflict-test

# Krok 2: Uprav soubor na feature větvi
echo "Navigace v2: Home | Blog | About | Contact" > navbar.txt
git add navbar.txt
git commit -m "Aktualizována navigace v2"

# Krok 3: Vrať se na merge-cviceni a uprav STEJNÝ soubor jinak
git checkout merge-cviceni
echo "Navigace update: Home | Products | About" > navbar.txt
git add navbar.txt
git commit -m "Aktualizována navigace - produkty"

# Krok 4: Zkus merge – vznikne KONFLIKT
git merge feature/conflict-test
# CONFLICT (content): Merge conflict in navbar.txt
# Automatic merge failed; fix conflicts and then commit the result.

# Krok 5: Zkontroluj stav
git status
# both modified: navbar.txt

# Krok 6: Podívej se na konflikt v souboru
cat navbar.txt
# <<<<<<< HEAD
# Navigace update: Home | Products | About
# =======
# Navigace v2: Home | Blog | About | Contact
# >>>>>>> feature/conflict-test

# Krok 7: Nechceš to řešit teď – PŘERUŠ merge
git merge --abort

# Krok 8: Ověř, že jsi zpět v původním stavu
git status
# On branch merge-cviceni – čistý stav, žádný konflikt
cat navbar.txt
# Navigace update: Home | Products | About
# (tvůj původní obsah je zachován)
```

**🧠 Co ses naučil:**
- `git merge --abort` bezpečně přeruší probíhající merge
- Vrátí vše do stavu před merge pokusem
- Žádná data se neztratí – je to naprosto bezpečné
- Použij, když si nejsi jistý, jak vyřešit konflikt, nebo chceš merge provést jindy

---

## 🧹 Ukliď po sobě

```bash
# Krok 1: Vrať se na původní větev
git checkout main

# Krok 2: Smaž cvičné větve
git branch -D merge-cviceni
git branch -D feature/navbar
git branch -D feature/footer
git branch -D feature/sidebar
git branch -D feature/conflict-test
# Poznámka: -D (velké D) smaže větev i pokud nebyla mergnutá do main
```

---

## 📊 Shrnutí – Quick Reference

| Příkaz | Co dělá | Kdy použít |
|--------|---------|------------|
| `git merge <větev>` | Spojí větev do aktuální | Integrace feature větve |
| `git merge --no-ff <větev>` | Vždy vytvoří merge commit | Zachování historie větvení |
| `git merge --ff-only <větev>` | Merge jen pokud je možný fast-forward | Bezpečný merge bez komplikací |
| `git merge --abort` | Přeruší probíhající merge | Nechceš řešit konflikt teď |
| `git merge -m "zpráva"` | Merge s vlastní zprávou | Popis, co merge přináší |
| `git log --merges` | Zobrazí pouze merge commity | Přehled provedených merge |
| `git log --no-merges` | Skryje merge commity | Čistší pohled na historii |
| `git log --oneline --graph` | Grafická vizualizace | Pochopení struktury větví |

---

## 💡 Tipy a best practices

1. **Vždy zkontroluj, na jaké jsi větvi:**
   ```bash
   git branch
   # Merge vždy spojuje DO aktuální větve
   ```

2. **Před merge aktualizuj obě větve:**
   ```bash
   git fetch origin
   git checkout main
   git pull
   git merge feature/moje-funkce
   ```

3. **Používej popisné merge zprávy:**
   ```bash
   # ❌ Špatně:
   git merge feature/auth -m "merge"

   # ✅ Správně:
   git merge feature/auth -m "Merge: přidáno přihlašování uživatelů (#42)"
   ```

4. **Po merge smaž feature větev:**
   ```bash
   git branch -d feature/hotova-funkce
   git push origin --delete feature/hotova-funkce
   ```

5. **Alias pro přehledný merge log:**
   ```bash
   git config --global alias.mlog "log --merges --oneline --graph"
   # Nyní můžeš použít: git mlog
   ```

---

## ⚠️ Časté chyby a jak se jim vyhnout

### 1. Merge do špatné větve
❌ **Špatně:**
```bash
git checkout feature/moje-funkce
git merge main  # Mergneš main DO feature – otočený směr!
```

✅ **Správně:**
```bash
git checkout main
git merge feature/moje-funkce  # Mergneš feature DO main
```

### 2. Zapomenuté commitnutí před merge
❌ **Špatně:**
```bash
# Máš necommitnuté změny
git merge feature/jina-vetev
# Git odmítne merge nebo vznikne zmatek
```

✅ **Správně:**
```bash
git stash          # Ulož rozpracované změny
git merge feature/jina-vetev
git stash pop      # Vrať rozpracované změny
```

### 3. Panika při konfliktu
❌ **Špatně:**
```bash
# Vznikne konflikt a ty nevíš, co dělat
# NIKDY nepoužívej: rm -rf .git  😱
```

✅ **Správně:**
```bash
# Klid! Máš dvě bezpečné možnosti:
git merge --abort           # Vrať vše zpět
# NEBO vyřeš konflikt ručně a commitni
```

### 4. Záměna fast-forward a 3-way merge
```bash
# Fast-forward = lineární historie, žádný merge commit
git merge feature           # Pokud je možný, provede fast-forward

# No fast-forward = vždy merge commit
git merge --no-ff feature   # Vždy vytvoří merge commit

# Pouze fast-forward = odmítne merge, pokud to nejde lineárně
git merge --ff-only feature # Selže, pokud nejde o fast-forward
```

---

## ✅ Checklist – Zvládl jsi?

- [ ] Rozumím rozdílu mezi fast-forward a 3-way merge
- [ ] Umím provést fast-forward merge
- [ ] Umím vytvořit 3-way merge s merge commitem
- [ ] Vím, kdy a proč použít `--no-ff`
- [ ] Dokážu zobrazit merge historii pomocí `git log --merges`
- [ ] Umím bezpečně přerušit merge pomocí `git merge --abort`
- [ ] Vím, že merge vždy spojuje DO aktuální větve

---

## ➡️ Co dál?

Nyní, když umíš spojovat větve, můžeš pokračovat na:

1. **[04-rebase-tutorial.md](04-rebase-tutorial.md)** – Přepisování historie (rebase vs. merge)
2. **[05-conflict-resolution.md](05-conflict-resolution.md)** – Řešení merge konfliktů podrobně

Nebo se vrať na:
- **[02-branch-analysis-tutorial.md](02-branch-analysis-tutorial.md)** – Analýza větví
- **[README.md](README.md)** – Přehled všech tutoriálů

---

## 📚 Další zdroje

- [Pro Git – Základy větvení a slučování](https://git-scm.com/book/cs/v2/V%C4%9Btve-v-syst%C3%A9mu-Git-Z%C3%A1klady-v%C4%9Btven%C3%AD-a-slu%C4%8Dov%C3%A1n%C3%AD)
- [Git Merge Documentation](https://git-scm.com/docs/git-merge)
- [Atlassian – Git Merge](https://www.atlassian.com/git/tutorials/using-branches/git-merge)

---

**Vytvořeno:** 2026-02-17  
**Autor:** GitHub Copilot (Claude)  
**Úroveň:** ⭐⭐ Mírně pokročilé
