**Del 1: Förklara projektets CI** 

**Memos**

**1.1: Rita flödet**



**1.2: Förklaring arbetsfödena**
*Vilka händelser (on:) startar arbetsflödena och varför just de?

**Backend Tests:** 
Workflowet startas vid push till main eller när en Pull Request riktas mot main. Vid Pull Requests används ett paths-filter, vilket innebär att workflowet endast startar om ändringarna berör ett "Go"-filter, databasmigrationer eller testkonfigurationen. 
Vid vanlig push till main körs workflowet oavsett vilka filer som har ändrats.

https://github.com/usememos/memos/blob/00fcd170281a75fc0e95ec4f2f54f43d32fe81bd/.github/workflows/backend-tests.yml

**Frontend Tests:** 
Workflowet startas vid push till main eller när en Pull Request riktas mot main. Vid Pull Request används ett paths-filter som begränsar körningen till ändringar i frontend-katalogen (web/), 
frontendens setup-konfiguration eller själva workflow filen. Vid vanlig push till main körs workflowet oavsett vilka filer som har ändrats.

https://github.com/usememos/memos/blob/00fcd170281a75fc0e95ec4f2f54f43d32fe81bd/.github/workflows/frontend-tests.yml

**Release:** 
Workflowet startas när en Git-tagg pushas som matchar versionsmönstret "[1-9][0-9]", exempelvis 26.11.2. Det kan även startas manuellt genom workflow_dispatch i GitHub Actions.
Den automatiska taggningen används för att starta projektets release-process när en ny version ska byggas och publiceras. Vid manuell körning utförs byggprocesssen, men publiceringsjobben för GitHub Release och container image hoppas över.   

https://github.com/usememos/memos/blob/00fcd170281a75fc0e95ec4f2f54f43d32fe81bd/.github/workflows/release.yml

*Vad gör varje jobb? Vad händer med resten om ett jobb misslyckas?

**Backend Tests:**
Workflowet består av två jobb. static-check kontrollerar att Go-beroendena är korrekt deklarerade, identifierar möjliga kodändringar och kör golangci-lint för att hitta potentiella problem i koden.
Jobbet tests kör backendtester uppdelade i fyra grupper: store, server, internal och other. Dessa jobb körs separat med en matrix-strategi, vilket gör att flera testgrupper kan köras parallellt. 
Inställningen *fail-fast: false* gör att övriga testgrupper fortsätter även om en av dem misslyckas. 
Jobben static-check och tests är oberoende av varandra och kan köras parallellt. Om ett jobb misslyckas hindrar inte det de andra från att slutföras, men hela workflowet får statusen misslyckad. 

**Frontend Tests:** 
Workflowet består av två oberoende jobb: lint och build. Jobbet lint kör pnpm lint för att kontrollera kodkvaliteten och pnpm test för att köra frontendens automatiserade tester.
Jobbet build kör pnpm build för att kontrollera att frontend-applikationen kan byggas utan fel.
Eftersom jobben saknar beorenden till varandra kan de köras parallellt. Om ett jobb misslyckas hindrar inte det de andra från att köras färdigt, men workflowet markeras som misslyckat om något av jobben misslyckas.

**Release:** 
Workflowet består av åtta jobb som tillsammans bygger och publicerar en ny version av Memos.
upgrade-smoke kör ett separat workflow för att testa uppgraderingsprocessen. Samtidigt körs prepare, som tar fram versionsinformation, Git-tagg och info om föregående version. 
Därefter körs build-frontend som bygger frontend med pnpm release och sparar resultat som en artifact. När frontend-bygget är färdigt delas processen upp i två spår.
I det första spåret så körs build-binaries där Memos kompileras för sju olika plattformar, därefter skapas checksums SHA-256-kontrollsummor för binärfiler.
Slutligen så körs release som publicerar en Github Release med de färdiga filerna.
I det andra spåret så körs build-push, som bygger och publicerar container images för Linux AMD64, ARM v7 och ARM64. Därefter sammanfogar merge-images plattformsbilderna till en gemensam multiplattform image.

Jobbens beroenden styrs av needs. Om ett jobb misslyckas hoppas normalt de jobb över som är beroende av det. Eftersom binär-bygget och image-bygget är separata spår kan det ena spåret fortfarande slutföras även om det andra misslyckas. Detta för release-processen väldigt flexibel.

*Vilka tester och kontroller körs och vad skyddar de mot?


*Vilka behörigheter (permissions:) och hemligheter (secrets) används och till vad?


*Hur får imagen sin tagg? Går det att se vilken commit den kommer ifrån?

**1.3: Förklara Dockerfilen**
*Vilka steg (FROM) finns och vad är syftet med varje steg?
*Vad följer med i den färdiga imagen och vad lämnas kvar?
*I vilken ordning kopieras filerna och hur påverkar det byggcachen?
*Vilken användare startar processen som? Vad innebär det i OKD, där varje podd får ett slumpmässigt UID?

**1.4: Var slutar CI och var börjar CD?**
*Vad är skillnaden mellan CI, continuous delivery och continuous deployment?
*Vilka delar av detta finns i projektet i dag och vad saknas?
*Varför ska projektets GitHub Actions inte ha inloggningsuppgifter till ditt kluster?

**1.5: Granska och föreslå förbättringar**
*Föreslå två förbättringar av projektets CI. Beskriv för varje förslag problemet, lösningen och vad den kostar, till exempel i byggtid eller underhåll. Har du valt Quizz ger du fyra förslag och skriver dessutom ett av dem som färdig YAML.

**DEL 2**

**2.1**
### Test av Memos-imagen med begränsade behörigheter

Jag hämtade imagen `ghcr.io/usememos/memos:26.11.2` och testade den med Podman under begränsade behörigheter.

Det ursprungliga testet med UID `1000700000` kunde inte genomföras eftersom serverns rootless Podman-konfiguration saknar ett tillräckligt stort UID/GID-intervall.

Jag genomförde därför ett alternativt test med UID `10000`, GID `0`, utan extra Linux capabilities och med `no-new-privileges`.

Vid uppstart rapporterade Memos att `/var/opt/memos` inte var skrivbar. Därefter misslyckades databasinitieringen eftersom applikationen inte kunde öppna databasfilen.

Vid undersökning visade det sig att `/var/opt/memos` ägs av `nonroot:nonroot` och har rättigheterna `755`. Den alternativa användaren saknar därför skrivrättigheter i katalogen.

Ett separat test med samma UID visade att användaren kunde skapa filer i `/tmp`. Detta bekräftade att problemet var kopplat till rättigheterna på Memos datakatalog.

**Slutsats:** Imagen behöver anpassas till OKD:s säkerhetsmodell så att den tilldelade användaren kan skriva till den persistenta datavolymen. Testet med UID 10000 är en alternativ kontroll och inte en exakt simulering av OKD:s UID-tilldelning.

