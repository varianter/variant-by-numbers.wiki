Welcome to the variant-by-numbers wiki!


## Overordnet:

Lage et aggregert datasett med greit API som kan være tilgjengelig for alle å bygge applikasjoner videre på.

Oppdatert månedlig

Utlede ideer til dataprodukter vi kan lage. Kan vi forecaste noe om tiden som kommer?

**MVP 10. oktober -> Harvestdata ingested and cleaned fra alle 3 byer.**

### Kildesystemer

1. Harvest (Pri 1)
 - for 3 byer
2. Bemanning
 - Ansattliste
 - Ferie
 - Bemannet salg
3. Unieconomy
 - Ansiennitet
 - Resultat
 - Kostnader

## Begreper

### Faktureringsgrad

Faktureringsgrad, FG

FG er hvilken andel av tiden vi har til disposisjon som timeføres på fakturerbare oppdrag og bistand. 
Faktureringsgrad er noe hver enkelt konsulent påvirker og hver enkelts største mulighet til å bidra til at Variant skal gjøre det godt økonomisk. I motsetning til OT (se lenger ned) som hver enkelt konsulent ikke så lett kan påvirke.

* Arbeidstimer tilgjengelig (ATT) = Arbeidsdager per måned * 7.5 * Antall ansatte
* Fakturerbar tid (FTG) = ATT - FER1001 - VAR1001 - SYK1001 - VEL1001. 
* Timeført tid  = Timer ført i Harvest (Alle timer)
* Fakturert tid (FT) = Time ført i Harvest som er fakturert kunde. 

FG = FT/FTG %
FG2 = Fakturert / Timeført tid. Denne viser totalt brukt tid på kunde sammenlignet med all tilgjengelig tid.

### Oppnådd timepris, OT

I Harvest er det oppført hva hver timeføring som er fakturerbar er fakturert for.

Oppnådd timepris er Beløp fakturert dividert på fakturerbart timetall
Timepris er markedsstyrt og hva Variant kan oppnå i markedet. Vanskelig å påvirke for hver enkelt konsulent men sier noe om hvor godt vi lykkes i markedet.

OT = Fakturert / FT

### Leveringsgrad

Leveringsgrad, LG er andelen timer vi har levert til kunde (fakturert) i forhold til antall timer vi har solgt (lagt inn i bemanning).
Leveringsgrad vil kunne gå ned ved mye interntimebruk, eller vi er dårlige til å bemanne/planlegge.
Bemannet tid hentes fra bemanningssystemet. Det er ikke korrelasjonsid mellom prosjekter eller kunder i bemanning og Harvest, men vi kan se på totalt bemannet per by og sammenligne med timer i harvest per by.

Om leveringsgrad er lav vil prognoser for Variant bli av dårlig kvalitet, og vi får dårlig styringsgrunnlag. 

LG = FT / Bemannet tid

### Sykefravær

Tid ført på SYK1001 er langtidssykefravær. Deler refunderes av NAV
Tid ført på SYK1000 er korttids sykefravær.
Sykefravær timer = Tid totalt sykefravær, SYK1000 + SYK 1001
Sykefravær = Sykefravær timer / ATT

Når man ser egen statistikk for sykefravær har det stor verdi å se andel korttids og andel langtids sykefravær over tid.

### Resultatforutsetninger

I Variant er kostnadene omtrent faste. Fast lønn, pensjon, husleie og forsikring, og så er det variabel bonus.
Inntektene varierer med antall arbeidsdager i hver måned.
Så Resultatforutsetninger er antall arbeidsdager i en måned. Forventninger til resultat og resultatgrad ses opp mot forutsetninger.
For desember trekkes det fra Variantfri i jula, og i juli trekkes det fra 3 uker fellesferie.
Om man vil ha en enda mer presis beregning (tviler på det) kan man hente ferieplan og variantdager fra bemanning.
Resultatforutsetninger er viktige både for måned og kvartal, og kan være interessante også på årsnivå.

## Dimensjoner

Tid: Alle indikatorer ønskes vist per

1. Måned
2. Kvartal
3. År

Geografi

* Samlet
* Per by

## Presentasjon

Man vil se tall for en måned/kvartal sammenlignet med de andre samme år (bortover), og samme måned/kvartal tidligere år (oppover)

    Norge:
    FG    jan  feb
    2021  90%  80%
    2022  89%  

    Oslo:
    FG    jan  feb
    2021  92%  81%
    2022  88%
