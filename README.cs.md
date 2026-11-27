# Smart Prompt: Interaktivní HTML5 Canvas prezentace (Glyph Engine & WebGL)

> Online článek a kontext na Vibemaker: [Interaktivní HTML5 Canvas prezentace](https://vibemaker.cz/clanek/html5-canvas-webgl-prezentace/)

<p align="center">
  <a href="https://vibemaker.cz/clanek/html5-canvas-webgl-prezentace/">
    <img src="docs/nahled.gif" alt="Interaktivní HTML5 Canvas prezentace">
  </a>
</p>

[English](README.md)

Kreativně-programátorský prompt, který vede AI asistenta k vygenerování kompletní offline HTML prezentace v jediném souboru s WebGL shaderem na pozadí, částicovým enginem a dvoufázovým karuselem.

## Spuštění

1. Otevřete soubor [cs/smart-prompt-html5-canvas-prezentace.md](cs/smart-prompt-html5-canvas-prezentace.md) (nebo anglickou verzi [en/smart-html5-canvas-presentation.md](en/smart-html5-canvas-presentation.md)).
2. Zkopírujte celý obsah souboru a vložte jej jako systémový prompt nebo první zprávu do svého AI asistenta (ChatGPT, Claude, Gemini či jiného kompatibilního nástroje).
3. Odpovězte na vstupní diagnostické otázky z Fáze 1. Stop-pojistka ve Fázi 6 nejprve spustí 8bodové interview z Fáze 1 včetně povinného určení autora a licence výsledné prezentace.

## Funkce

- Třívrstvá architektura: WebGL GLSL shader nebo CSS mesh gradient na pozadí, částicový glyph engine s pružinovou fyzikou a interaktivní karusel kapitol.
- Offline bezpečná pipeline `Path2D` přes offscreen canvas a `getImageData` funkční přímo přes protokol `file://` bez chyb CORS.
- Dvoufázový tok oddělující čistou úvodní scénu (Krok 0) od karet kapitol (Kroky 1..N).
- Vícevstupové ovládání: Drag & Throw myší, dotyková gesta, kolečko myši, šipky na klávesnici a spodní navigační tečky.
- Podpora HiDPI (`devicePixelRatio` s limitem 2) a automatické snížení počtu částic na mobilech pro plynulých 60 FPS.

## Co projekt není

Tento repozitář obsahuje specifikaci promptu, nikoli hotové šablony prezentací ani JS knihovny. Kvalita a úplnost vygenerovaného HTML závisí na použitém programovacím modelu.

## Jazyky

Anglická verze `en/smart-html5-canvas-presentation.md` i česká verze `cs/smart-prompt-html5-canvas-prezentace.md` vynucují stejnou třívrstvou architekturu a zápis SPDX/meta licence.

## Data a soukromí

Pouze statické Markdown soubory. Výsledné HTML prezentace běží 100% lokálně offline bez externích CDN.

## Soubory

| Soubor | Účel |
|---|---|
| [cs/smart-prompt-html5-canvas-prezentace.md](cs/smart-prompt-html5-canvas-prezentace.md) | Česká varianta promptu |
| [en/smart-html5-canvas-presentation.md](en/smart-html5-canvas-presentation.md) | Anglická varianta promptu |
| [README.md](README.md) | Anglická dokumentace |
| [README.cs.md](README.cs.md) | Česká dokumentace |
| [CHANGELOG.md](CHANGELOG.md) | Historie verzí |
| [LICENSE](LICENSE) | Veřejné uvolnění CC0 1.0 Universal |

## Licence a autor

Texty promptů i dokumentace jsou uvolněny jako volné dílo pod licencí [CC0 1.0 Universal](LICENSE). Uvedení autora má informační charakter.

### Autor

**Luděk Sušický** — biolog, středoškolský a vysokoškolský učitel informatických předmětů

- E-mail: [ludek.susicky@gmail.com](mailto:ludek.susicky@gmail.com)
- X: [@ludeksusicky](https://x.com/ludeksusicky)
- LinkedIn: [Luděk Sušický](https://www.linkedin.com/in/ludek-susicky/)
- GitHub: [@siberius](https://github.com/siberius) — další vzdělávací projekty a otevřené aplikace

[Repozitář na GitHubu](https://github.com/siberius/smart-html5-canvas-presentation)
