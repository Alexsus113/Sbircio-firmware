# Sbirciò · programma pronto da installare

Qui ci sono solo i file già compilati di Sbirciò (il codice sorgente non è pubblico).

- **Installare dal browser**: apri https://alexsus113.github.io/Sbircio-firmware/ con Chrome o Edge su un computer,
  collega la scheda con un cavo USB e premi «Installa Sbirciò».
- **Aggiornamenti**: ogni Sbirciò controlla `version.json` ogni 12 ore. Se c'è una versione nuova lo dice
  (occhi, pannello, Telegram) ma la installa solo quando premi «Installa adesso» nel pannello o scrivi `/aggiorna`.

| File | Cos'è |
|---|---|
| `index.html` | pagina d'installazione (ESP Web Tools) |
| `manifest.json` | elenco dei file da scrivere sulla scheda (ESP32-C3) |
| `version.json` | ultima versione e novità (lo legge Sbirciò per gli aggiornamenti) |
| `firmware/` | bootloader, tabella delle partizioni, boot_app0 e programma (`sbircio.bin`) |

## Pubblicare una versione nuova
1. Nel progetto, alza `FW_VERSION` in `config.h` e compila.
2. Copia i 4 file `.bin` in `firmware/` (stessi nomi).
3. Aggiorna `version` e `notes` in `version.json` e `version` in `manifest.json`.
4. Commit e push: da quel momento ogni Sbirciò lo vede entro 12 ore (o subito con «Cerca aggiornamenti»).
