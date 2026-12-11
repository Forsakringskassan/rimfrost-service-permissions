# Krav: Mock tjänst för Identity API

## Bakgrund: 

Implementera en provider för Permissions API (definierat i `rimfrost-service-permissions-openapi`) som svarar
om en angiven identitet har de efterfrågade rättigheterna. Syftet är att ha en fungerande stub att testa mot innan riktig integration
finns på plats.

## Funktionella krav

### PERM-FR-01 - Kontroll av SID behörighet

- **PERM-FR-01.1** `POST /hasSidPermission` ska returnera `true` om den angivna identiteten har rätt att se SID ärenden. Annars ska den returnera `false`.
- **PERM-FR-01.2** `POST /hasSidPermission` ska returnera HTTP 400 status om identitet inte är inkluderad med förfrågan.
- **PERM-FR-01.3** Identiteten skickas i fältet `anvandare` som `Idtyp` (`{"anvandare": {"typId": "…", "varde": "…"}}`), enligt permissions-openapi 1.0.0. Saknas `anvandare`, `typId` eller `varde` ska svaret vara HTTP 400. Det gamla platta formatet (`idTyp`/`idVarde`) stöds inte längre. *(IDN-FR-04.3, FKPOC-1606)*
- **PERM-FR-01.4** Stubben ska ge samma svar för samma identitet (`typId` + `varde`) som före bytet till `Idtyp`. *(IDN-FR-04.4, FKPOC-1606)*