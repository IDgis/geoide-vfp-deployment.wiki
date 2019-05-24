### De installatieset van Geoide CRS bestaat uit de volgende onderdelen:

- ``crs-geoide-[versie]-distribution-crs.zip``: distributie van de geoide viewer

- ``crs-geoide-[versie]-crs-config.zip``: zip file met default viewer en services configuratie files

- ``mapbrowser_64.reg`` / ``mapbrowser_32.reg``


### Installatie JRE

**De Java distributie van Oracle bevat niet de benodigde PKI-overheidcertificaten. Deze certificaten worden wel meegeleverd in de OpenJDK distributie van Java (Zulu OpenJDK). Volg de volgende stappen:**
***
1. Download de laatste release van de server-editie van de Zulu OpenJDK versie 8 van de pagina http://www.azul.com/downloads/zulu/zulu-windows/
2. Pak de zip uit in de map C:\Program Files. De map "C:\Program Files\zulu8.{version}-jdk8.0.{release}-win_x64" wordt dan aangemaakt.
3. Maak system-wide omgevingsvariable JAVA_HOME aan met de waarde C:\Program Files\zulu8.{version}-jdk8.0.{release}-win_x64 

(Vervang {version} en {release}  door juiste nummers)

***



Geoide CRS vereist een installatie van de 64 bits Java JRE 1.8 of hoger. Deze dient geïnstalleerd te worden conform de instructies van Oracle.

Na installatie kan in een commandprompt / opdrachtprompt worden nagegaan dat de juiste versie is geïnstalleerd:

```
C:\Program Files\zulu8.23.0.3-jdk8.0.144-win_x64\bin>java -version
openjdk version "1.8.0_144"
OpenJDK Runtime Environment (Zulu 8.23.0.3-win64) (build 1.8.0_144-b01)
OpenJDK 64-Bit Server VM (Zulu 8.23.0.3-win64) (build 25.144-b01, mixed mode)
```

Hier behoort tenminste Java versie 1.8 te worden teruggemeld.

### Uitpakken installatieset
Onderstaande stappen hebben betrekking op het initieel installeren van de productieomgeving. Zie voor het installeren van een update onder het kopje **Updateinstructies** en voor het installeren van een testomgeving onder het kopje **Installatie aparte testomgeving**

1. Maak een map geoide-crs op een schijf op de server
1. Pak crs-geoide-[versie]-distribution-crs.zip uit in deze map 
1. Maak een map geoide-crs/conf
1. Kopieer de file crs-geoide-default.conf uit de map geoide-crs/crs-geoide-[versie] naar de map geoide-crs/conf
1. hernoem de file crs-geoide-default.conf naar crs-geoide.conf
1. Maak een map geoide-crs-config op een schijf op de server
1. Pak crs-geoide-[versie]-crs-config.zip uit in deze map 

### Geoide Configuratie

De geoide applicatie wordt geconfigureerd door middel van het ``geoide-crs.conf`` bestand in de ``geoide-crs/conf``-map.
Wijzig de de settings in de configuratie file. Zie hiervoor onderstaande instructies en/of de commentaarregels in de config file.

- ``crs.serviceEndpointBase`` De hostnaam en poort naar de kaartservice (WMS WFS), default "localhost:8080". De verwijzing naar localhost moet altijd worden aangepast naar de hostnaam van de server waarop geoide-crs geïnstalleerd wordt. Het poortnummer hoeft alleen aangepast als dit nummer al in gebruik is.

- ``geoide.service.components.print.templatepath`` Het pad op de server naar de print templates

- ``geoide.service.components.mapProvider.configDir`` Het pad op de server naar de kaart configuratie

- ``deegree.service.workspace.root`` Het pad op de server naar de service (WMS/WFS) configuratie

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

### Configuratie van viewer en services
In de map geoide-crs-config staan de configuratie bestanden voor viewer en de WMS/WFS services. Deze configuratie bestanden kunnen, indien nodig, aangepast worden (voor bijvoorbeeld extra kaartlagen in de kaartviewer of voor styling van de WMS lagen). Rename de file ``[klantnaam-logo].png`` in de templates map naar logo.png, overschrijf het huidige bestand.
 

### Installeren service
crs-geoide wordt geïnstalleerd als Windows service. Hiervoor zijn scripts meegeleverd.

De Windows-service behorende bij de viewerapplicatie wordt beheerd middels een batch-file (crs-geoide.bat).
Voor het installeren en starten van de viewerapplicatie:
- Open een cmd window met administrator rechten
- navigeer naar de bin map van de applicatie software (../crs-geoide-[versie]/bin)
- installeer de service met het commando ``crs-geoide install``
- start de service met het commando ``crs-geoide start``

Het starten van de service kan ook via de windows service manager. De service wordt bij het opstarten van de machine automatisch gestart.

