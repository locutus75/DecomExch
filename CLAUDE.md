# DecomExch

Algemene werkwijze: volg de projectrichtlijn van de eigenaar (privérepo, dus de link opent alleen voor de eigenaar)
https://github.com/locutus75/AI-Projects-Manager/blob/main/PROJECTRICHTLIJN.md
(branches, PR's, gebruikersinterface, live brengen, secrets). Wat in dit bestand staat gaat daarvoor.

Harde regels, ook als de richtlijn niet te openen is:
- Nooit rechtstreeks naar main pushen; altijd een branch en een PR.
- Niet mergen en niets live zetten zonder expliciet akkoord van locutus75.
- Geen secrets committen; alleen .env.example met lege waarden.
- Geen standaard browserpopups (`alert()`, `confirm()`, `prompt()`); gebruik een dialoog in de stijl van de app.

## Project
- Doel: on-premises Exchange-servers onderzoeken, exporteren, opruimen en veilig uitfaseren.
- Stack: PowerShell-module in `src/DecomExch` met een lokale webinterface; start via `DecomExch.ps1`. Zie [README.md](README.md).

## Lokaal draaien en testen
- Testen: `Invoke-Pester -Path ./tests` (Pester 5). De tests gebruiken nagebootste Exchange-commando's.
- Code moet werken in Windows PowerShell 5.1 en in PowerShell 7; CI test beide.
- Draai de tool nooit tegen een echte Exchange-server. Dat doet de gebruiker.
- Opruimacties blijven standaard een simulatie en vragen in LIVE-modus altijd om bevestiging.
- Zet geen echte servernamen, accounts of rapporten in deze publieke repo.

## Live brengen
- Type: geen aparte livegang. Gebruikers halen de code van main, dus wat gemerged is, is de geldende versie.
- Terugdraaien: revert de merge via een PR.

## Afwijkingen van de richtlijn
- Geen.
