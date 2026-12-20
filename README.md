# Boodschappen — Mitchel & Romy

Persoonlijke boodschappen-app: weekmenu, automatisch gesplitste lijst
(Vomar vs Picnic op prijs), Vomar-looproute, standaardproducten en
live samen delen.

Live: https://greydex1999.github.io/boodschappen/

## Zo werkt het

- **Weekmenu**: elke dag koken, met jullie ritme (maandag Mitchel
  alleen/XXL, dinsdag max 20 min, woensdag 10 min, donderdag keuze,
  vrijdag normaal, weekend max 20 min en 1x niet thuis kan aan).
  Gerechten hebben een afwas-score (geen vaatwasser) en groentezakken
  worden over twee dagen verdeeld tegen weggooien.
- **Lijst**: automatisch gesplitst. Goedkoopste winkel wint;
  Vomar-standaard is kipfilet, kaas, salami, brood, groente, melk en
  Optimel, de rest gaat standaard naar Picnic. De Vomar-lijst staat
  op looproute door de winkel.
- **Prijzen**: Vomar-prijzen vul je zelf in. Picnic-prijzen haalt Dex
  later automatisch op en zet ze in de database, met de datum van
  controle erbij. Er staan geen inloggegevens in deze app of repo.
- **Standaardproducten** met ritme en "bijna op"-knop, plus
  koelkast-voorraad die van de lijst af gaat.

Zonder database werkt alles lokaal op één toestel (localStorage).

## Live samen delen via Firebase (eenmalig, ±10 minuten)

1. Ga naar console.firebase.google.com en log in met je Google-account.
2. **Project toevoegen**, naam bijv. `boodschappen-mr`, Analytics mag uit.
3. Links: **Bouwen → Firestore Database → Database maken**, kies
   **Productiemodus** en regio `eur3 (europe-west)`.
4. Links: **Bouwen → Authentication → Aan de slag → Inlogmethode →
   Anoniem** aanzetten.
5. Firestore → tabblad **Regels**: plak onderstaande regels en klik
   **Publiceren**.
6. Tandwiel → **Projectinstellingen** → onderaan bij "Je apps" klik
   **</> Web**, registreer de app en kopieer het `firebaseConfig`-blok.
7. Open de app → **Meer → Live samen delen**, plak de config, kies
   samen een geheime huishoudcode van minstens 12 tekens en klik
   **Koppelen**. Romy doet alleen deze stap op haar telefoon, met
   dezelfde config en code.

Firestore-regels:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /households/{code} {
      allow read, write: if request.auth != null
        && code.size() >= 12;
    }
  }
}
```

De huishoudcode werkt als wachtwoord: deel hem alleen met elkaar en
zet hem nooit in deze repo.

## Op het beginscherm zetten

Open de live link in Safari → Deel-icoon → **Zet op beginscherm** →
**Voeg toe**. Open de app daarna altijd via dat icoon.
