De installatie stappen zijn grotendeels gelijk aan een eerste installatie. Gebruik nu echter de bestaande configuratie bestanden van de oude server.

Pak de zip van de nieuwe versie uit. Ga met powershell (met admin rechten) naar de zojuist uitgepakte map. 
Stop en verwijder eerst de oude service.
- `geoide-vfp stop`
- `geoide-vfp remove`

Installeer dan de nieuwe service
- `geoide-vfp install`
- `geoide-vfp start`