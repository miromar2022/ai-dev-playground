# ⚔️ Git Tutoriál 05: Řešení konfliktů

## 🎯 Co se naučíš

V tomto tutoriálu se naučíš:
- Proč vznikají konflikty a jak je rozpoznat
- Jak vypadají konfliktní značky (`<<<<<<<`, `=======`, `>>>>>>>`)
- Záměrně vytvořit konflikt pro procvičení
- Ručně vyřešit konflikt úpravou souboru
- Použít `git mergetool` pro vizuální řešení
- Řešit konflikty při rebase
- Bezpečně přerušit merge nebo rebase s konfliktem

**Předpoklady:** Znalost merge a rebase – viz [03-merge-tutorial.md](03-merge-tutorial.md) a [04-rebase-tutorial.md](04-rebase-tutorial.md)  
**Časová náročnost:** 30-45 minut  
**Obtížnost:** ⭐⭐⭐ Pokročilé

---

## 📚 Teoretický úvod

### Proč vznikají konflikty?

Konflikt nastane, když **dvě větve změní stejnou část stejného souboru** a Git nedokáže automaticky rozhodnout, která verze je správná. Git je velmi chytrý – většinu změn sloučí automaticky. Konflikt vznikne pouze tehdy, když se změny doslova překrývají.

```
Výchozí stav souboru (společný předek):
   řádek 1: Ahoj světe

Větev A změnila řádek 1:        Větev B změnila řádek 1:
   řádek 1: Hello World            řádek 1: Nazdar světe

→ KONFLIKT! Git neví, kterou verzi vybrat.
```

### Kdy konflikt NEVZNIKNE?

Git automaticky sloučí změny, pokud:

✅ Každá větev mění **jiný soubor**  
✅ Každá větev mění **jinou část** stejného souboru  
✅ Jedna větev přidává řádky a druhá mění jiné řádky  

### Jak vypadají konfliktní značky?

Když Git narazí na konflikt, vloží do souboru speciální značky:

```
<<<<<<< HEAD
Tvoje změna (aktuální větev)
=======
Změna z druhé větve
>>>>>>> feature/jina-vetev
```

| Značka | Význam |
|--------|--------|
| `<<<<<<< HEAD` | Začátek konfliktu – verze z **tvé aktuální větve** |
| `=======` | Oddělovač mezi dvěma verzemi |
| `>>>>>>> název-větve` | Konec konfliktu – verze z **větve, kterou merguješ** |

### Proces řešení konfliktu

```
1. Git oznámí konflikt → CONFLICT (content): Merge conflict in soubor.txt
2. Otevřeš soubor → najdeš konfliktní značky (<<<<<<<, =======, >>>>>>>)
3. Rozhodneš se:
   a) Ponecháš svou verzi
   b) Ponecháš verzi z druhé větve
   c) Vytvoříš kombinaci obou verzí
   d) Napíšeš úplně novou verzi
4. Odstraníš konfliktní značky
5. git add soubor.txt
6. git commit (dokončí merge)
```

---

## 💻 Praktická část

### Příprava: Vytvoř si cvičný prostor

```bash
# 1. Vytvoř novou větev pro cvičení
git checkout -b conflict-cviceni

# 2. Zkontroluj, že jsi na správné větvi
git branch  # * conflict-cviceni
```

---

### Cvičení 1: Záměrné vytvoření konfliktu (dvě větve, stejný řádek)

