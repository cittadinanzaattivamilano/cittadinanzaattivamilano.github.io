# CAMI — Cittadinanza Attiva Milano

Sito di presentazione di CAMI, l'app civica per segnalare la sosta irregolare a Milano.

Sito statico: `index.html`, `assets/style.css`, i font in `assets/fonts/` e le schermate in `assets/img/`. Non serve nessun build.

## Pubblicarlo con GitHub Pages

1. Carica il contenuto di questa cartella nella radice di un repository.
2. In **Settings › Pages** scegli **Deploy from a branch**, branch `main`, cartella `/ (root)`.
3. Dopo un minuto il sito è su `https://<utente>.github.io/<repository>/`.

## Dominio camimilano.it

Il file `CNAME` dice a GitHub Pages di servire il sito su `www.camimilano.it`; chi apre `camimilano.it` viene reindirizzato lì.

1. In **Settings › Pages › Custom domain** scrivi `www.camimilano.it` e salva.
2. Dal pannello DNS del registrar di camimilano.it crea quattro record **A** per il dominio principale (`@`):
   `185.199.108.153` · `185.199.109.153` · `185.199.110.153` · `185.199.111.153`
3. Crea un record **CNAME** per `www` che punta a `<utente>.github.io`.
4. Quando GitHub ha verificato il dominio, spunta **Enforce HTTPS**. La propagazione dei DNS può richiedere fino a 24 ore.

## Font

I font in `assets/fonts` sono i caratteri del marchio CAMI, con licenza di CAMI che copre l'uso web. Non riutilizzarli fuori dai materiali di CAMI.
