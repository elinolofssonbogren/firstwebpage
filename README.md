```markdown
# firstwebpage

En enkel webbstartsida byggd med Jekyll (använder jekyll-theme-minimal).

## Kort beskrivning
Det som fanns tidigare i filen var en rubrik och några metadata (front matter-liknande rader):

- theme: jekyll-theme-minimal
- title: Octocat's homepage
- description: Bookmark this to keep an eye on my project updates!

Den här README:n förklarar hur du visar och anpassar sidan, samt ger exempel på filer du kan lägga till.

## Innehåll
- Om projektet
- Förhandsgranska lokalt
- Publicera på GitHub Pages
- Anpassa sidans innehåll och tema
- Exempel: index.md & _config.yml
- Bidra och licens
- Kontakt

## Om projektet
Det här är en väldigt enkel statisk webbplats som kan köras med Jekyll. Temat som nämns, `jekyll-theme-minimal`, ger en ren, minimalistisk layout. För att innehållet ska visas som en hemsida rekommenderas att du lägger en `index.md` eller `index.html` i projektets rot med lämplig front matter.

## Förhandsgranska lokalt
För att köra sidan lokalt med Jekyll behöver du Ruby, samt gem-paketen `jekyll` och `bundler`.

1. Installera Ruby om det inte redan finns.
2. Installera Jekyll och Bundler:
   ```bash
   gem install jekyll bundler
   ```
3. Kör webservern:
   ```bash
   bundle exec jekyll serve
   ```
   eller (om du inte använder Bundler):
   ```bash
   jekyll serve
   ```
4. Öppna http://localhost:4000 i din webbläsare.

Obs: Om ditt repo inte innehåller en Gemfile kan du ändå använda `jekyll serve`, men för mer komplexa sidor är det bra att lägga till en Gemfile och hantera beroenden med Bundler.

## Publicera på GitHub Pages
1. Gå till repoets Settings → Pages.
2. Välj den branch och mapp (vanligtvis `main` branch och `/ (root)` eller `/docs`) som ska byggas.
3. Välj GitHub Pages att använda GitHub Actions eller GitHubs inbyggda byggstöd för Jekyll (GitHub brukar bygga Jekyll-sidor automatiskt).
4. Efter några minuter kommer din sida vara tillgänglig på `https://<ditt-användarnamn>.github.io/<repo-namn>/` eller `https://<ditt-användarnamn>.github.io/` om repo är username.github.io.

## Anpassa sidans innehåll och tema
- Tema: Du kan ange temat i `_config.yml` med `theme: jekyll-theme-minimal`.
- Titel och beskrivning: sätt `title:` och `description:` i `_config.yml` eller i front matter i dina sidor.
- Startsida: skapa en `index.md` med front matter och innehåll för startsidan.

### Exempel: enkel index.md
```markdown
---
layout: default
title: Mina projekt
description: Välkommen till min enkla startsida!
---

# Hej och välkommen

Detta är min enkla webbplats. Här kan jag lägga upp länkar till projekt, kontaktinformation och uppdateringar.
```

### Exempel: enkel _config.yml
```yaml
theme: jekyll-theme-minimal
title: Elins första webbplats
description: En enkel sida för att visa projekt och uppdateringar.
```

Om du föredrar att innehållet ska visas direkt från Markdown-filen i repo-root, skapa `index.md` enligt exemplet ovan.

## Bidra
- Om du vill ändra sidan: gör en ny branch, redigera filer (t.ex. `index.md` eller `_config.yml`) och skapa en pull request.
- För små ändringar kan du också redigera direkt i GitHub Web UI.

## Licens
Lägg till en LICENSE-fil om du vill ange en licens (t.ex. MIT). Om inget anges är standarden att ingen explicit licens är satt.

## Kontakt
Om du vill att jag hjälper till att:
- skapa en färdig `index.md` åt dig,
- lägga till en `_config.yml` och Gemfile för lokal utveckling,
- eller förklara hur man sätter upp GitHub Pages steg-för-steg,
så skriv vad du vill att jag ska göra härnäst så gör jag det.

```
```