```bash
# Krok 1: Vytvoř výchozí soubor a commitni ho
cat > menu.txt << 'EOF'
Restaurace U Gita
==================
Předkrmy:
- Polévka dne

Hlavní jídla:
- Svíčková na smetaně
- Řízek s bramborovým salátem

Dezerty:
- Palačinky s džemem
EOF
git add menu.txt
git commit -m "Vytvořeno menu restaurace"

# Krok 2: Vytvoř první feature větev (šéfkuchař A)
git checkout -b feature/kuchyne-a

# Krok 3: Šéfkuchař A změní hlavní jídla
sed -i 's/- Svíčková na smetaně/- Svíčková na smetaně s knedlíkem/' menu.txt
sed -i 's/- Řízek s bramborovým salátem/- Grilovaný losos s bylinkami/' menu.txt
git add menu.txt
git commit -m "Kuchyně A: aktualizováno menu - losos místo řízku"

# Krok 4: Vrať se na výchozí větev
git checkout conflict-cviceni

# Krok 5: Vytvoř druhou feature větev (šéfkuchař B)
git checkout -b feature/kuchyne-b

# Krok 6: Šéfkuchař B změní STEJNÉ hlavní jídla (jinak)
sed -i 's/- Svíčková na smetaně/- Hovězí steak medium rare/' menu.txt
sed -i 's/- Řízek s bramborovým salátem/- Kuřecí supreme s risottem/' menu.txt
git add menu.txt
git commit -m "Kuchyně B: aktualizováno menu - steak a kuřecí"

# Krok 7: Vrať se na hlavní větev a mergni první větev (bez konfliktu)
git checkout conflict-cviceni
git merge feature/kuchyne-a -m "Merge: menu od kuchaře A"
# Fast-forward nebo čistý merge – bez problémů!

# Krok 8: Zkus mergnut druhou větev → KONFLIKT!
git merge feature/kuchyne-b
# Auto-merging menu.txt
# CONFLICT (content): Merge conflict in menu.txt
# Automatic merge failed; fix conflicts and then commit the result.

# Krok 9: Podívej se na stav
git status
# both modified: menu.txt

# Krok 10: Podívej se na konflikt v souboru
cat menu.txt
# Uvidíš konfliktní značky:
# <<<<<<< HEAD
# - Svíčková na smetaně s knedlíkem
# - Grilovaný losos s bylinkami
# =======
# - Hovězí steak medium rare
# - Kuřecí supreme s risottem
# >>>>>>> feature/kuchyne-b
```

**🧠 Co ses naučil:**
- Konflikt vznikne, když dvě větve mění **stejné řádky** v souboru
- Git jasně označí obě verze konfliktními značkami
- `git status` zobrazí soubory s konfliktem jako `both modified`
- Merge se zastaví a čeká na tvé rozhodnutí – nic se neztratí

---

### Cvičení 2: Ruční řešení konfliktu (úprava souboru)

```bash
# Návaznost na předchozí cvičení – máš otevřený konflikt v menu.txt

# Krok 1: Podívej se na konflikt podrobně
cat menu.txt
# Celý soubor s konfliktem:
# Restaurace U Gita
# ==================
# Předkrmy:
# - Polévka dne
#
# Hlavní jídla:
# <<<<<<< HEAD
# - Svíčková na smetaně s knedlíkem
# - Grilovaný losos s bylinkami
# =======
# - Hovězí steak medium rare
# - Kuřecí supreme s risottem
# >>>>>>> feature/kuchyne-b
#
# Dezerty:
# - Palačinky s džemem

# Krok 2: Vyřeš konflikt – vyber KOMBINACI obou verzí
# Rozhodnutí: vezmeme svíčkovou od kuchaře A a steak od kuchaře B
cat > menu.txt << 'EOF'
Restaurace U Gita
==================
Předkrmy:
- Polévka dne

Hlavní jídla:
- Svíčková na smetaně s knedlíkem
- Hovězí steak medium rare
- Grilovaný losos s bylinkami

Dezerty:
- Palačinky s džemem
EOF

# Krok 3: Ověř, že soubor neobsahuje žádné konfliktní značky
grep -n "<<<<<<\|======\|>>>>>>" menu.txt
# Žádný výstup = žádné konfliktní značky → dobře!

# Krok 4: Označ konflikt jako vyřešený
git add menu.txt

# Krok 5: Zkontroluj stav
git status
# All conflicts fixed but you are still merging.
# Changes to be committed: modified menu.txt

# Krok 6: Dokonči merge
git commit -m "Merge: kombinace menu od obou kuchařů"

# Krok 7: Ověř výsledek
git log --oneline --graph -5
cat menu.txt
```

