# Sbirciò · programma pronto da installare

Qui ci sono solo i file già compilati di Sbirciò (il codice sorgente non è pubblico).

## 🆕 Ultima versione: 3.3.1 (10 dicembre 2026)
- 🐞 Una scenetta chiesta dal telefono mentre ne gira un'altra ora si vede subito (prima si sentiva solo la musica).

Nella 3.3, appena prima:
- 🆕 Pannello web nuovo, fatto come un'app, comodo dal telefono.
- 🆕 Ogni scenetta di festa canta la sua canzoncina: Natale, Halloween, Carnevale, San Valentino, Pasqua, Capodanno, compleanno.

👉 Tutte le novità e le correzioni, versione per versione: [CHANGELOG.md](CHANGELOG.md)

- **Installare dal browser**: apri https://alexsus113.github.io/Sbircio-firmware/ con Chrome o Edge su un computer,
  collega la scheda con un cavo USB e premi «Installa Sbirciò».
- **Aggiornamenti**: ogni Sbirciò controlla `version.json` ogni 12 ore. Se c'è una versione nuova lo dice
  (occhi, pannello, Telegram) ma la installa solo quando premi «Installa adesso» nel pannello o scrivi `/aggiorna`.

| File | Cos'è |
|---|---|
| `index.html` | pagina d'installazione (ESP Web Tools) |
| `manifest.json` | elenco dei file da scrivere sulla scheda (ESP32-C3) |
| `version.json` | ultima versione e novità (lo legge Sbirciò per gli aggiornamenti) |
| `CHANGELOG.md` | novità e correzioni di ogni versione |
| `firmware/` | bootloader, tabella delle partizioni, boot_app0 e programma (`sbircio.bin`) |

## Pubblicare una versione nuova
1. Nel progetto, alza `FW_VERSION` in `config.h` e compila.
2. Copia i 4 file `.bin` in `firmware/` (stessi nomi).
3. Aggiorna `version` e `notes` in `version.json` e `version` in `manifest.json`.
4. Aggiungi la versione in cima a `CHANGELOG.md` e aggiorna la sezione «Ultima versione» qui sopra.
5. Commit e push: da quel momento ogni Sbirciò lo vede entro 12 ore (o subito con «Cerca aggiornamenti»).
