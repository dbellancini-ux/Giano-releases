# Giano: release

Qui ci sono solo le versioni installabili di Giano, un programma personale per Windows con cui l'autore e due amici
giocano a mano sui round Up/Down di Jupiter. Non è un prodotto pubblico.

## Installare

1. Scarica `Giano-Setup-<versione>.exe` dall'[ultima release](../../releases/latest).
2. Aprilo. Windows SmartScreen avvisa perché il programma non ha un certificato di firma: «Ulteriori informazioni ›
   Esegui comunque».
3. Accetta le condizioni d'uso e installa: niente permessi di amministratore, va in
   `%LOCALAPPDATA%\Programs\Giano`.

Giano si apre nel browser; la sua icona sta vicino all'orologio. Si aggiorna da solo.

## Aggiornamenti

Ogni release ha tre allegati: l'installer, `latest.json` (versione, indirizzo, SHA-256, dimensione, note) e
`latest.json.sig`, la firma Ed25519 di `latest.json`. Giano scarica un aggiornamento solo se la firma corrisponde alla
chiave pubblica che porta con sé e se l'installer ha la dimensione e lo SHA-256 indicati.