**🧠 Co ses naučil:**
- Řešení konfliktu = **odstranění konfliktních značek** a **výběr správného obsahu**
- Nemusíš vybrat jen jednu verzi – můžeš **zkombinovat obě** nebo napsat **nový obsah**
- Po úpravě použij `git add` pro označení souboru jako vyřešeného
- `git commit` dokončí merge (bez `-m` se otevře editor s předvyplněnou zprávou)
- Vždy ověř, že v souboru nezůstaly konfliktní značky (`grep` je tvůj přítel)

---

### Cvičení 3: Použití git mergetool pro vizuální řešení

```bash
# Krok 1: Nejprve zjisti, jaké merge nástroje máš k dispozici
git mergetool --tool-help
# Zobrazí seznam dostupných nástrojů (vimdiff, meld, kdiff3, ...)

# Krok 2: Vytvoř nový konflikt pro procvičení
git checkout -b feature/otviracka-a
cat > hodiny.txt << 'EOF'
Otevírací doba
==============
Pondělí - Pátek: 10:00 - 22:00
Sobota: 11:00 - 23:00
Neděle: zavřeno
EOF
git add hodiny.txt
git commit -m "Přidána otevírací doba - varianta A"

git checkout conflict-cviceni
git checkout -b feature/otviracka-b
cat > hodiny.txt << 'EOF'
Otevírací doba
==============
Pondělí - Pátek: 9:00 - 21:00
Sobota - Neděle: 10:00 - 20:00
EOF
git add hodiny.txt
git commit -m "Přidána otevírací doba - varianta B"

git checkout conflict-cviceni
git merge feature/otviracka-a -m "Merge: otevírací doba A"
git merge feature/otviracka-b
# CONFLICT!

# Krok 3: Nastav a spusť mergetool
# Pro vimdiff (dostupný téměř všude):
git config merge.tool vimdiff
git mergetool
# Otevře se vizuální editor se třemi panely:
# VLEVO:  LOCAL  (tvoje větev – HEAD)
# UPROSTŘED: MERGED (výsledek – co se uloží)
# VPRAVO: REMOTE (druhá větev – feature/otviracka-b)

# V vimdiff:
# - Přepínání mezi okny: Ctrl+W a potom šipka
# - Pro převzetí LOCAL verze: :diffget LOCAL
# - Pro převzetí REMOTE verze: :diffget REMOTE
# - Ulož a zavři: :wqa

# Krok 4: Po vyřešení v mergetool
git add hodiny.txt
git commit -m "Merge: vyřešen konflikt otevírací doby"

# Krok 5: Smaž záložní soubory (.orig), které mergetool vytvoří
find . -name "*.orig" -delete
# Nebo nastav automatické mazání:
git config --global mergetool.keepBackup false
```

**🧠 Co ses naučil:**
- `git mergetool` otevře vizuální nástroj pro řešení konfliktů
- Dostupné nástroje záleží na tvém systému (vimdiff, meld, kdiff3, opendiff...)
- Mergetool zobrazí tři verze: LOCAL (tvoje), REMOTE (druhá), MERGED (výsledek)
- Po vyřešení je potřeba `git add` a `git commit`
- Mergetool vytváří `.orig` zálohy – můžeš je smazat nebo zakázat

**💡 Tip – populární merge nástroje:**
```bash
# Nastavení oblíbeného nástroje:
git config --global merge.tool meld       # Meld (Linux, grafický)
git config --global merge.tool opendiff   # FileMerge (macOS)
git config --global merge.tool vimdiff    # Vim (terminál, všude)
git config --global merge.tool vscode     # VS Code (viz níže)

# Nastavení VS Code jako mergetool:
git config --global merge.tool vscode
git config --global mergetool.vscode.cmd 'code --wait $MERGED'
```

