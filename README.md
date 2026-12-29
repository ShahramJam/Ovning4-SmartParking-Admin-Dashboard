# SmartParking Admin Dashboard (Övning 4)

En responsiv och tillgänglig adminpanel för **SmartParking** byggd enligt specifikationerna för **Frontend-utveckling – Övning 4**. Projektet innehåller lösningar i både **Bootstrap 5** och **Tailwind CSS** och är optimerat för att uppnå **100/100** i Google Lighthouse (Performance, Accessibility, Best Practices och SEO).

---

## Funktioner & Kravuppfyllelse

### Nivå 1 – Grundläggande layout & komponenter
* **Semantisk HTML:** Strukturerad med `<header>`, `<nav>`, `<main>` och `<footer>` samt tydlig rubrikhierarki (`<h1>`–`<h3>`).
* **Responsiv navigering:** Sidofält (vänstermeny) på desktop som fälls ihop till en mobilmeny på mindre skärmar.
* **Nyckeltal (Cards & Badges):** Tre statistikkort högst upp (*Intäkter idag*, *Aktuell beläggning* och *Felanmälda rutor* med en röd varningsbadge).
* **Senaste aktivitet (Tables):** Responsiv tabell med randiga rader och hover-effekt som visar de 5 senaste parkeringarna med status-badges (*Aktiv* / *Avslutad*).
* **Felanmälan & Åtgärd (Modals & Buttons):** Sektion för aktiva felanmälningar med en åtgärdsknapp som öppnar en bekräftelsemodal (*"Vill du markera denna ruta som reparerad?"*).

### Nivå 2 – WCAG & Tillgänglighet
* **ARIA-etiketter:** Alla ikon- och symbolknappar (mobilmeny och modalens stäng-knapp) har beskrivande `aria-label`.
* **Fokushantering:** Tangentbordsfokus flyttas in i modalen när den öppnas och återställs när den stängs (samt stöd för `Escape`-tangenten).
* **Färgkontrast:** Anpassade färger på badges och knappar för att uppfylla WCAG AA-kraven för kontrastförhållande.
* **Lighthouse-optimering:** Inkluderar `<meta name="description">` för SEO samt en inline SVG-favicon för att undvika `404`-fel i konsolen.

---

## Filer i projektet

| Filnamn | Beskrivning |
| :--- | :--- |
| `smartparking-dashboard.html` | Version byggd med **Bootstrap 5.3** |
| `smartparking-dashboard-tailwind.html` | Version byggd med **Tailwind CSS** |
| `README.md` | Projektdokumentation |

---

## Kom igång

1. Ladda ner valfri `.html`-fil.
2. Öppna filen direkt i din webbläsare eller starta en lokal utvecklingsserver (t.ex. med VS Code *Live Server* eller `npx serve`).
3. Kör **Lighthouse** i Chrome DevTools (`F12` → fliken **Lighthouse**) för att verifiera poängen.
