# Pärlmasken

Styr masken med tummen och ät pärlor! Vilken färg kommer sen i mönstret? Gör masken till precis tio. Ät bara det som följer regeln. Mönster, räkna och logik för FK–åk 3.

![Pärlmasken](https://www.skolappar.org/images/254e7a4ec74a6cc42b1499f3bf083663.png)

**Spela:** https://parlmasken.skolappar.org · **På Skolappar:** [skolappar.org/app/parlmasken](https://www.skolappar.org/app/parlmasken) · öppen källkod (MIT)

## Om appen

Ett spel med en mask av färgade pärlor. Barnet styr med en styrspak under vänster tumme (som i Roblox) och spurtar med höger – eller med piltangenterna.

1. Mönster – masken bär mönstret på kroppen, och huvudet frågar vad som kommer sen: blå, blå, röd … blå!
2. Växande mönster – en röd, två röda, tre röda – hur många nu?
3. Räkna till tio – pärlorna har tal. Ät så att masken blir precis 10 (sedan 12 och 15).
4. Regler – ät bara jämna tal, bara tal större än 5, bara udda eller bara 3:ans tabell.
5. Utmaning – sex mönsterfrågor på slutet.

Fel pärla kostar bara masken sin sista pärla – ingenting går förlorat för gott, och masken studsar mjukt mot kanterna. Kotten läser upp instruktionerna (rösten OmniVoice). Lgr22, matematik 1–3: enkla mönster i talföljder och geometriska mönster, och räknesättens användning.

## Läroplanen

Pärlmasken följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 1–3 – Taluppfattning och tals användning:** De fyra räknesättens egenskaper och samband samt användning i olika situationer. (MA.1-3.1.6)
- **Matematik, åk 1–3 – Algebra:** Enkla mönster i talföljder och enkla geometriska mönster samt hur de konstrueras, beskrivs och uttrycks. (MA.1-3.2.3)

## Om Skolappar

Pärlmasken är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Pärlmasken körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Filer

- `index.html` – skärmar och texter
- `style.css` – all stil
- `app.js` – spelstationerna (mönster, växande mönster, räkna till tio, logik, utmaning)
- `core.js` – gemensam motor (spelplan, tumreglage, poäng)
- `ljud/` – rösten: fasta repliker som mp3 (OmniVoice via Shipholms `speak`)
- `kotten/hej.svg`, `icon.svg`, `manifest.webmanifest` – ikoner och PWA

## Röst

Alla repliker är förinspelade mp3 (`ljud/*.mp3`) och spelas med `new Audio()`; ingen
webbläsartalsyntes. Kort attributionsrad i sidfoten, fullständiga licensvillkor i
hopfälld rad ("Licenser"). Saknas en fil spelas inget – texten visas ändå.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).