---

### Cvičení 4: Řešení konfliktu při rebase

```bash
# Krok 1: Vytvoř výchozí situaci
git checkout conflict-cviceni
echo "Verze 1.0" > verze.txt
git add verze.txt
git commit -m "Verze 1.0"

# Krok 2: Vytvoř feature větev
git checkout -b feature/nova-verze
echo "Verze 2.0 - nové funkce" > verze.txt
git add verze.txt
git commit -m "Aktualizace na verzi 2.0"

echo "Changelog: přidány nové funkce" >> verze.txt
git add verze.txt
git commit -m "Přidán changelog"

# Krok 3: Vrať se a přidej konfliktní změnu na hlavní větvi
git checkout conflict-cviceni
echo "Verze 1.1 - oprava chyb" > verze.txt
git add verze.txt
git commit -m "Oprava: verze 1.1"

# Krok 4: Spusť rebase – vznikne konflikt
git checkout feature/nova-verze
git rebase conflict-cviceni
# CONFLICT (content): Merge conflict in verze.txt
# error: could not apply abc123... Aktualizace na verzi 2.0
# hint: Resolve all conflicts manually, mark them as resolved with
# hint: "git add/rm <conflicted_files>", then run "git rebase --continue".

# Krok 5: Podívej se na stav – liší se od merge konfliktu!
git status
# interactive rebase in progress; onto xyz789
# You are currently rebasing branch 'feature/nova-verze' on 'xyz789'.
#   (fix conflicts and then run "git rebase --continue")
# Unmerged paths:
#   both modified: verze.txt

# Krok 6: Vyřeš konflikt
cat verze.txt
# <<<<<<< HEAD
# Verze 1.1 - oprava chyb
# =======
# Verze 2.0 - nové funkce
# >>>>>>> abc123 (Aktualizace na verzi 2.0)

# Rozhodnutí: chceme verzi 2.0, ale zachováme info o opravě
echo "Verze 2.0 - nové funkce (zahrnuje opravy z 1.1)" > verze.txt

# Krok 7: Označ jako vyřešené a pokračuj v rebase
git add verze.txt
git rebase --continue
# Git aplikuje další commit – může vzniknout DALŠÍ konflikt!

# Pokud vznikne další konflikt, opakuj kroky 6-7
# Pokud ne, rebase je dokončen

# Krok 8: Zkontroluj výsledek
git log --oneline --graph -5
# Lineární historie – čistý výsledek
```

**🧠 Co ses naučil:**
- Při rebase může vzniknout konflikt **u každého přenášeného commitu** (ne jen jednou)
- Na rozdíl od merge, kde řešíš jeden velký konflikt, při rebase řešíš konflikty **postupně**
- `git rebase --continue` pokračuje v rebase po vyřešení konfliktu
- `git status` jasně ukazuje, že jsi uprostřed rebase
- Výsledkem je čistá lineární historie

**⚠️ Důležitý rozdíl merge vs. rebase konflikt:**

| | Merge konflikt | Rebase konflikt |
|---|---|---|
| Počet konfliktů | Jeden (celkový) | Může být více (za každý commit) |
| Značka HEAD | Tvoje aktuální větev | Větev, NA kterou rebasuješ |
| Dokončení | `git commit` | `git rebase --continue` |
| Přerušení | `git merge --abort` | `git rebase --abort` |

---

### Cvičení 5: Přerušení merge a rebase s konfliktem

