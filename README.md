# Screenshot Censurato

Apri `index.html` in Chromium, Chrome, Edge, Firefox o Safari. Non serve un server, né un account. L'app non effettua richieste di rete e non scrive sull'immagine originale.

1. Premi **Prova un esempio**, oppure apri, incolla o trascina un'immagine PNG, JPEG o WebP.
2. Traccia un rettangolo nero sui dati da coprire. Da tastiera, apri **Aggiungi un'area da tastiera** e inserisci le coordinate e le dimensioni originali.
3. Usa **Annulla** se necessario, poi **Scarica PNG**. Controlla il file esportato prima di condividerlo.

Il download ricostruisce l'immagine a risoluzione originale, con rettangoli neri opachi incorporati nei pixel. Non trasporta livelli, testo OCR, né metadati originali. Se l'originale è trasparente, lo sfondo diventa bianco. Limiti: 25 MB e 25 megapixel per immagine; copertura manuale, senza riconoscimento automatico. Gli stati rimangono in memoria solo durante la sessione. Incollare dipende dal supporto del browser e dalla tastiera; usa **Apri immagine** in alternativa.

## Test

`node smoke.cjs` usa il pacchetto Node `playwright` e un Chromium installato; per un percorso personalizzato imposta `CHROMIUM_PATH`. Non servono dati reali: l'esempio incorporato e le immagini dei test sono sintetici. Il test usa l'app a partire dal file HTML, senza rete.
