# Technisch ontwerp
Welkom bij ons technisch ontwerp. In dit document word alle technische aspecten en afspraken beschreven voor dit project.

## Project beschrijving
Biblio is een terminal- en backoffice-applicatie speciaal ontwikkeld voor bibliotheken. Deze geavanceerde software automatiseert het proces van het uitlenen, verlengen en reserveren van items, evenals het afhandelen van boetes. Medewerkers hebben de mogelijkheid om efficiënt alle bibliotheekitems te beheren vanuit de backoffice.

## Ontwikkel omgeving
### IDE
- JetBrains PHPStorm - >=2023.2.3
- Visual Studios Code - Stable Build
### Database
- MySQL 10.4+
### Language
- PHP (BackEnd)
- JavaScript (FrontEnd)
### Framework(s)
- Laravel V10 (BackEnd)
- InertiaJS >=V0.6.11 (Adapter)
- VueJS V3 (FrontEnd)
### Module Managers
- Composer (PHP)
- NodeJS (JS)
### Deployment
- Docker
- NGINX of Apache2
- Supervisor (Laravel Queues)

## Project Componenten
### Security
- laravel-permissions

### Service
- laravel-settings
- vite-vuejs-plugin

### Data
- MariaDB
- PHPMyAdmin

## ERD

Zie [ERD V1.1](https://github.com/DanericNetwork/Biblio-App/blob/dev/docs/ERD_V-1_1.svg)

### User
Voor de user slaan we niet gek veel data op. Alleen de NAW gegevens want meer data hebben wij ook niet nodig van de klant.
### Library Pass
De library pass word gekoppeld aan een user. Hierin staat de barcode waarmee de gebruiker zichzelf kan indentificeren bij de terminal. Ook is er een actieve boolean die wordt bijgewerkt, ofwel handmatig door de medewerker, ofwel via automatische taken, bijvoorbeeld als de gebruiker een boete niet binnen een bepaalde tijd heeft betaald.
### Items
Items heeft heel veel tables. Deze vat ik dus ook samen onder een kopje. 

Items hebben we geprobeerd zo generiek mogelijk te maken. Dit om te voorkomen dat we een table moeten aanmaken voor boeken, films, dvd's etc etc. De basis van een item bestaat uit,

- Naam
- Beschrijving
- Category
- Leeftijd classificatie
- Leentijd
### Verleningen (Grants)
Verleningen zijn een collectie van alle verleende items. Elke item heeft 1 verlening met een terugbreng datum. 

### Reserveringen
Reseveringen om items te reserveren. Waneer er een actieve reservering bestaat wat gelinkt is aan een item dan kan dat item niet meer geleend worden en word de klant gevraagd om het boek in een reseverings gleuf te stoppen.

### Boetes
Boetes zijn zoals de naam het zegt. Boetes. In onze database is een boete een simpele record die een boete vastlegd en koppeld aan een verlening. De verlening koppelt de boete dan weer aan een user. In de boete record staat niet hoeveel er betaald is. Maar wel hoeveel er betaald moet worden.

### Betaling transacties
Transacties zijn betalingen die zijn voldaan door een gebruiker. Alle transacties samen vormt het aantal wat betaald is aan een boete. Zo kan je 2 transacties hebben waarvan 1 1,50 is betaald en de ander 34,50 euro wat samen 36,00 maakt.

## Code stijl
### Functies
- Gebruik beschrijvende namen
- Kies namen die duidelijk het doel van de functie overbrengen.
- Gebruik camelCase-notatie
- Vermijd generieke namen zoals `foo()` of `bar()`.
- Gebruik de `{}` pas op de lijn onder de functie naam.
```
functie calculateTotal()
{...}
functie GetUserData()
{...}
````
### Bestanden
- Gebruik betekenisvolle namen
- Vermijd generieke namen zoals temp.txt of newfile.js.
- Gebruik kleine letters
- Gebruik kebab-case-notatie

### Commentaar
- Gebruik altijd een spatie na de comment symbool
```
// Goed
## Goed

// Fout
##Fout
```
- Geen onzin commentaar.
- Alleen comentaar toevoegen als de code niet duidelijk kan zijn voor een andere developer.
- Alleen engelse commentaar.
- Geen TODO(S) pushen naar dev

## Code
- Alleen `let` gebruiken als je de variable later ook echt aanpast.
- Gebruik niet Laravel's `DB::xxx()` eloquent builder. Gebruikt ipv. de model eloquent user: `User::xxx()`
- Geen teveel whitespace. Hou het netjes bij 1~2 lijn(en) (Liefst 1).
- Gebruik geen timer als alternatief voor async functies.
- Als je if statement uitgebreid word met meerdere else if, zet je deze statement om naar een switch statement mocht dit van toepassing zijn.
```php
// fout
$category = $item->item_category;

if ($category === Category::Book) {
  ...
} else if ($category === Category::Movie) {
  ...
} else if (...)

// goed
$category = $item->item_category;

switch($category) {
  case Category::Book:
    ...
  case Category::Movie:
    ...
}
```
- Houd de API responses algemeen.
```json
// voorbeeld
{
    "data": {},
    "message": "Lorem Ipsum",
    "code": 200
}
```
- Als je een API Endpoint toevoegt voeg je die voor je pushed ook toe aan de Postman collectie met de juiste documentatie
- Als je code pushed zorg je er ook voor dat in de PR de juiste documentatie aanwezig is.