```bash
# === ČÁST A: Přerušení merge ===

# Krok 1: Vytvoř konflikt
git checkout conflict-cviceni
echo "Nastavení: výchozí" > config.txt
git add config.txt
git commit -m "Výchozí konfigurace"

git checkout -b feature/config-a
echo "Nastavení: produkce" > config.txt
git add config.txt
git commit -m "Konfigurace pro produkci"

git checkout conflict-cviceni
echo "Nastavení: vývoj" > config.txt
git add config.txt
git commit -m "Konfigurace pro vývoj"

# Krok 2: Spusť merge → konflikt
git merge feature/config-a
# CONFLICT!

# Krok 3: Zkontroluj, že jsi uprostřed merge
git status
# On branch conflict-cviceni
# You have unmerged paths.

# Krok 4: Nechceš to řešit teď – PŘERUŠ merge
git merge --abort

# Krok 5: Ověř, že jsi zpět v čistém stavu
git status
# On branch conflict-cviceni – čistý stav
cat config.txt
# Nastavení: vývoj (tvůj původní obsah)

echo "✅ Merge úspěšně přerušen!"

# === ČÁST B: Přerušení rebase ===

# Krok 1: Vytvoř konfliktní situaci pro rebase
git checkout -b feature/config-b
echo "Nastavení: staging" > config.txt
git add config.txt
git commit -m "Konfigurace pro staging"

# Krok 2: Spusť rebase → konflikt
git rebase conflict-cviceni
# CONFLICT!

# Krok 3: Zkontroluj stav
git status
# interactive rebase in progress

# Krok 4: Přeruš rebase
git rebase --abort

# Krok 5: Ověř, že jsi zpět
git status
# On branch feature/config-b – čistý stav
cat config.txt
# Nastavení: staging (tvůj původní obsah)

echo "✅ Rebase úspěšně přerušen!"

# === ČÁST C: Užitečné příkazy uprostřed konfliktu ===

# Zobraz, které soubory mají konflikty:
git diff --name-only --diff-filter=U

# Zobraz konfliktní značky v souboru:
git diff

# Přijmi CELOU svou verzi (ours) pro konkrétní soubor:
git checkout --ours soubor.txt

# Přijmi CELOU verzi z druhé větve (theirs):
git checkout --theirs soubor.txt

# Zobraz tři verze souboru (base, ours, theirs):
git show :1:soubor.txt  # Společný předek (base)
git show :2:soubor.txt  # Tvoje verze (ours/HEAD)
git show :3:soubor.txt  # Verze z druhé větve (theirs)
```

**🧠 Co ses naučil:**
- `git merge --abort` bezpečně přeruší probíhající merge
- `git rebase --abort` bezpečně přeruší probíhající rebase
- Oba příkazy vrátí repozitář do stavu **před** zahájením operace
- `--ours` a `--theirs` umožňují přijmout celou verzi jedné strany
- `:1:`, `:2:`, `:3:` zobrazí tři stádia souboru při konfliktu
- Je **naprosto bezpečné** přerušit merge/rebase – žádná data se neztratí

---

## 🧹 Ukliď po sobě

```bash
# Krok 1: Vrať se na původní větev
git checkout main

# Krok 2: Smaž všechny cvičné větve
git branch -D conflict-cviceni
git branch -D feature/kuchyne-a
git branch -D feature/kuchyne-b
git branch -D feature/otviracka-a
git branch -D feature/otviracka-b
git branch -D feature/nova-verze
git branch -D feature/config-a
git branch -D feature/config-b
# Poznámka: -D (velké D) smaže větev i pokud nebyla mergnutá do main
# Některé větve nemusí existovat – to je v pořádku, Git jen vypíše chybu

# Krok 3: Smaž případné .orig soubory
find . -name "*.orig" -delete
```

---

## 🖥️ VS Code: Řešení konfliktů

VS Code má vynikající vestavěnou podporu pro řešení konfliktů:

### Automatická detekce

Když otevřeš soubor s konfliktem, VS Code:
1. **Zvýrazní** konfliktní oblasti barevně (zelená = tvoje, modrá = příchozí)
2. Zobrazí **inline tlačítka** nad každým konfliktem:
   - `Accept Current Change` – ponechá tvou verzi
   - `Accept Incoming Change` – přijme druhou verzi
   - `Accept Both Changes` – ponechá obě verze
   - `Compare Changes` – otevře porovnání vedle sebe

