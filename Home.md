# Innlogging for NAV-ansatte

Her brukes Azure AD med [OAuth2.0 authorization code flow](https://docs.microsoft.com/en-us/azure/active-directory/develop/v2-oauth2-auth-code-flow).

For å teste innlogging lokalt på laptop med IntelliJ IDEA:

(1) Lag en **Run/Debug Configuration**:
* Main class: `no.nav.pensjon.selvbetjeningopptjening.SelvbetjeningOpptjeningApplication`
* VM Options: `-Dspring.profiles.active=laptop`
* Environment variables: `AZURE_APP_CLIENT_ID=<client-ID>;AZURE_APP_CLIENT_SECRET=<client-secret>`

Verdiene for `<client-ID>` og `<client-secret>` finner du med følgende kommando i et terminal-vindu:

`kubectl exec -n pensjonselvbetjening pensjon-selvbetjening-opptjening-backend-<pod-ID> env | grep AZURE_APP_CLIENT`

NB: Verdien for `<client-secret>` vil endres ved hver GitHub-deploy av applikasjonen.

Verdien for `<pod-ID>` finner du med følgende kommando:

`kubectl get pods -A | grep pensjon-selvbetjening-opptjening-backend`

(2) Kjør denne konfigurasjonen.

(3) I en nettleser bruk følgende URL: `http://localhost:8080/oauth2/internal/login`.

Hvis du er allerede innlogget inn i en annen NAV-applikasjon, vil du som regel ikke få opp noen innloggingsdialog (dette er single sign-on).

Hvis du ønsker å få en innloggingsdialog, bruk et inkognitovindu i nettleseren. Du skal bruke din vanlige e-postadresse og passord i NAV. 