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
 
**b.** Vælg ikonet for ’Kør objekt handling’ i attribut værktøjslinjen. Klik evt. på den lille pil ved siden af ikonet, hvis der er flere handlinger tilknyttet laget.
 
c. Klik på et af lagets objekter i kortet og resultatet af handlingen/søgningen åbnes i din standart browser.

## 3. Eksempler på handlinger
