# Milan Expat Hub — Come pubblicare il sito (gratis)

## Cosa c'è in questa cartella
- `index.html` — homepage
- `category-tax-advisors.html` — pagina categoria (template da duplicare per le altre 3 categorie)
- `professional-example.html` — pagina profilo di un singolo professionista (template da duplicare per ogni nuovo professionista)
- `for-professionals.html` — pagina dove i professionisti si candidano per essere listati
- `guide-codice-fiscale.html` — prima guida SEO (template da duplicare per le altre guide)
- `assets/style.css` — tutto lo stile del sito, un solo file da modificare per cambiare colori/font ovunque

## Come pubblicarlo gratis su GitHub Pages (consigliato — nessun limite di crediti)

A differenza di Netlify (che dal 2025 usa un sistema a crediti mensili, 300 gratis/mese, che si esauriscono facilmente con tanti aggiornamenti), **GitHub Pages è completamente gratuito senza alcun sistema a crediti** — ideale per un sito statico come questo, soprattutto mentre sei ancora in fase di modifiche frequenti.

1. Vai su **github.com** e crea un account gratuito, se non ce l'hai già
2. Clicca **"New repository"** (in alto a destra, icona "+")
3. Dai un nome al repository, es. `milanexpathub` — lascialo **Public** — poi "Create repository"
4. Nella pagina del repository appena creato, clicca **"uploading an existing file"** (link che appare nella pagina vuota)
5. Trascina **tutti i file e cartelle** che sono dentro la cartella `milanexpathub` (index.html, assets, tutti gli altri .html — NON trascinare la cartella stessa, ma il suo contenuto) e clicca "Commit changes"
6. Vai su **Settings** (in alto nel repository) → **Pages** (menu a sinistra)
7. In "Branch", seleziona **main** e cartella **/ (root)**, poi **Save**
8. Dopo 1-2 minuti il sito sarà online su un indirizzo tipo `tuonomeutente.github.io/milanexpathub`

**Per usare il tuo dominio vero** (es. milanexpathub.com):
- Compra il dominio (Namecheap, Google Domains, ecc.)
- Sempre in Settings → Pages, inserisci il dominio nel campo "Custom domain"
- Dal pannello del tuo provider di dominio, aggiungi i record DNS che GitHub ti indica (di solito alcuni record A + un CNAME) — la guida ufficiale è su `docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site`

**Come aggiornare il sito in futuro**: ogni volta che modifichi un file, torna sul repository GitHub, apri il file da modificare, clicca l'icona matita (edit), incolla il nuovo contenuto, e clicca "Commit changes" — il sito si aggiorna automaticamente in 1-2 minuti, **senza consumare crediti o avere limiti**.

**Nota sui form**: Formspree funziona allo stesso identico modo su GitHub Pages, nessuna modifica necessaria — è un servizio esterno indipendente dall'hosting.

---

## Come pubblicarlo gratis su Netlify (alternativa, attenzione ai crediti)

1. Vai su **netlify.com** e crea un account gratuito (puoi usare Google/GitHub per accedere)
2. Una volta nella dashboard, cerca l'opzione **"Add new site" → "Deploy manually"** (o "Drag and drop")
3. Prendi l'intera cartella `milanexpathub` (quella che contiene `index.html` e la cartella `assets`) e **trascinala** nella finestra di Netlify
4. In pochi secondi il sito sarà online con un indirizzo tipo `random-name-123.netlify.app`
5. Per usare il tuo dominio vero (es. milanexpathub.com):
   - Compra il dominio (es. su Namecheap o Google Domains, 10-15€/anno)
   - In Netlify vai su **"Domain settings" → "Add custom domain"**
   - Segui le istruzioni per puntare il dominio a Netlify (di solito basta cambiare 2 record DNS dal pannello del tuo provider di domini)

Ogni volta che modifichi un file e vuoi aggiornare il sito online, basta tornare su Netlify e trascinare di nuovo la cartella (oppure, se vuoi un flusso più comodo in futuro, collegare la cartella a un repository GitHub e Netlify aggiorna automaticamente ad ogni modifica).

## Come far funzionare il form di contatto (gratis)

Il sito usa **Formspree** per inviare le email dei form senza bisogno di un backend.

1. Vai su **formspree.io** e crea un account gratuito (il piano free permette 50 invii al mese, sufficiente per iniziare)
2. Crea un nuovo "Form", ti darà un link tipo `https://formspree.io/f/abc12345`
3. Apri ogni file HTML che contiene un form (`professional-example.html`, `for-professionals.html`, e ogni futura pagina professionista) e sostituisci `YOUR_FORM_ID` nella riga:
   ```
   <form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
   ```
   con il tuo vero ID, es:
   ```
   <form action="https://formspree.io/f/abc12345" method="POST">
   ```
4. Ripubblica il sito (ricarica la cartella su Netlify)
5. Da quel momento, ogni form compilato ti arriva via email all'indirizzo con cui ti sei registrato su Formspree

**Nota**: se vuoi che i lead di professionisti diversi arrivino a email diverse (utile più avanti), Formspree supporta più form gratuiti separati — basta creare un form per ogni professionista e usare endpoint diversi.

## Indirizzo + zona con link a Google Maps

Ogni listing mostra "📍 Address on file — Zona" come testo cliccabile che apre Google Maps. Il "📍 Address on file" è un placeholder: quando il professionista ti conferma l'indirizzo esatto, sostituiscilo.

Formato da usare in ogni listing-card o pagina profilo:
```html
<span><a href="https://www.google.com/maps/search/?api=1&query=VIA+NOME+VIA+NUMERO+Milan" target="_blank" rel="noopener" style="color:var(--navy); text-decoration:underline;">📍 Via Nome Via 12 — Porta Nuova, Milan</a></span>
```
Basta scrivere l'indirizzo reale sia nel testo visibile sia nella query del link (sostituendo gli spazi con `+`), e il link porterà dritto a quel punto su Google Maps — niente bisogno di coordinate o API key.

