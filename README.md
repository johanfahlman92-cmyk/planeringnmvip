# VerkstadPlan – Planeringsverktyg för industriverkstad

Enkelt planeringsverktyg för industriverkstäder. Hanterar projekt, personal, maskiner och Gantt-schema.

## Funktioner
- 📊 Dashboard med beläggning och deadlines
- 📅 Gantt-schema med 4-veckorsvy, navigerbart
- 📋 Projektlista med filter, status och framsteg
- 👷 Personalöversikt med beläggningsindikator
- 🔧 Maskinöversikt
- ➕ Lägg till projekt med eget projektnummer
- ✏️ Redigera och ta bort projekt
- 💾 Exportera till Excel

## Statuser
| Status | Betyder |
|--------|---------|
| Planerad | Jobb inplanerat, ej startat |
| Aktiv | Pågående jobb |
| Väntar order | Offert skickad, väntar på kundbekräftelse |
| Försenad | Passerat slutdatum |
| Klar | Avslutat |

## Driftsätt på Vercel (gratis, 2 minuter)

1. Skapa konto på [github.com](https://github.com) (gratis)
2. Skapa ett nytt repository, ladda upp `index.html` och `vercel.json`
3. Gå till [vercel.com](https://vercel.com), logga in med GitHub
4. Klicka **"New Project"** → välj ditt repository → **Deploy**
5. Du får en länk: `ditt-projekt.vercel.app` – dela med teamet!

## Nästa steg (backend + databas)
När ni vill ha riktig inloggning och persistent databas:
- Backend: Node.js + Express + PostgreSQL
- Hosting: Railway.app (~100 kr/mån)
- Allt i denna fil är återanvändbar som frontend
