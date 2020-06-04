<div align="right"><A href="https://github.com/IDgis/geoide-develop/wiki">Geoide-overzicht</A></div> 

### Inhoudsopgave:
- Systeemvereisten
- Onderdelen
- Installatie JRE
- Uitpakken bestanden Geoide
- Geoide Configuratie
- Degree webservice configuratie
- Installeren Geoide service
- Netwerkinstellingen
- Internet Explorer configureren
- Testen van de installatie
- Windows services afhankelijkheden
- Installatie aparte testomgeving
- Updateinstructies

### Systeemvereisten
- Gelijk aan CRS2/CA3 van Meulenkamp
- Windows versie 2008R2, 2012, 2012R2 of 2016 ivm Java 8 van azul


### De installatieset van Geoide CRS/CA bestaat uit de volgende onderdelen:
- [``geoide-vfp-[versie].zip``](http://148.251.183.26/geoide-installatie/geoide-vfp-1.4.2.zip): distributie van de geoide viewer

- 1 van de configuratiefiles:
    - [``geoide-vfp-[versie]-ca-config.zip``](http://148.251.183.26/geoide-installatie/geoide-vfp-1.4.2-ca-config.zip): zip file met default viewer en services configuratie files
    - [``geoide-vfp-[versie]-crs-config.zip``](http://148.251.183.26/geoide-installatie/geoide-vfp-1.4.2-crs-config.zip): zip file met default viewer en services configuratie files

- Logo van de klant:
 Nodig voor de geprinte kaarten. Opvragen bij EJM.


De Geoide programmatuur is voor CRS en CA identiek. Vandaar zie je vaak CRS staan. Dit kan geen kwaad. Alleen de kaartconfiguratie in geoide-vfp-[versie]-[crs/ca]-config.zip is verschillend voor beide applicaties. 

### Installatie JRE
Geoide CRS vereist een installatie van de 64 bits Java JRE 1.8 of hoger. Vanwege de vereiste PKI-certificaten van de overheid die niet aanwezig zijn in de Java van Oracle maar wel in die van Azul, gebruiken we de ZULU versie van java:
https://www.azul.com/downloads/zulu/zulu-windows/

Deze dient geïnstalleerd te worden conform de installatiehandleidingvan Azul: https://docs.azul.com/zulu/zuludocs/.
Het is van belang om JAVA_HOME en de PATH variabelen goed in te stellen. Lees hiervoor het "Post Installation Tasks" hoofdstuk van de installatiehandleiding van Azul.

Na installatie kan in een commandprompt / opdrachtprompt worden nagegaan dat de juiste versie is geïnstalleerd:

```
C:\>java -version
openjdk version "1.8.0_131"
OpenJDK Runtime Environment (Zulu 8.21.0.1-win64) (build 1.8.0_131-b11)
OpenJDK 64-Bit Server VM (Zulu 8.21.0.1-win64) (build 25.131-b11, mixed mode)
```

Hier behoort tenminste Java versie 1.8 te worden teruggemeld.

### Uitpakken bestanden Geoide
Onderstaande stappen hebben betrekking op het initieel installeren van de productieomgeving. Zie voor het installeren van een update onder het kopje **Updateinstructies** en voor het installeren van een testomgeving onder het kopje **Installatie aparte testomgeving**

De standaardconfiguratie gaat ervan uit dat de mappen worden aangemaakt in de root van de C-schijf.

1. Maak een map geoide-vfp op een schijf op de server
1. Pak geoide-vfp-[versie].zip uit in deze map 
1. Maak een map geoide-vfp\conf
1. Kopieer de file crs-geoide-default.conf uit de map geoide-vfp\geoide-vfp-[versie] naar de map geoide-vfp\conf
1. hernoem de file crs-geoide-default.conf naar crs-geoide.conf
1. Maak een map geoide-vfp-config op een schijf op de server
1. Pak geoide-vfp-[versie]-[crs/ca]-config.zip uit in deze map 

Als het goed is heb je nu de volgende mappen/bestanden:
- C:\geoide-vfp\conf\crs-geoide.conf
- C:\geoide-vfp\geoide-vfp-versie\\[bin, etc, lib, ...]
- C:\geoide-vfp-config\\[crs-deegree-webservices, images, maps, templates]


### Geoide Configuratie
De geoide applicatie wordt geconfigureerd door middel van het crs-geoide.conf bestand in de ``geoide-vfp/conf``-map.
Wijzig de de settings in de configuratie file. Zie hiervoor onderstaande instructies en/of de commentaarregels in de config file.

- Let vooral op de paden. Deze moeten verwijzen naar de aangemaakte mappen in C:\geoide-vfp-config\

- Voor CA klanten wordt geen composer gebruikt. Bij de setting ``geoide.service.components.mapProvider.configDir`` moet daarom het # worden weggehaald. De gehele setting ``geoide.service.components`` moet dan juist wel worden voorzien van een #. Voor CRS klanten moet in de setting ``geoide.service.components`` de locatie en poort van de composer-service worden ingevuld.

- ``crs.serviceEndpointBase`` De hostnaam en poort naar de kaartservice (WMS/WFS), default "localhost:8080". De verwijzing naar localhost moet altijd worden aangepast naar de hostnaam van de server waarop geoide-vfp geïnstalleerd wordt. Als dit niet wordt gedaan, werkt de service wel lokaal, maar niet vanaf buiten. Het poortnummer hoeft alleen aangepast als dit nummer al in gebruik is. 

De te gebruiken DB connectie parameters zijn op te vragen bij Meulenkamp Automatisering

- ``crsJdbc/properties.url`` (jdbc url naar de database, default "jdbc:sqlserver://{servernaam}:1433;databasName={dbnaam})

- ``crsJdbc/properties.username`` (gebruikersnaam voor de database)

- ``crsJdbc/properties.password`` (password voor de database)

Opmerking: Er kan geen named-instance worden vermeld bij {servernaam}, in plaats daarvan gebruik de hostnaam als {servernaam} en het juiste poortnummer van de betreffende instance.

Onderstaande poortnummers moeten alleen aangepast worden als deze poortnummers al in gebruik zijn, bijvoorbeeld als op de server zowel een productie- als testomgeving van de applicatie draait.

- ``http.port`` (de http poort waarop de viewer draait, default 9000)

- ``crs/services/port`` (de http poort waarop de kaartservice (WMS/WFS) draait, default 8080 en gelijk aan poort nummer in ``crs.serviceEndpointBase``)

- ``geoide/service/akka/remote/netty/tcp/port`` (de tcp poort waarop de remote akka geoide service draait, default 2552)

- ``geoide/web/actors/serviceManager`` (de akka.tcp url waarop de serviceManager draait, default akka.tcp://service@127.0.0.1:2552/user/serviceManager poort nummer is gelijk aan ``geoide/service/akka/remote/netty/tcp/port``)

- ``geoide/web/actors/remoteMethodServer `` (de akka.tcp url waarop de serviceManager draait, default akka.tcp://service@127.0.0.1:2552/user/remote-method-server poort nummer is gelijk aan ``geoide/service/akka/remote/netty/tcp/port``)

- ``akka.remote.netty.tcp.port`` = (de tcp poort waarop de akka service draait, default 2553)

- Eventueel kan de log level worden aangepast met property ``geoide.service.akka.loglevel`` 

Na correctie van eventuele fouten in de configuratie kan worden volstaan met het herstarten van de Windows service (zie hierna).

### Degree webservice configuratie
In de map geoide-vfp-config staan de configuratie bestanden voor viewer en de WMS/WFS services. Deze configuratie bestanden kunnen, indien nodig, aangepast worden (voor bijvoorbeeld extra kaartlagen in de kaartviewer of voor styling van de WMS lagen). Wanneer de klant een eigen logo wenst, kopieer dan een *.png bestand naar de map  templates. Hernoem dit bestand logo.png, waarbij het oude logo.png bestand kan worden overschreven of verwijderd. Vraag van te voren of na installatie aan de klant of er een logo beschikbaar is. Een logo met een hoogte/breedte verhouding van 1/4 (horizontaal logo) werkt het beste. Desnoods kan een vierkant of verticaal logo horizontaal gemaakt worden door wit aan de zijkanten toe te voegen.
 

### Installeren Geoide service
Geoide wordt geïnstalleerd als Windows service. Hiervoor zijn scripts meegeleverd.

De Windows-service behorende bij de viewerapplicatie wordt beheerd middels een batch-file (geoide-vfp.bat).
Voor het installeren en starten van de viewerapplicatie:
- Open een cmd window met administrator rechten
- navigeer naar de bin map van de applicatie software (../geoide-vfp-[versie]/bin)
- installeer de service met het commando ``geoide-vfp install``
- start de service met het commando ``geoide-vfp start``

Het starten van de service kan ook via de windows service manager. De service wordt bij het opstarten van de machine automatisch gestart. 

Mocht de service vaak niet goed opkomen, dan kan je een windows taak aanmaken die bijvoorbeeld elke 5 minuten de service start. Als de service al gestart is, gebeurt er niets. De taak moet het programma 'powershell' starten. De argumenten voor powershell zijn dan: -command &{sasv -Name "geoide-vfp"}

![](https://github.com/IDgis/geoide-vfp-deployment/blob/master/geoide-vfp-start-service-task-scheduler.png)

### Logo print-templates
Het logo moet komen in de map C:\geoide-vfp-config\templates.
De bestaande templates zoeken naar het bestand logo.png. Hernoem dus het logo naar logo.png. Is het bestandsformaat geen png maar bijvoorbeeld jpg, hernoem dan logo.png in de templates naar logo.jpg. Verander dan de naam van het logo naar logo.jpg. De verhouding van het plaatje kan het beste breedte:hoogte = 3:1 zijn.

### Netwerkinstellingen
De poorten ``http.port`` en ``crs/services/port`` moeten toegankelijk zijn vanaf de (terminal) server en/of ieder werkstation waarop de CRS/CA desktop applicatie draait. Pas hiervoor zo nodig de netwerkomgeving aan. 
Verder moeten zowel de terminal/citrix server als de server waarop geoide-vfp draait, toegang tot het Internet hebben, in ieder geval tot geodata.nationaalgeoregister.nl en geodata1.nationaalgeoregister.nl. Als deze domeinen niet toegankelijk zijn in Internet Explorer (blocked website) voeg deze domeinen dan toe in Internet Explorer aan de "Trusted Sites Zone".

### Internet Explorer configureren
Deze stappen moeten worden uitgevoerd op de machine waarop de CRS/CA applicatie draait.

1. Log in als system administrator
2. Registry aanpassing, dit regelt het gebruik van de juiste IE versie. Gebruik voor een 64 bits systeem mapbrowser_64.reg en voor een 32 bits systeem mapbrowser_32.reg. Deze bestanden zijn te vinden in de map Meulenkamp.
* * Controleer of de juiste naam voor .exe is ingevuld. Voor CRS2 moet dit crs2.exe zijn en voor CA2, ca3.exe.
* * Run de file mapbrowser_[32/64].reg door erop dubbel te klikken.
3. Voeg in IE de servernaam van de server waarop de CRS viewer draait, toe aan de lijst met vertrouwde websites
4. Schakel in IE de optie "Intranetsites met de compatibiliteitsweergave weergeven" **uit**.

### Testen van de installatie
Aangezien geoide5 uit een deegree wfs/wms server en een viewer bestaat, kun je beide testen.
Via http://localhost:8080/crs-deegree-webservices/services?service=WFS&version=1.1.0&request=GetCapabilities vraag je de getCapabilites op van de WFS-service. Als hier geen exception in staat, werkt deegree in elk geval. Hierbij is poort 8080 de default poort uit de configuratie. Pas deze aan conform de configuratie.

De viewerinstallatie kan lokaal worden getest door de volgende URL te openen in een Internet Explorer venster: http://localhost:[poort]/geoide/test/afdelingen, waarbij het poortnummer overeenkomt met de http.port uit de configuratie. 

bijv. _http://localhost:9000/geoide/test/afdelingen_

In het netwerk verkeer van de browser (F12 -> Network) moeten de request vanuit de viewer naar de deegree wms-services ook lopen via de servernaam en niet via localhost.

Daarnaast is het aan te bevelen om te testen of de geoide-vfp viewer en deegree toegankelijk is vanaf de terminal-server en/of werkstation waarop CRS/CA draait, door op dat systeem in te loggen en bovenstaande url's in Internet Explorer in te voeren. Met dit verschil dat i.p.v. localhost de hostnaam van de server waarop de geoide-vfp viewer / deegree draait, wordt gebruikt.

Bij eventuele problemen kan de oorzaak waarschijnlijk worden gevonden in de log bestanden in de map geoide-vfp-[versie]/logs

***
### Windows services afhankelijkheden
Bij een herstart van de server machine worden de windows services automatisch herstart. Wanneer de database en geoide-vfp service beide op eenzelfde server geïnstalleerd staan, kan het voorkomen dat de database service nog niet in de lucht is terwijl geoide-vfp probeert te starten. Dit resulteert in het niet juist starten van de geoide-kaartlaag services waardoor het kaartbeeld in CRS/CA leeg blijft. Om dit te voorkomen kun je de geoide-vfp service laten dependen op de databaseservice (bv. MSSQLSERVER) om te bewerkstelligen dat de service pas start als de database service klaar is.

In deze link staat beschreven hoe dit in zijn werk gaat:
[ https://support.microsoft.com/en-us/kb/193888]( https://support.microsoft.com/en-us/kb/193888)

***
### Installatie aparte testomgeving
**Let wel:**
De naam van de batchfile is de naam van de te registreren service (geoide-vfp). Het is mogelijk om meerdere services op eenzelfde machine te registreren, volg hiervoor onderstaande stappen:

Installeren van een service met de naam geoide-vfp-test:
- Installeer de viewer software uit ``geoide-vfp-[versie].zip`` in de aparte/nieuwe map geoide-vfp-test 
- Installeer de configuratie ``geoide-vfp-[versie]-[crs/ca]-config.zip`` in de aparte/nieuwe map geoide-vfp-test-config
- Hernoem de map C:\geoide-vfp-test-config\crs-deegree-webservice naar C:\geoide-vfp-test-config\crs-deegree-webservice-test.
- Verander ``crs.services.contexts.crsDeegreeWebservices.path`` naar de aangepaste mapnaam: '/crs-deegree-webservice-test'
- Configureer de applicatie zoals hierboven aangegeven voor de productieomgeving. Let er met name op dat de gebruikte poortnummers niet hetzelfde mogen zijn als die van de productieomgeving. Dus wijzig de default poortnummers 9000, 8080, 2552 en 2553 in niet in gebruik zijnde poortnummers.
- Vul ook de juiste verwijzing in de file geoide-vfp/conf/crs-geoide.conf aan naar de map geoide-vfp-test-config
- Verander de naam van de file geoide-vfp-[versie]/bin/geoide-vfp.bat naar geoide-vfp-[versie]/bin/geoide-vfp-test.bat
- Verander de naam van de file geoide-vfp-[versie]/etc/geoide-vfp.conf naar geoide-vfp-[versie]/etc/geoide-vfp-test.conf

- Installeer en start de service zoals hiervoor beschreven met dit verschil dat i.p.v. geoide-vfp.bat het bestand geoide--vfp-test.bat moet worden gebruikt.

***
### Updateinstructies
De installatieset van Geoide CRS update bestaat uit:

- ``geoide-vfp-[versie].zip``: distributie van de geoide viewer
- ``geoide-vfp-[verise]-[crs/ca]-config.zip``: zip file met default viewer en services configuratie files

Instructies voor het installeren van een nieuwe versie:
1. Stop de windows service en verwijder deze: ``geoide-vfp stop`` en ``geoide-vfp remove``.
1. Vervang de map geoide-vfp/geoide-vfp-[versie] met de inhoud van de ``geoide-vfp-[versie].zip``.
1. Vervang op dezelfde manier ook de configuratie.
1. Installeer en start de services opnieuw: ``geoide-vfp install`` en ``geoide-vfp start``.


