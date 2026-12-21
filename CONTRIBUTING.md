# Contributing to ARA 3015 — Dreamer · Kingdoms

Thank you for helping improve this local-first, trilingual (EN/PT/ES) dreams & fantasy agent.

## Principles
- **Local-first:** the page must keep working by opening `index.html` directly, with no account, server, build step or network dependency. User material stays in browser storage on the user's device.
- **i18n parity:** every user-facing string, prompt and document exists in English, Português (pt-BR) and Español. Adding a key or section in one language means adding it in all three, with the same meaning and structure.
- **Creative, not clinical:** dream readings are prompts for imagination, never medical or psychological diagnosis.
- **Small and readable:** prefer plain HTML/CSS/JS, no heavy frameworks, and names that match the Dreamer/Kingdoms vocabulary.

## Before you submit
1. Open `index.html` locally and try the flow in all three languages.
2. Run the test suite:

   ```sh
   node tests/run.mjs
   ```

3. Check that README.md, README.pt-BR.md and README.es.md still agree, and update `docs/guide.md` / `examples/scenarios.md` when behaviour changes.
4. Keep commits focused, with a clear message such as `Add dream symbol glossary prompt`.

## Reporting issues
Describe the language, browser, what you typed (with private details removed), what you expected and what happened. Screenshots help; personal dream content is never required.

## Português (pt-BR)
Contribuições devem manter o funcionamento local-first (abrir `index.html` sem servidor), a paridade trilíngue EN/PT/ES em toda a interface e documentação, e o caráter criativo — nunca clínico — das leituras de sonhos. Antes de enviar, teste nos três idiomas e rode `node tests/run.mjs`.

## Español
Las contribuciones deben mantener el funcionamiento local-first (abrir `index.html` sin servidor), la paridad trilingüe EN/PT/ES en toda la interfaz y la documentación, y el carácter creativo — nunca clínico — de las lecturas de sueños. Antes de enviar, prueba en los tres idiomas y ejecuta `node tests/run.mjs`.
