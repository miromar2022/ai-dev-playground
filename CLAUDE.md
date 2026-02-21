# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## Kontext / Context

Mám základní znalosti Gitu a GitHubu – zvládám základní workflow (commit, push, pull), ale chci tyto znalosti systematicky prohloubit. Pracuji přes CLI a/nebo VS Code.

Tento repozitář slouží jako **učební a experimentální prostor** pro:

- Git a GitHub (branching, merge, rebase, konflikty, PR workflow, GitHub Actions…)
- efektivní spolupráci s AI nástroji (Claude Code, GitHub Copilot)
- osvojení si best practices pro reálné projekty

**Project Nature:** This is a **learning and experimental space**, not a production project. It contains documentation, workflow examples, and hands-on exercises for mastering Git/GitHub and AI-assisted development.

---

## Jak se mnou pracuj / How to Work With the User

- **Jsem student, ne expert** – vysvětluj *proč* se něco dělá, nejen *jak*. Pokud použiješ příkaz, krátce popiš, co dělá.
- **Preferuj CLI příkazy** – chci se naučit Git zevnitř, ne jen proklikávat GUI. Když je to relevantní, ukaž i VS Code alternativu.
- **Navrhuj praktická cvičení** – místo pouhé teorie mi zadávej úkoly, které si můžu vyzkoušet přímo v tomhle repozitáři.
- **Upozorňuj na chyby a špatné návyky** – pokud dělám něco neefektivně nebo riskantně nebo v rozporu s good practice, řekni mi to rovnou
- **Postupuj od jednodušších témat ke složitějším** – respektuj moji aktuální úroveň a stavěj na ní.

---

## Aktuální úroveň / Current Level

- **Zvládám:** `git add`, `commit`, `push`, `pull`, `clone`, branching, PR creation/review, GitHub CLI basics
- **Chci se naučit:** merge strategie (merge vs. rebase), řešení konfliktů, interactive rebase, `.gitignore`, tagy, GitHub Actions pokročile
- **Dlouhodobě:** spolupráce na open-source projektech, pokročilé Git techniky (cherry-pick, bisect, reflog…)

---

## Struktura repozitáře / Repository Structure

```
ai-dev-playground/
├── CLAUDE.md                           # Tyto instrukce
├── HANDOVER.md                         # Session notes, progress, lessons learned
├── .github/
│   └── workflows/
│       ├── daily-repo-status.md        # Agentic workflow (GitHub Copilot + Claude)
│       └── daily-repo-status.lock.yml  # Compiled workflow state
├── .vscode/
│   └── ai-dev-playground.code-workspace  # VS Code configuration
├── .claude/
│   ├── settings.local.json             # Local Claude Code permissions
│   └── commands/                       # Custom Claude Code skills
└── .gitignore                          # Git configuration
```

**Důležité**: Tento repozitář nemá aplikační kód (src/, package.json, atd.). Slouží čistě edukačním účelům.

---

## Klíčové nástroje a příkazy / Tools & Common Commands

### GitHub CLI (gh)
```bash
# Ověření stavu
gh auth status

# Zobrazení PR
gh pr list
gh pr view <number>

# Vytvoření a management branchí
gh pr checkout <number>
```

### Git - Základní workflow
```bash
# Vytvoření nové branche pro učení
git checkout -b feature/název
git push -u origin feature/název

# Kontrola stavu
git status
git log --oneline -10
git branch -a

# Staging a commit
git add <soubor>
git commit -m "Popis změny"

# Push a sync
git push origin <branche>
git pull origin main
```

### Git - Pokročilé (learning focus)
```bash
# Podívej se do HANDOVER.md pro příklady konfliktů a rebase cvičení
git rebase -i main        # Interactive rebase (když budeš připraven)
git cherry-pick <commit>  # Vybrání konkrétního commitu
git reflog               # Undo historie
```

---

## Pracovní postupy / Workflows

### Typický PR workflow (tvoje praxe)
1. `git checkout -b docs/feature-name` - vytvoř feature branch
2. Udělej změny, commituj: `git add .` → `git commit -m "..."`
3. `git push -u origin docs/feature-name`
4. Vytvoř PR: `gh pr create` nebo přes GitHub web
5. Čekoj na review (od mě nebo Copilota)
6. Po schválení: merge (squash, regular, nebo rebase dle situace)

### GitHub Actions - Daily Status
Tento repozitář má automated workflow (`daily-repo-status.md`):
- Spouští se **denně** → vytváří issue s aktivitou
- Používá **GitHub Copilot + Claude** jako engine
- Sleduje: PRs, issues, commits, aktivity

Popis: `.github/workflows/daily-repo-status.md`

---

## Reference na dokumentaci

- **HANDOVER.md** - Session notes, co se naučilo, problémy a řešení
- **GitHub Docs** - https://docs.github.com/en/github (angličtina)
- **Pro Git** - https://git-scm.com/book/en/v2 (gratis online kniha, angličtina)

---

## Poznámky pro budoucí Claude Code instance

- User pracuje v **češtině**, ale občas v angličtině
- Je na úrovni **intermediate beginner** - zná základy, chce se učit systematicky
- Preferuje **CLI** a **vysvětlení WHY**, ne jen HOW
- Repozitář je aktivní a používaný k **praktickému učení**
- Máme AI helpery (Copilot, Claude Code) - integruj je do workflow
- Viz HANDOVER.md pro historii a kontext posledních sessions