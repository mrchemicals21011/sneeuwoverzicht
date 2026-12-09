# Sneeuwoverzicht – Peters Wintersport

Maak in één minuut een Facebook- of Instagrampost met de actuele sneeuw in de skigebieden, draai een sneeuwbord op het scherm in de winkel en toon live sneeuwhoogtes op de website.

![Weekupdate](mockups/weekupdate-vierkant.png)

## Zo maak je een post

1. Open de tool (link: zie hieronder bij "Online zetten").
2. **Stap 1:** klik de skigebieden aan die je wilt laten zien (4 tot 8 werkt het best).
3. **Stap 2:** kies het soort post:
   - **Dagupdate**: sneeuwhoogte nu, verse sneeuw van de laatste 48 uur en de verwachting voor de komende week
   - **Weekupdate**: wat er de afgelopen 7 dagen viel, plus de "sneeuwkoning" van de week
   - **Maandupdate**: hetzelfde over de afgelopen 30 dagen
   - **Poederalarm**: gebieden gesorteerd op de meeste sneeuw die eraan komt
   - **Eén gebied uitgelicht**: groot sneeuwcijfer en een grafiek per dag
   Kies daarna het formaat: **Vierkant** (Facebook en Instagram), **Staand** (Instagram), **Story** of **Liggend** (scherm).
4. Vul eventueel een **actie** in ("Deze week ski's slijpen + waxen voor € 35") en iets om naar **af te tellen** (bijvoorbeeld de krokusvakantie met de datum).
5. Klik op **Afbeelding downloaden**. Het plaatje staat dan in je map Downloads.
6. Klik op **Posttekst kopiëren** en plak die in Facebook of Instagram, samen met het plaatje.

De tool onthoudt je keuzes op deze computer, dus de volgende keer staat alles al klaar.

### Tip voor een vast ritme
- Donderdag: **weekupdate** (vlak voor het vertrekweekend)
- Begin van de maand: **maandupdate**
- Valt er meer dan 30 cm in een gebied: **poederalarm**
- In Meta Business Suite kun je posts vooruit inplannen.

## Officiële cijfers (stap 3)
De sneeuwhoogte komt uit een weermodel en is dus een schatting. Daarom staat er een ≈ voor. Wil je de officiële cijfers van het skigebied of het aantal open liften laten zien, neem die dan over van de site van het gebied of van bergfex. Zodra je iets invult, verdwijnt de ≈.

## Winkelscherm
Klik op **Winkelscherm starten**. Het scherm laat om de 12 seconden iets anders zien: het overzicht, elk gebied apart en, als er een webcam is ingesteld, de live webcam met de sneeuwcijfers erbij. De gegevens verversen zich elk uur vanzelf. Stoppen gaat met **Esc**.

Webcams staan al klaar voor Sölden, Kitzbühel, Mayrhofen, St. Anton en Hochzillertal (via foto-webcam.eu). Voor andere gebieden plak je in stap 3 een link naar een webcamfoto (.jpg). Vraag de eigenaar van de webcam even of je de beelden in de winkel mag tonen.

## Website-widget
Plak dit één keer in een blok **Aangepaste HTML** in WordPress:

```html
<iframe src="https://mrchemicals21011.github.io/sneeuwoverzicht/widget.html"
        style="width:100%;height:520px;border:0" loading="lazy"
        title="Sneeuwhoogtes"></iframe>
```

Wil je andere gebieden laten zien, zet dan achter de link `?gebieden=` met de namen, zoals `widget.html?gebieden=ischgl,solden,zermatt`. Je kunt ook de lijst `STANDAARD` bovenin `widget.html` aanpassen; de website verandert dan vanzelf mee.

Namen die je kunt gebruiken: ischgl, solden, saalbach, zillertal, mayrhofen, hintertux, obergurgl, serfaus, stanton, kitzbuehel, kaprun, skiwelt, flachau, schladming, obertauern, stubai, gastein, montafon, alpbach, hochzillertal, zugspitzarena, nassfeld, valthorens, tignes, deuxalpes, alpedhuez, laplagne, lesarcs, avoriaz, chamonix, valgardena, altabadia, kronplatz, livigno, campiglio, cervinia, zermatt, saasfee, verbier, laax, davos, stmoritz, winterberg, garmisch, grandvalira, trysil, are, spindl, kranjska.

## Online zetten (eenmalig)
1. Zet deze repository op openbaar: **Settings → General → Danger Zone → Change visibility → Public**.
2. Ga naar **Settings → Pages**, kies bij *Branch* `main` en map `/ (root)` en klik op **Save**.
3. Na een minuut staat de tool op https://mrchemicals21011.github.io/sneeuwoverzicht/ en de widget op https://mrchemicals21011.github.io/sneeuwoverzicht/widget.html

Zet de eerste link als bladwijzer op de computer van de winkel.

## Bronnen en voorwaarden
- Weerdata: [Open-Meteo.com](https://open-meteo.com/) (CC BY 4.0). De gratis versie is bedoeld voor niet-commercieel gebruik; voor zakelijk gebruik heeft Open-Meteo een betaald abonnement.
- Webcambeelden zijn van hun eigenaars.
