# Landing Generator — Valle Benedetta

Strumento browser-based per creare landing page di conversione per i ritiri di Valle Benedetta. Sviluppato da Eraldo Genovese durante il percorso di coaching con WeAreMarketers.

## Come si usa

1. Aprire `index.html` in un browser (Chrome o Firefox consigliati)
2. Compilare il brief nel pannello sinistro — 7 gruppi di sezioni
3. L'anteprima si aggiorna in tempo reale nel pannello destro
4. Quando il brief è completo: **File → Esporta HTML pulito** per ottenere la landing page pronta

## Struttura del brief

| Gruppo | Contenuto |
|--------|-----------|
| **Strategia di campagna** | Nome ritiro, sottotitolo, date, livello Schwartz, fonte traffico, foto hero |
| **Avatar & Identità** | Profilo partecipante ideale, 3 dolori, 3 desideri, 3 obiezioni + Qualifying Statement [X][Y][Z][W] |
| **Esperienza & Programma** | Sequenza immaginativa (1 scena, tutti i sensi), programma giornata tipo, attività e pratiche |
| **Prove sociali** | Micro-testimonianze (dopo la scena) + testimonianze estese con struttura prima/dopo |
| **Bio facilitatore** | Hero's Journey — "result in advance" (Kern) + storia problema → scoperta → metodo |
| **Offerta & Pricing** | Prezzo principale, tipologie camera, partecipazione consapevole, cosa è incluso, posti disponibili |
| **Obiezioni & Chiusura** | FAQ (5-7 domande mix logistica+psicologica), cancellation policy, P.S. (secondo hook Kern) |

I **blocchi brand** (Il luogo, Le camere, La cucina) sono fissi e pre-caricati con foto reali di Valle Benedetta. Compaiono su ogni landing page automaticamente.

## Framework di riferimento

Il tool integra i framework di conversion copywriting del percorso WeAreMarketers:

| Framework | Dove appare |
|-----------|-------------|
| **Rosenthal** | Avatar, Qualifying Statement, Sequenza Immaginativa, Attività |
| **Kern** | Bio facilitatore (result in advance), Scarcità, P.S. |
| **Wiebe** | Social proof, FAQ |
| **Brunson** | Programma giornata tipo |
| **WeAreMarketers (WAM)** | Strategia di campagna, Pricing |

## Come si integra nella pipeline FF

Questo tool è il **layer del brief** della pipeline agentica VB 2.0:

```
Notion (DB Ritiri ed eventi) → pre-fill brief
Google Places API → auto-popola testimonials
Generator → HTML ottimizzato
Vercel → deploy preview
Google PSI → self-verification loop
Cloudflare DNS (VB-40) → sottodominio vallebenedetta.org
```

Vedi Linear: [VB-51](https://linear.app/valle-benedetta/issue/VB-51) per l'analisi completa e le issue di follow-up.

## Demo

| Versione | Guarda |
|----------|--------|
| How-to (italiano) | [![Come si usa il Landing Generator](https://ik.imagekit.io/ffmediaengine/videos/valle-benedetta/landing-generator-how-to-thumbnail_R8RiHSINnN.png)](https://res.cloudinary.com/dizz86gfz/video/upload/v1779198730/videos/valle-benedetta/landing-generator-how-to-2026-05-19.mp4) |
| Creative edit | [![Ogni pagina inizia con una scelta](https://ik.imagekit.io/ffmediaengine/videos/valle-benedetta/landing-generator-rubin-thumbnail_CLi7XLuw6.png)](https://ik.imagekit.io/ffmediaengine/videos/valle-benedetta/landing-generator-rubin-2026-05-19_zOWYJqdhC.mp4) |

Prodotti da Flowing Future via Remotion · [VB-63](https://linear.app/valle-benedetta/issue/VB-63)

## Status

- **Tool**: ✅ Funzionale — apri `index.html` localmente
- **Seed data**: "Mi fido e mi affido" (ritiro di esempio)
- **Deploy**: 🔜 Pianificato via Vercel + Cloudflare DNS (VB-40)
- **Pipeline agentica**: 🔜 VB 2.0 MVP (issue dedicata)

## Issue correlate

- [VB-9](https://linear.app/valle-benedetta/issue/VB-9) — Landing page Relax (June 5–7)
- [VB-10](https://linear.app/valle-benedetta/issue/VB-10) — Landing page Vivi la tua vita autentica (June 21)
- [VB-40](https://linear.app/valle-benedetta/issue/VB-40) — Migrazione DNS a Cloudflare
- [VB-12](https://linear.app/valle-benedetta/issue/VB-12) — Notion KB (fonte di verità contenuto ritiri)
