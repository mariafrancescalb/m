# Advisory Meeting Dashboard

Dashboard AI-powered per analizzare i testi degli advisory meeting e visualizzare automaticamente temi chiave, drivers, barriere e takeaway.

## Deploy su GitHub Pages (5 minuti)

### 1. Crea il repository
- Vai su [github.com](https://github.com) → **New repository**
- Nome: `advisory-dashboard` (o quello che preferisci)
- Visibilità: **Public** (necessario per GitHub Pages gratuito)
- Clicca **Create repository**

### 2. Carica il file
- Nel repository appena creato, clicca **Add file → Upload files**
- Trascina il file `index.html`
- Clicca **Commit changes**

### 3. Attiva GitHub Pages
- Vai in **Settings → Pages** (menu laterale sinistro)
- In **Source**, seleziona **Deploy from a branch**
- Branch: `main` / Folder: `/ (root)`
- Clicca **Save**

### 4. Il sito è online
Dopo 1-2 minuti, la dashboard sarà disponibile all'indirizzo:
```
https://<tuo-username>.github.io/<nome-repository>/
```

---

## Come usarla

1. Apri la dashboard nel browser
2. Inserisci la tua **API key Anthropic** nel campo in alto a destra (`sk-ant-...`)
   - Ottienila su [console.anthropic.com](https://console.anthropic.com)
3. Incolla il testo del meeting nell'area di input
4. (Opzionale) Dai un nome al meeting
5. Clicca **Analizza →**
6. La dashboard si popola automaticamente
7. Puoi aggiungere più meeting e confrontarli con i tab

## Note
- L'API key non viene salvata da nessuna parte — resta solo nel browser
- Ogni analisi consuma circa 1.000-1.500 token (pochi centesimi)
- Il testo può essere in qualsiasi formato: note, trascrizione, summary, bullet point
