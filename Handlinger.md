**Handlinger/Run feature action - sådan laver du links på lag**


**Indhold:** I denne guide vil du lære at opsætte og bruge forskellige handlinger/run feature actions på lagene. Handlingerne linker til div. eksterne søgninger på nettet, som f.eks. ejendomsvurderinger hos SKAT eller direkte links til geokoderen.

1. Opsætning
2. Sådan virker en handling
3. Eksempler på handlinger

## 1. Opsætning
**a.** Dobbelt klik på det lag du gerne vil opsætte en handling for og vælg ’Handling’.
![](https://github.com/KarenFrederiksen/QGIS-vejledninger/blob/images/1.PNG)

**b.** Under ’Handlingsegenskaber’ sættes Type til ’Åbn’.
![](https://github.com/KarenFrederiksen/QGIS-vejledninger/blob/images/2.png)

**c.** Under ’Navn’ skriver du en signende navn for handlingen, f.eks. ’Tjek bygning på bbr.kommune.dk’.
![](https://github.com/KarenFrederiksen/QGIS-vejledninger/blob/images/3.png)

**d.** I boksen under ’Handling’ skrives https://bbr-kommune.dk/web/Ejendomme/Bygning.aspx?id= Vælg derefter BygningID i rullegardinet og klik på ’Indsæt felt’ ude til højre:
![](https://github.com/KarenFrederiksen/QGIS-vejledninger/blob/images/4.png)

**e.** Programmet har nu indsat [% BygningsID %] i handlingen. Nu skal handlingen tilføjes laget (gemmes) dette gøres ved at klikke på ’Tilføj til handlingsliste’.
![](https://github.com/KarenFrederiksen/QGIS-vejledninger/blob/images/5.png)

**f.** Sådan ser det ud når handlingen er gemt. Klik ’OK’.
![](https://github.com/KarenFrederiksen/QGIS-vejledninger/blob/images/6.png)

## 2. Sådan virker en handling
**a.** Vælg laget med handlingen i ’Layers Panel’.
![](https://github.com/KarenFrederiksen/QGIS-vejledninger/blob/images/7.png) 
**b.** Vælg ikonet for ’Kør objekt handling’ i attribut værktøjslinjen. Klik evt. på den lille pil ved siden af ikonet, hvis der er flere handlinger tilknyttet laget.
https://github.com/KarenFrederiksen/QGIS-vejledninger/blob/images/8.png 
**c.** Klik på et af lagets objekter i kortet og resultatet af handlingen/søgningen åbnes i din standart browser.

## 3. Eksempler på handlinger
Herunder findes de handlinger vi har opsat i Jammerbugt Kommune, jeg har markeret med _kursiv_ hvor handlingerne skal tilpasses i andre kommuner efter lagets datamodel eller kommunenavn/kode.
Vi har opsat følgende handlinger (hvis du sidder med flere gode løsninger, så modtager vi dem meget gerne):

_På Jordstykke-laget er der linket til:_
Søg på grund på BBR.kommune.dk

`https://bbr-kommune.dk/web/Ejendomme/Grund.aspx?id=[% "Grund_ID" %]`

Søg på vurdering.skat.dk

`http://www.vurdering.skat.dk/borger/ejendomsvurdering/Vis.do?[%'KMNR=849'%][%'&EJDNR='%][% "Ejendomsnummer" %] [%'&&sideNavn=vejnvurd'%]`

Søg på mingrund.dk

http://www.mingrund.dk/scripts/matrikel.asp?matrnr=[% "matrikelnummer" %][%'&ejlnr='%][% "landsejerlavskode" %]

Tjek bygninger på geokoderen.dk

`https://www.geokoderen.dk/#grundid=[% "Grund_ID" %][%'kommune=849'%]`

_På bygningslaget er der linket til:_

Tjek bygning på bbr.kommune.dk
`https://bbr-kommune.dk/web/Ejendomme/Bygning.aspx?id=[% "Bygning_ID" %]`