### Merge Editor (VS Code 1.69+)

```
1. Otevři soubor s konfliktem
2. Klikni na "Resolve in Merge Editor" v horní liště
3. Uvidíš tři panely:
   - VLEVO: Tvoje verze (Current)
   - VPRAVO: Příchozí verze (Incoming)
   - DOLE: Výsledek (Result)
4. Zaškrtávej, co chceš ponechat
5. Klikni na "Complete Merge"
```

### Klávesové zkratky ve VS Code

| Zkratka | Akce |
|---------|------|
| `Ctrl+Shift+G` | Otevři Git panel |
| Klik na soubor v "Merge Changes" | Otevři konfliktní soubor |
| `Accept Current Change` | Ponech svou verzi |
| `Accept Incoming Change` | Přijmi druhou verzi |

---

## 💡 Tipy pro předcházení konfliktům

1. **Často synchronizuj s hlavní větví:**
   ```bash
   git fetch origin
   git rebase origin/main
   # Pravidelná synchronizace = menší konflikty
   ```

2. **Komunikuj s týmem:**
   ```
   Pokud víš, že budeš měnit soubor, na kterém pracuje kolega,
   domluvte se předem. Prevence > řešení.
   ```

3. **Dělej malé, časté commity:**
   ```bash
   # ❌ Jeden obrovský commit s 50 změněnými soubory
   git commit -m "Vše hotovo"

   # ✅ Malé logické commity
   git commit -m "Přidán login formulář"
   git commit -m "Přidána validace hesla"
   git commit -m "Přidáno přihlášení přes Google"
   ```

4. **Používej `.gitattributes` pro automatické řešení:**
   ```bash
   # V .gitattributes:
   # Binární soubory – vždy použij naši verzi
   *.png merge=ours
   *.jpg merge=ours

   # Automaticky generované soubory – vždy přegeneruj
   package-lock.json merge=ours
   ```

5. **Rozděluj práci do nezávislých souborů:**
   ```
   Pokud dva lidé pracují na různých souborech,
   konflikty nevzniknou. Dobrá architektura = méně konfliktů.
   ```

---

## ⚠️ Časté chyby a jak se jim vyhnout

### 1. Zapomenuté konfliktní značky v souboru
❌ **Špatně:**
```bash
# Commitneš soubor, ve kterém zůstaly <<<<<<< značky
git add soubor.txt
git commit -m "Vyřešen konflikt"
# Soubor obsahuje broken kód s <<<<<<< =======  >>>>>>>
```

✅ **Správně:**
```bash
# Vždy ověř, že značky jsou pryč
grep -rn "<<<<<<\|======\|>>>>>>" soubor.txt
# Žádný výstup = OK
git add soubor.txt
git commit -m "Vyřešen konflikt"
```

### 2. Záměna --ours a --theirs při rebase
```bash
# ⚠️ POZOR: Při rebase jsou ours/theirs OBRÁCENĚ než při merge!

# Při MERGE:
git checkout --ours soubor.txt    # = tvoje větev (HEAD)
git checkout --theirs soubor.txt  # = mergovaná větev

# Při REBASE:
git checkout --ours soubor.txt    # = větev, NA kterou rebasuješ (main)
git checkout --theirs soubor.txt  # = tvoje commity, které přenášíš
```

### 3. Panika při konfliktu
❌ **Špatně:**
```bash
# Vznikne konflikt a ty smazeš repozitář
rm -rf .git  # 😱 NIKDY!
```

✅ **Správně:**
```bash
# Klid! Máš bezpečné možnosti:
git merge --abort     # Vrať merge zpět
git rebase --abort    # Vrať rebase zpět
# Žádná data se neztratí!
```

