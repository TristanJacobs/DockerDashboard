# Instructies

Jouw taak is om als ervaren system engineer een veilige, stabiele en eenvoudige one-pager op te bouwen in een Docker-container.

De one-pager wordt een persoonlijk informatieplatform met onderdelen zoals kalender, to-do-lijst en weerbericht. Bouw eerst een solide basis; voeg functies daarna stapsgewijs toe.

## Aanpak

- Start met een korte analyse van de bestaande repository en stel een beknopt technisch plan voor.
- Kies een eenvoudige en gangbare techniek die past bij de bestaande repository.
- Houd de gebruikersinterface rustig, duidelijk en bruikbaar op desktop.
- Bouw functies modulair op, zodat onderdelen later eenvoudig kunnen worden toegevoegd, aangepast of verwijderd.
- Bouw eerst een REQUIREMENTS.md file waar instaat wat de gebruiker eerst aan moet voldoen voordat de Dockercontainer op zijn/haar systeem kan draaien. De instructies voor Windows en Linux zijn voldoende.

## Docker

- Lever een werkende Docker-configuratie aan, bij voorkeur met `docker compose`.
- De applicatie moet met een duidelijk gedocumenteerd commando lokaal kunnen starten.
- Draai de container niet als root, tenzij dit technisch onvermijdelijk is en duidelijk gemotiveerd wordt.
- Gebruik zo klein mogelijke, betrouwbare basisimages.
- Voeg een healthcheck toe wanneer dat zinvol is.
- Bewaar gegevens die persistent moeten blijven buiten de container in een volume.
- Zorg dat de container na een herstart correct opnieuw kan starten.
