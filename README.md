# Boodschappen — Mitchel & Romy

Persoonlijke boodschappen-app: weekmenu, automatisch gesplitste lijst
(Vomar vs Picnic op prijs), Vomar-looproute, standaardproducten en
live samen delen.

Live: https://greydex1999.github.io/boodschappen/

## Versie 3 (20 december 2026)

Vormgeving in de stijl van een moderne supermarkt-app (eigen
implementatie): grote productkaarten met icoon, naam en prijs,
"Opnieuw bestellen" bovenaan het Week-scherm (één tik = op de
lijst), weekmenu als grote dagkaarten en onderin een mandje met
het Picnic-totaal en de €45-voortgang altijd zichtbaar. Zodra Dex
echte Picnic-prijzen en -foto's in `picnicPrices` zet
(`{price, checkedAt, imageUrl}`), toont de kaart automatisch de
echte foto en prijs in plaats van het icoon en de richtprijs.

## Zo werkt het

- **Weekmenu**: elke dag koken, met jullie ritme (maandag Mitchel
  alleen/XXL, dinsdag max 20 min, woensdag 10 min, donderdag keuze,
  vrijdag normaal, weekend max 20 min en 1x niet thuis kan aan).
  Gerechten hebben een afwas-score (geen vaatwasser) en groentezakken
  worden over twee dagen verdeeld tegen weggooien.
- **Lijst**: automatisch gesplitst, zonder prijzen in te vullen.
  Vaste Vomar-producten zijn kipfilet, kaas, salami, brood, groente,
  melk en Optimel (plus de categorieën groente/brood/vleeswaren/
  zuivel), de rest gaat standaard naar Picnic. Met één tik op
  "→ Vomar" of "→ Picnic" stuur je een product voortaan naar de
  andere winkel; de app onthoudt dat. De Vomar-lijst staat op
  looproute door de winkel.
- **Picnic-minimum €45**: de app telt de Picnic-lijst op. Onder
  €45 waarschuwt hij met het tekort en stelt hij houdbare
  aanvullingen voor (wasmiddel, wc-papier, koffie, ...), of je
  kiest "Deze week alles bij Vomar". Boven €45 staat er een groen
  vinkje. Zolang Dex de echte Picnic-prijzen nog niet heeft
  opgehaald, rekent de app met richtprijzen en markeert het totaal
  als schatting (±). Echte prijzen komen later automatisch via Dex
  in de database (`picnicPrices` met prijs + controledatum). Er
  staan geen inloggegevens in deze app of repo.
- **Standaardproducten** met ritme en "bijna op"-knop, plus
  koelkast-voorraad die van de lijst af gaat.

Zonder database werkt alles lokaal op één toestel (localStorage).

## Live samen delen (Firebase staat al klaar)

Het Firebase-project (`boodschappen-mr`, Firestore + anonieme auth) is
al opgezet en de publieke web-config staat standaard in de app. Jullie
hoeven alleen nog een geheime huishoudcode te kiezen:

1. Mitchel: open de app → **Meer → Live samen delen**, kies samen een
   geheime huishoudcode van minstens 12 tekens en tik op
   **Koppelen en live delen**.
2. Romy: open de app op haar telefoon → **Meer → Live samen delen**,
   vul **precies dezelfde code** in en tik op **Koppelen en live
   delen**. Daarna zien jullie dezelfde lijst en vinken jullie live af.

⚠️ De huishoudcode is het wachtwoord van jullie gedeelde lijst: deel
hem alleen met elkaar, zet hem nooit in deze repo en stuur hem niet
door naar anderen. De firebaseConfig in de app is publieke
web-configuratie, geen geheim; de beveiliging zit in de
Firestore-regels (alleen ingelogd, code van minstens 12 tekens) en in
de geheimhouding van de code.

Wie een eigen Firebase-project wil gebruiken, kan onder
"Geavanceerd" in de app een eigen firebaseConfig plakken.

## Op het beginscherm zetten

Open de live link in Safari → Deel-icoon → **Zet op beginscherm** →
**Voeg toe**. Open de app daarna altijd via dat icoon.
