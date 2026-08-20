# Security policy

## Geheimen en gevoelige gegevens

- Push nooit API-sleutels, wachtwoorden, tokens, cookies, certificaten of private keys naar GitHub.
- Plaats gevoelige waarden nooit rechtstreeks in de broncode, Dockerfiles, README-bestanden, logs of testbestanden.
- Gebruik omgevingsvariabelen voor configuratie die geheim kan zijn.
- Bewaar lokale geheimen in `.env` en zorg dat `.env` in `.gitignore` staat.
- Voorzie een `.env.example` met alleen voorbeeldwaarden en zonder echte geheimen.
- Controleer vóór een commit of er geen gevoelige gegevens in gewijzigde bestanden, Git-history of logs terechtkomen.

## Dependencies en wijzigingen

- Voeg alleen afhankelijkheden toe wanneer ze nodig zijn en afkomstig zijn uit een betrouwbare bron.
- Gebruik geen verouderde of duidelijk kwetsbare pakketten wanneer er een veilig alternatief is.
- Beperk wijzigingen aan Docker-configuratie en rechten tot wat noodzakelijk is.
- Meld mogelijke beveiligingsrisico’s voordat je een oplossing implementeert.

## Incidenten

Wanneer er per ongeluk een geheim is gedeeld:

1. Trek het geheim onmiddellijk in of roteer het.
2. Verwijder het geheim uit de actuele code en configuratie.
3. Meld dat het geheim mogelijk in de Git-history of externe logs staat.
4. Stel een veilige vervolgstap voor om de geschiedenis op te schonen.