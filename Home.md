# Innlogging for NAV-ansatte

Her brukes Azure AD med [OAuth2.0 authorization code flow](https://docs.microsoft.com/en-us/azure/active-directory/develop/v2-oauth2-auth-code-flow).

For å teste innlogging lokalt med IntelliJ IDEA:

## Teste på laptop

(1) Lag en **Run/Debug Configuration**:
* Main class: `no.nav.pensjon.selvbetjeningopptjening.SelvbetjeningOpptjeningApplication`
* VM Options: `-Dspring.profiles.active=laptop`
* Environment variables: `AZURE_APP_CLIENT_ID=<client-ID>;AZURE_APP_CLIENT_SECRET=<client-secret>`

Verdiene for `<client-ID>` og `<client-secret>` finner du med følgende kommando i et terminal-vindu:

`kubectl exec -n pensjonselvbetjening pensjon-selvbetjening-opptjening-backend-<pod-ID> env | grep AZURE_APP_CLIENT`

NB: Verdien for `<client-secret>` vil endres ved hver GitHub-deploy av applikasjonen.

Verdien for `<pod-ID>` finner du med følgende kommando:

`kubectl get pods -A | grep pensjon-selvbetjening-opptjening-backend`

(2) Kjør konfigurasjonen du akkurat har laget.

(3) I en nettleser bruk følgende URL (erstatt <fødselsnummer> med et som eksisterer i Q2-databasen): `http://localhost:8080/oauth2/internal/login?redirect=http%3A%2F%2Flocalhost%3A8080%2Fapi%2Fopptjeningonbehalf%3Ffnr%3D<fødselsnummer>`.

Hvis du er allerede innlogget inn i en annen NAV-applikasjon, vil du som regel ikke få opp noen innloggingsdialog (dette er single sign-on).

Hvis du ønsker å få en innloggingsdialog, bruk et inkognitovindu i nettleseren. Du skal bruke din vanlige e-postadresse og passord i NAV.

NB: Denne oppskriften dekker ikke oppkobling av baksystemer (som på laptop er nødvendig å sette opp separat).

## Teste på utviklerimage

Følg oppskriften for laptop over, men bruk isteden:

* VM Options: `-Dspring.profiles.active=uimage`

En fordel med utviklerimage er at tilgang til baksystemer (PEN, POPP, osv.) normalt fungerer uten at man må gjøre noe.