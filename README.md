# ESP32 laboratórium

Praktický sprievodca a simulátor pre dosku **ESP32-S3 DevKitC-1** v slovenčine: 32 úloh so simulátormi v prehliadači, 3D doska, zapojenie pinov a firmvér vysvetlený riadok po riadku. Netreba dosku, účet ani inštaláciu.

### ▶ [Spustiť laboratórium](https://vratislavr.github.io/esp32-simulator/?lang=sk)

## Čo je preložené

| Časť | Slovenčina |
|---|---|
| Celé rozhranie, nastavenia, čítačka kódu, stránky o čipe (ovládanie) | áno |
| Úvod (00 – 02), Displej (03, 03b), Wi-Fi (W1 – W3), RFID a NFC (R1 – R8), Zvuk (S1 – S8): lekcie aj simulátory | áno |
| Bluetooth LE: lekcie aj simulátory | zatiaľ po anglicky |
| Slovník C++, texty prehliadok kódu, opisy blokov čipu | zatiaľ po anglicky |

Čo nie je preložené, zobrazí sa automaticky po anglicky. Kód, príkazy a výpisy z dosky ostávajú po anglicky zámerne, rovnako ako na skutočnej doske.

Simulátory ukazujú správanie hotových programov z úloh. Vlastný kód sa v nich spustiť nedá, na to slúži [ESP32 DSP simulátor](https://github.com/VratislavR/esp32-dsp-simulator).

## Úprava prekladu

Texty sú v `src/locales/sk/`, pravidlá v [docs/I18N.md](docs/I18N.md). Súbor môže byť neúplný. Kontrolu spustí `pnpm test`.

## Vývoj

Treba Node 24.14+ a pnpm 11. Čítačka kódu berie firmvér zo susedného priečinka:

```sh
git clone https://github.com/agharsallah/esp-labs.git
git clone https://github.com/VratislavR/esp32-simulator.git
cd esp32-simulator
pnpm install
pnpm dev
```

Každá zmena vo vetve `main` sa po úspešných testoch zverejní cez GitHub Pages (`.github/workflows/pages.yml`).

## Pôvod a licencia

Slovenská verzia projektu [esp-labs-web](https://github.com/agharsallah/esp-labs-web) (commit `f645045`), autor **Abderrahmen Gharsallah**, licencia [MIT](LICENSE). Firmvér úloh je z [esp-labs](https://github.com/agharsallah/esp-labs), tiež MIT.

Oproti pôvodnému projektu pribudla slovenčina a zverejnenie na GitHub Pages. Vynechaná je kópia dokumentácie Espressif, preto odkazy na datasheet vedú na oficiálne PDF.

Neoficiálny projekt, nie je spojený s firmou Espressif. Vždy platí to, čo je vytlačené na tvojej doske.