### Netwerkinstellingen
De poorten ``http.port`` en ``crs/services/port`` moeten toegankelijk zijn vanaf de (terminal) server en/of ieder werkstationwaarop de CRS2 desktop applicatie draait. Pas hiervoor zo nodig de netwerkomgeving aan. 
Verder moeten zowel de terminal/citrix server als de server waarop geoide-crs draait, toegang tot het Internet hebben, in ieder geval tot geodata.nationaalgeoregister.nl en geodata1.nationaalgeoregister.nl. Als deze domeinen niet toegankelijk zijn in Internet Explorer (blocked website) voeg deze domeinen dan toe in Internet Explorer aan de "Trusted Sites Zone".

![Geoide-CRS-netwerkkoppelingen](http://support.idgis.eu/CRS2/Geoide-CRS-netwerkkoppelingen_v0.1.8.svg)

### Internet Explorer configureren

Deze stappen moeten worden uitgevoerd op de machine waarop de CRS applicatie draait.

1. Log in als system administrator
2. Run de file mapbrowser_64.reg voor een 64 bits of mapbrowser_32.reg voor en 32 bits machine uit de installatie set door erop dubbel te klikken (dit regelt het gebruik van IE vanuit de browser-component in de CRS2-Foxpro applicatie)
3. Voeg in IE de servernaam van de server waarop de CRS viewer draait, toe aan de lijst met vertrouwde websites
4. Schakel in IE de optie "Intranetsites met de compatibiliteitsweergave weergeven" **uit**.

***
### Installatie aparte testomgeving

**Let wel:**
De naam van de batchfile is de naam van de te registreren service (crs-geoide). Het is mogelijk om meerdere services op eenzelfde machine te registreren, volg hiervoor onderstaande stappen:

Installeren van een service met de naam crs-geoide-test:
- Installeer de viewer software uit ``crs-geoide-[versie]-distribution-crs.zip`` in de aparte/nieuwe map geoide-crs-test 
- Installeer de configuratie ``crs-geoide-[versie]-crs-config.zip`` in de aparte/nieuwe map geoide-crs-test-config
- Configureer de applicatie zoals hierboven aangegeven voor de productieomgeving. Let er met name op dat de gebruikte poortnummers niet hetzelfde mogen zijn als die van de productieomgeving. Dus wijzig de default poortnummers 9000, 8080, 2552 en 2553 in niet in gebruik zijnde poortnummers.
- Vul ook de juiste verwijzing in naar de map geoide-crs-test-config map aan
- Verander de naam van de file crs-geoide-[versie]/bin/crs-geoide.bat naar crs-geoide-[versie]/bin/crs-geoide-test.bat
- Verander de naam van de file crs-geoide-[versie]/etc/crs-geoide.conf naar crs-geoide-[versie]/etc/crs-geoide-test.conf

- Installeer en start de service zoals hiervoor beschreven met dit verschil dat i.p.v. crs-geoide.bat het bestand crs-geoide-test.bat moet worden gebruikt.

***
### Testen van de installatie
De viewerinstallatie kan lokaal worden getest door de volgende URL te openen in een Internet Explorer venster: http://localhost:[poort]/geoide/test/[kaartnaam], waarbij het poortnummer overeenkomt met de http.port uit de configuratie.

bijv. _http://localhost:9000/geoide/test/afdelingen_

Daarnaast is het aan te bevelen om te testen of de geoide-crs viewer toegankelijk is vanaf de terminal-server en/of werkstation waarop CRS2 draait, door op dat systeem in te loggen en bovenstaande url in Internet Explorer in te voeren. Met dit verschil dat i.p.v. localhost de hostnaam van de server waarop de geoide-crs viewer draait wordt gebruikt.

Bij eventuele problemen kan de oorzaak waarschijnlijk worden gevonden in de log bestanden in de map crs-geoide-[versie]/logs

### Viewer url doorgeven aan CRS

Geef de url naar de viewer, zijnde _http://localhost:[port]/geoide_, door aan Meulenkamp Automatisering.

### Updateinstructies

De installatieset van Geoide CRS update bestaat uit:

- ``crs-geoide-[versie]-distribution-crs.zip``: distributie van de geoide viewer

Instructies voor het installeren van een nieuwe versie:

1. Stop de windows service en verwijder deze: ``crs-geoide stop`` en ``crs-geoide remove``.
1. Vervang de map geoide-crs/crs-geoide-[versie] met de inhoud van de hierboven genoemde zip.
3. Installeer en start de services opnieuw: ``crs-geoide install`` en ``crs-geoide start``.

### window services dependencies

Bij een herstart van de server machine worden de windows services automatisch herstart. Wanneer de database en geoide-crs service beide op eenzelfde server geïnstalleerd staan, kan het voorkomen dat de database service nog niet in de lucht is terwijl geoide-crs probeert te starten. Dit resulteert in het niet juist starten van de crs-kaartlaag services waardoor het kaartbeeld in CRS2 leeg blijft. Om dit te voorkomen kun je de geoide-crs service laten dependen op de databaseservice om te bewerkstelligen dat de service pas start als de database service klaar is.

In deze link staat beschreven hoe dit in zijn werk gaat:
[ https://support.microsoft.com/en-us/kb/193888]( https://support.microsoft.com/en-us/kb/193888)
