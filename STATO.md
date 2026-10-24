---
progetto: INT-005-Mechloops-Blog
fase: in produzione
tocca_a: nessuno
aggiornato: 24-10-2026 22:00
---
<!-- Scritto ogni sera dal flow 022 Storia dei progetti. Non si modifica a mano: le correzioni si dicono a Claude o a Grok. -->

# Stato — INT-005 Mechloops Blog

## Situazione

Il sito Astro contiene una home blog e un articolo pubblico (guida pillar sull'AI nelle PMI italiane). La build genera pagine, sitemap e asset sotto la base `/blog`.
L'audit del 22-08-2026 è sceso da nove a tre advisory; le due alte residue richiedono il salto da Astro 6 ad Astro 7.
Non risultano interventi di codice aperti. La crescita del catalogo editoriale va coordinata con il Marketing Center.

## Prossimo passo

- Aggiornare ad Astro 7 e collaudare a parte, senza `npm audit fix --force` durante la migrazione strutturale — tocca a Claude

## Scadenze

Nessuna scritta.

## Ultime comunicazioni

Nessuna registrata.

## Ultime decisioni

- 22-08-2026 — Il sito resta un'unica unità nella madre; il runtime Astro è raccolto in `codice/` e Vercel lo usa come Root Directory.
- Aprile 2026 — Prima versione: Astro statico con contenuti Markdown tipizzati, Tailwind, sitemap in build, pubblicazione sotto `/blog` del dominio Mechloops.

## Cambio d'identità da confermare

Nessuno.
