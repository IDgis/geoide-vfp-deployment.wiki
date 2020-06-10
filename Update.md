De installatie stappen zijn grotendeels gelijk aan een eerste installatie. Gebruik nu echter de bestaande configuratie bestanden van de oude server.

# Bijwerken van de service
Pak de zip van de nieuwe versie uit. Ga met powershell (met admin rechten) naar de zojuist uitgepakte map. 
Stop en verwijder eerst de oude service.
- `geoide-vfp stop`
- `geoide-vfp remove`

Installeer dan de nieuwe service
- `geoide-vfp install`
- `geoide-vfp start`

# Bijwerken taken in taakplanner
Als laatste moet je controleren of de bijbbehorende taken nog goed zijn ingesteld. Er kunnen twee taken gedefineerd zijn:
- Een taak (geoide-vfp-start) om de geoide-vfp-service elke x minuten te starten. Controleer of deze taak nog de juiste service start.
- Een taak (geoide-featureInfo-refresh-table) om een tabel in de database te verversen. Controleer of deze taak de juiste versie van de het sql-script pakt.

Zijn deze taken er niet, dan hoeven ze ook niet aangemaakt te worden.

# Testen
Voer de standaardtesten uit van de installatie.