## Sistema di recensioni verificate (chiuso, non aperto a chiunque)

Ogni pagina profilo professionista ha una sezione "Client reviews" che per ora mostra "No reviews yet" — è lo stato corretto finché non hai recensioni reali.

**Principio**: solo chi ha contattato il professionista TRAMITE il tuo sito (cioè ha compilato il form) può lasciare una recensione. Niente recensioni libere aperte a chiunque — è quello che garantisce l'autenticità e si lega al tuo posizionamento "curato, verificato".

**Come funziona in pratica, finché lo gestisci a mano:**
1. Dopo aver smistato un lead a un professionista, segna da qualche parte (es. un foglio Google Sheets) chi ha fatto la richiesta e quando
2. Dopo 2-3 settimane, manda un'email/messaggio breve chiedendo: "È andato tutto bene? Vuoi lasciare una recensione di 1-2 frasi?"
3. Se risponde, aggiungi manualmente la recensione nel file HTML del professionista

**Come aggiungere una recensione reale nel codice:**

Nel file della pagina professionista, dentro `<div class="reviews-section">`, trovi un blocco HTML commentato (tra `<!--` e `-->`) che fa da esempio. Per attivarlo:
1. Copia il blocco `review-card` (è dentro il commento)
2. Tolto il commento, inserisci il blocco PRIMA del blocco `reviews-empty`
3. Sostituisci testo, numero di stelle (★ per ogni stella, max 5) e dettagli con la recensione reale
4. Se hai più di una recensione, lascia il blocco `reviews-empty` finché non ne hai almeno 1, poi rimuovilo del tutto

Esempio di una recensione attivata:
```html
<div class="review-card">
  <div class="stars">★★★★★</div>
  <p>"Helped me sort out double taxation between the US and Italy in two calls. Clear pricing, no surprises."</p>
  <div class="review-meta"><span class="verified-tick">✓ Verified request</span><span>Tax return · March 2026</span></div>
</div>
```

## Elementi UI aggiunti: favicon, 404, anteprime social, stato vuoto, privacy

**Favicon**: `assets/favicon.svg` — un'icona minimale navy/terracotta, leggibile anche piccola. Quando hai il logo definitivo, puoi rifarla con lo stesso stile geometrico.

**Pagina 404**: `404.html` — Netlify la mostra automaticamente per qualsiasi URL inesistente, nessuna configurazione necessaria.

**Anteprime social (Open Graph)**: ogni pagina ora ha i meta tag `og:title`, `og:description`, `og:image` — quando condividi un link su WhatsApp/LinkedIn, mostrerà un'anteprima curata invece del link nudo.
⚠️ **Da fare tu**: l'immagine OG punta a `assets/og-image.png`, che ancora non esiste. Crea un'immagine 1200x630px (con Canva, ad esempio: logo + "Trusted professionals for expats in Milan" su sfondo navy) e salvala in `assets/og-image.png`.

**Stato vuoto per categorie senza professionisti reali**: quando rimuovi i placeholder da una categoria, sostituisci i blocchi `listing-card` con questo:
```html
<div class="category-empty-state">
  <strong>We're reviewing the first professionals in this category</strong>
  <p>Check back soon — every listing here will be personally vetted before it goes live.</p>
  <a href="for-professionals.html" class="btn btn-ghost">Know someone who should be listed?</a>
</div>
```

**Privacy Policy**: `privacy.html` — testo base GDPR-compliant, linkato nel footer di ogni pagina. Ricorda di sostituire `[INSERT DATE]` con la data reale di pubblicazione, e di aggiornarla se in futuro aggiungi Google Analytics o altri tool che usano cookie.

## Come aggiungere un nuovo professionista

1. Duplica il file `professional-example.html`, rinominalo (es. `professional-nome-azienda.html`)
2. Modifica testo, nome, descrizione, badge, e l'azione del form (sostituendo il Form ID di Formspree se vuoi lead separati)
3. Vai nella pagina categoria corrispondente (es. `category-tax-advisors.html`) e aggiungi un nuovo blocco `listing-card` copiando uno esistente, cambiando il link `href` verso il nuovo file professionista

## Come aggiungere una nuova categoria

1. Duplica `category-tax-advisors.html`, rinominalo (es. `category-immigration.html`)
2. Cambia titolo, testo, e i blocchi `listing-card`
3. In `index.html`, nella sezione `#categories`, il link esiste già per le 4 categorie principali — verifica solo che il nome del file corrisponda

## Come aggiungere una nuova guida

1. Duplica `guide-codice-fiscale.html`, rinominalo
2. Cambia titolo, testo, eyebrow/categoria
3. In `index.html`, nella sezione `#guides`, aggiungi una nuova riga `guide-row` con il link al nuovo file

## Modificare colori, font, stile generale

Tutto è centralizzato in `assets/style.css`, nelle prime righe (`:root`):
```css
--navy: #1B3A5C;
--terracotta: #C9683C;
--ochre: #D4A03C;
```
Cambia questi valori e l'intero sito si aggiorna automaticamente, ovunque.

## Prossimi passi tecnici consigliati

- **Google Search Console**: registra il sito (gratis) per monitorare come Google lo indicizza
- **Google Analytics o Plausible** (quest'ultimo a pagamento ma più privacy-friendly): per capire da dove arriva il traffico
- **Sitemap.xml**: quando avrai più pagine, conviene generarne una (ci sono tool gratuiti online) per aiutare Google a indicizzare tutto
