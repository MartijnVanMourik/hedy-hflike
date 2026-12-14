# Programmeren met Hedy – HFlike

Een uitlegsite bij de HFlike *Programmeren*: een keuzemodule waarin tweedeklassers kennismaken met programmeren en Informatica. De leerlingen programmeren in [Hedy](https://hedy.org), een programmeertaal die stap voor stap opbouwt naar Python.

De site staat online via GitHub Pages (zie de link bij *About*).

## Wat staat er op de site?

- **Start**: een routekaart met de 16 levels van Hedy, hoe een les werkt en wat je doet als je vastloopt.
- **Levels 1 t/m 16**: per level een korte uitleg, voorbeeldcode, veelgemaakte fouten en de avonturen in Hedy.
- **Doe het na**: per level een live-codingdemo in stappen, met denkvragen voor de klas. De knop *Groot* maakt de tekst geschikt voor het digibord.
- **Routekaart**: per les de levels met ★ kern, ★★ plus en ★★★ uitdaging, om af te vinken.
- **Eindproject**: ideekaart, minimale eisen en ideeën per level. Er is geen cijfer; het project wordt gepresenteerd in een Hedy-expo.
- **Voor de docent**: lesplan per blokuur, de inrichting van de Hedy-klas per level en tips voor differentiatie.

## itslearning

`itslearning.html` is een korte startpagina voor de ELO, met links naar Hedy en de uitlegsite en een overzicht van de lessen. Hij is los te openen en in itslearning in te sluiten.

## Opzet van de module

- 8 blokuren van 100 minuten (bij 7 lessen worden les 7 en 8 samengevoegd)
- Iedereen haalt minimaal level 9; snelle leerlingen gaan door in de Expert-levels 13 t/m 16
- De laatste twee lessen zijn voor het eindproject en de expo

## Techniek

- Eén bestand: `index.html`, zonder build-stap
- Lettertypes via Google Fonts
- Afvinken op de routekaart wordt bewaard in de browser (localStorage), dus alleen op die computer
- Alle inhoud (levels, voorbeeldcode, lessen) staat als data in het script, in `const DATA`. Aanpassen kan dus zonder de opmaak te wijzigen.
- De voorbeeldcode is per level gecontroleerd met de Hedy-transpiler en volgt de indeling in 16 levels (versie december 2026)

## Over Hedy

Hedy is een gratis, open source programmeertaal van Felienne Hermans en het Hedy-team: [hedy.org](https://hedy.org). Deze site is onafhankelijk lesmateriaal en geen onderdeel van Hedy.
