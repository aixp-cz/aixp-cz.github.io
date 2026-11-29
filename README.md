# AIXP – AI eXPeriments

Statický katalog experimentů pro GitHub Pages. Bez vlastního backendu, databáze a build workflow.

## Nasazení

1. Nahrajte **obsah tohoto adresáře** do kořene veřejného repozitáře `aixp-cz/aixp-cz.github.io`.
2. Settings → Pages → Deploy from a branch → `main` → `/ (root)`.
3. Custom domain: `aixp.cz` (DNS musí ukazovat na GitHub Pages). Po ověření zapněte Enforce HTTPS.
4. Repozitáře experimentů v téže organizaci publikujte přes Pages z `/docs` nebo z kořene. Nepřidávejte jim vlastní custom domain. Pro hotové HTML přidejte `.nojekyll` do publikačního adresáře experimentu, nikoli do tohoto repozitáře.

Název organizace je nastaven v `_config.yml` (`github_owner`). Pokud je skutečný název jiný, upravte ho a použijte odpovídající název hlavního repozitáře `<organizace>.github.io`. Dědění domény funguje pro projekty téže organizace.

## Přidání experimentu

Vytvořte jediný soubor `_experiments/nazev-repozitare.md`:

```markdown
---
title: Název experimentu
agent: Claude
repository: nazev-repozitare
model: Přesná verze modelu
date: 2026-11-29
status: Probíhá
tags: [tema1, tema2]
---
Krátká anotace v Markdownu.
```

Povinná pole: `title`, `agent`, `repository`. Ostatní jsou volitelná. Pro barevné rozlišení používejte `GPT`, `Claude`, `Grok` (jiné názvy se zobrazí neutrálně). Katalog se řadí podle názvu.

Odkazy se generují automaticky:
- Prezentace: `/nazev-repozitare/`
- GitHub: `https://github.com/aixp-cz/nazev-repozitare`

Pokud je experiment v jiné organizaci, lze doplnit `owner: jiny-vlastnik`. Jeho výchozí prezentace pak směřuje na `https://jiny-vlastnik.github.io/nazev-repozitare/`. Oba odkazy lze přepsat poli `presentation_url` a `github_url`.

## Lokální náhled (volitelný)

S Ruby a Bundlerem: `bundle install` a `bundle exec jekyll serve`.