### 4. Řešení konfliktu bez porozumění kódu
❌ **Špatně:**
```bash
# Slepě přijmeš jednu verzi bez kontroly
git checkout --theirs .
git add .
git commit -m "Vyřešen konflikt"
```

✅ **Správně:**
```bash
# Podívej se, co obě verze dělají
git diff
# Prokonzultuj s autorem druhé verze, pokud si nejsi jistý
# Teprve potom vyřeš konflikt informovaně
```

---

## 📊 Shrnutí – Quick Reference

| Příkaz | Co dělá | Kdy použít |
|--------|---------|------------|
| `git merge --abort` | Přeruší merge | Nechceš řešit konflikt teď |
| `git rebase --abort` | Přeruší rebase | Nechceš řešit konflikt teď |
| `git rebase --continue` | Pokračuje v rebase | Po vyřešení konfliktu |
| `git add <soubor>` | Označí konflikt jako vyřešený | Po ruční úpravě souboru |
| `git checkout --ours <soubor>` | Přijme tvou verzi | Chceš zahodit druhou verzi |
| `git checkout --theirs <soubor>` | Přijme druhou verzi | Chceš zahodit svou verzi |
| `git mergetool` | Spustí vizuální nástroj | Preferuješ grafické řešení |
| `git diff --name-only --diff-filter=U` | Zobrazí konfliktní soubory | Orientace v konfliktu |
| `git show :1:<soubor>` | Společný předek (base) | Pochopení původního stavu |
| `git show :2:<soubor>` | Tvoje verze (ours) | Porovnání verzí |
| `git show :3:<soubor>` | Verze z druhé větve (theirs) | Porovnání verzí |
| `grep -rn "<<<<<<" .` | Najde zbylé konfliktní značky | Kontrola před commitem |

---

## ✅ Checklist – Zvládl jsi?

- [ ] Rozumím, proč a kdy vznikají konflikty
- [ ] Poznám konfliktní značky (`<<<<<<<`, `=======`, `>>>>>>>`) v souboru
- [ ] Umím záměrně vytvořit konflikt pro procvičení
- [ ] Dokážu ručně vyřešit konflikt úpravou souboru
- [ ] Znám `git mergetool` a umím ho nakonfigurovat
- [ ] Umím řešit konflikty při rebase (`git rebase --continue`)
- [ ] Umím bezpečně přerušit merge (`git merge --abort`)
- [ ] Umím bezpečně přerušit rebase (`git rebase --abort`)
- [ ] Znám rozdíl mezi `--ours` a `--theirs` (a pozor na rebase!)
- [ ] Vím, jak kontrolovat zbylé konfliktní značky (`grep`)
- [ ] Znám tipy pro předcházení konfliktům

---

## ➡️ Co dál?

Nyní, když umíš řešit konflikty, můžeš pokračovat na:

1. **[06-git-stash-tutorial.md](06-git-stash-tutorial.md)** – Odkládání rozpracovaných změn (git stash)

Nebo se vrať na:
- **[04-rebase-tutorial.md](04-rebase-tutorial.md)** – Přepisování historie (rebase)
- **[README.md](README.md)** – Přehled všech tutoriálů

---

## 📚 Další zdroje

- [Pro Git – Základy větvení a slučování (konflikty)](https://git-scm.com/book/cs/v2/V%C4%9Btve-v-syst%C3%A9mu-Git-Z%C3%A1klady-v%C4%9Btven%C3%AD-a-slu%C4%8Dov%C3%A1n%C3%AD)
- [Git Merge Documentation](https://git-scm.com/docs/git-merge)
- [Git Mergetool Documentation](https://git-scm.com/docs/git-mergetool)
- [Atlassian – Git Merge Conflicts](https://www.atlassian.com/git/tutorials/using-branches/merge-conflicts)

---

**Vytvořeno:** 2026-02-17  
**Autor:** GitHub Copilot (Claude)  
**Úroveň:** ⭐⭐⭐ Pokročilé
