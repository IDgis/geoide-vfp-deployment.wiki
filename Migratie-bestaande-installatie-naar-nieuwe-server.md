De installatie stappen zijn groten deels gelijk aan een eerste installatie. Gebruik nu echter de bestaande bestanden van de oude server. 

- Installeer Java (versie 8)
- Set JAVA_HOME en PATH
- Kopieer geoide-vfp vanuit een backup zip van bestaande instantie. In overleg kan een nieuwe versie geinstalleerd worden.
- Kopieer geoide-vfp-config vanuit een backup zip van bestaande instantie. De configuratie is altijd klant specifiek. Daarom kan ook vaak niet de default vanuit een nieuwe release gebruikt worden.
- Kopieer crs-geoide.conf naar de nieuwe locatie. Controleer de instellingen en pas zonodig aan. 
- Installeer Geoide als een service.
- Maak een taak aan die de geoide-service elke 5 minuten start
- Controleer de wms/wfs op localhost:8080/crs-deegree-webservices/services?request=GetCapabilities&service=WMS
- Controleer de wms/wfs op \<servernaam>:8080/crs-deegree-webservices/services?request=GetCapabilities&service=WMS
- Controleer de viewer op localhost:9000/geoide/test/afdelingen
- Controleer de viewer op \<servernaam>:9000/geoide/test/afdelingen
- Controleer of de viewer gebruik maakt van de servernaam om de kaartlagen op te halen. Dit kun je doen door in de browser het netwerk verkeer te bekijken.