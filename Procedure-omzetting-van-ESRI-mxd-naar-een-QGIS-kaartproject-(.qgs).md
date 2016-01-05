Procedure omzetting van ESRI mxd naar een QGIS kaartproject (.qgs)
====
*Aan de hand van de Bodemkaart van DOV.* 

**Bron bodemkaart:** https://www.milieuinfo.be/dms/d/a/workspace/SpacesStore/26cc5794-d671-489b-a760-bd4d812c10aa/20141212_Bodemkaart_download.zip 

Stap 1: automatische conversie vande basislayout
----
Download en unzip: https://github.com/milieuinfo/arcgis2qgs/archive/master.zip, hierin je een arcgistool die een gedeeltelijke omzetting van mxd naar qgs kan uitvoeren. Je vindt deze terug als je browset naar de locatie waar je deze folder geünzipt hebt.
<img src="https://drive.google.com/uc?export=view&id=0ByIM86seCj_TU0ZNWjltQldUanc" style="width: 400px;" />

Resulterende QGS-file: Grondkleur, lijngrootte en outline overgenomen, icoon en bijzondere symbologie niet. 
<img src="https://drive.google.com/uc?export=view&id=0ByIM86seCj_TZWN1ZERiYzhfSDg" style="width: 400px;" />
 
Stap 2: Manuele aanpassing van de ontbrekende layout
---- 
De toolbox neemt niet alle mogelijke symbolen en visualisaties over, dat is vaak te complex. Alle ondersteunde lagen worden wel toegevoegd. Je kunt manueel de layout verder aanpassen. Van de meeste layout elementen in Arcgis bestaat in QGIS een equivalent. (meer info: http://docs.qgis.org/testing/en/docs/user_manual/working_with_vector/style_library.html )

Om de layout te bewerken in QGIS: **Rechtsklik op de laag > selecteer Eigenschappen > Stijl**

<img src="https://drive.google.com/uc?export=view&id=0ByIM86seCj_TOFc0X2FQOUpFMTA" style="width: 400px;" />
De layout in Arcgis geeft grootte op in Pixel, QGIS ondersteunt vanaf 2.12 ook pixels,maar gebruikt default millimeters en op versies lage dan 2.12 is dit het enige grote in outputformaat beschikbaar.
Je kunt echter Pixels omrekenen als je de DPI (digital pixels per inch) van je output-device (je scherm) kent, een computerscherm is 96 dpi:

    25.4 mm = 1 inch  
    1 mm = 25.4 / 96 dpi = 0.264 px

Stap 3: conversie iconen uit arcmap naar QGIS
----
Iconen, kleine afbeeldingen, worden vaak gebruikt voor de visualisatie van punt objecten in GIS. Ook worden iconen vaak gebruikt als *mesh* in een polygonen-laag, een opvulling met een zelfde teken dat telkens herhaald wordt binnen die polygoon. 

In QGIS zijn iconen meestal SVG-bestanden, vectoriele tekenbestanden. Zowel punt-iconen als polygoon-meshes kunnen 

In Arcgis worden iconen intern in de mxd-opgeslagen. Iconen zijn meestal fonts maar kunnen ook png- of bmp-afbeeldingen zijn. Dit kan niet eenvoudig worden omzet naar iets dat QGIS-kan lezen.

Je zult iconen dus manueel moeten namaken in een tekenprogramma. Er bestaat een eenvoudige [online SVG-editor](https://svg-edit.github.io/svgedit/releases/svg-edit-2.8.1/svg-editor.html), een populair desktop opensource programma om SVG's te maken is [Inkscape](https://inkscape.org/nl/). Ook commerciële programma's zoals adobe illustrator kunnen SVG-bestanden schrijven.

Daarna kan je kiezen voor een SVG-icoon of SVG-vulling in de layout van de laag en verwijzen naar je icoon.
Je mag relatieve paden gebruiken ten opzichte van je project-bestand gebruiken.
<img src="https://drive.google.com/uc?export=view&id=0ByIM86seCj_TeTdZZVZlVk05anM" style="width: 400px;" />

Opmerking over SLD-bestanden
----

Als je beschikt over een SLD bestand voor je layout, bijvoorbeeld voor de layout van WMS'en in geoserver, kan je die ook gebruiken om de layout van een laag toe te wijzen.

**Rechtsklik op de laag > Selecteer Eigenschappen > Stijl > Links onderaan klik op de knop Stijl > Stijl Laden**

Kies als type legende-bestand SLD en kies de .sld van je laag. De layout van de laag zal worden toegepast op de laag.

SLD's met layout voor meerdere lagen moet je eerst opsplitsen. Dit kan met een texteditor.  
 




