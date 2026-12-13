---
progetto: INT-005-Mechloops-Blog
fase: in produzione
tocca_a: Claude
aggiornato: 13-12-2026 07:45
---
<!-- Scritto ogni mattina dal flow 022 Storia dei progetti e aggiornato dalla skill punto-ripresa quando salva una ripresa. Le correzioni si dicono a Claude o a Grok. -->

# Stato — INT-005 Mechloops Blog

## Situazione

Il blog Astro ha una home e un articolo pubblico, la guida sull'AI nelle PMI italiane, sotto la base /blog.
Dopo l'audit del 22-08-2026 restano due advisory alte, che richiedono il passaggio da Astro 6 ad Astro 7.
Non risultano interventi di codice aperti. La crescita del catalogo va coordinata con il Marketing Center.

## Prossimo passo

- Aggiornare ad Astro 7 e collaudare a parte, senza `npm audit fix --force` durante la migrazione strutturale. — tocca a Claude

## Scadenze

Nessuna scritta.

## Ultime comunicazioni

Nessuna registrata.

## Ultime decisioni

- 22-08-2026 — Il sito resta un'unica unità nella madre; il runtime Astro è raccolto in `codice/` e Vercel lo usa come Root Directory.
- Aprile 2026 — Prima versione: Astro statico con contenuti Markdown tipizzati, Tailwind, sitemap in build, pubblicazione sotto `/blog` del dominio Mechloops.

## Cambio d'identità da confermare

Nessuno.
