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

**Backend – backend-tests.yml**

Rad 32–35: go mod tidy kontrollerar att Go-modulerna är korrekt uppdaterade.

Rad 37–38: go fix -diff ./... kontrollerar möjliga kodförbättringar.

Rad 40–43: golangci-lint utför statisk kodanalys.

Rad 62–66: Store tests testar datalagringen.

Rad 67–71: Server tests testar serverfunktionaliteten.

Rad 72–74: Internal tests testar intern kod.

Rad 75–79: Other tests testar övriga delar av backend.

**Frontend – frontend-tests.yml**

Rad 29–31: pnpm lint kontrollerar frontend-koden.

Rad 33–35: pnpm test kör frontendens unit tests.

Rad 47–49: pnpm build kontrollerar att frontend kan byggas.

Rad 65–66: Servern byggs inför offline-testerna.

Rad 68–70: Playwright installeras för att kunna köra webbläsartester.

Rad 72–74: pnpm test:offline kör offline-baserade tester.

**Installation och uppgradering – upgrade-smoke.yml**

Rad 73–75: Tester för versionshantering och installation.

Rad 78–84: Tester för databasmigreringar och uppgraderingar.

Rad 99–100: Release smoke test kontrollerar releasefunktionaliteten.

Rad 106–110: Entrypoint-tester kontrollerar containerns startskript.

Dessa tester och kontroller hjälper till att upptäcka fel i både backend, frontend, databas och installation innan en ny version släpps.

*Vilka behörigheter (permissions:) och hemligheter (secrets) används och till vad?

GitHub Actions använder behörigheter för att begränsa vad respektive jobb får göra.
I release.yml anges grundbehörigheten contents: read på rad 15–16.

Vissa jobb behöver ytterligare behörigheter:
release får contents: write på rad 203–204 för att kunna publicera en GitHub Release.
build-push får packages: write på rad 235–237 för att kunna publicera containerimages.
merge-images får också packages: write på rad 307–309.
För autentisering mot Docker Hub används GitHub Secrets:
DOCKER_HUB_USERNAME
DOCKER_HUB_TOKEN
Dessa används på rad 261–265 och 324–328.

För GitHub Container Registry används github.actor och github.token, vilket syns på rad 267–272.
Detta gör att känsliga uppgifter inte behöver skrivas direkt i workflow-filerna.

*Hur får imagen sin tagg? Går det att se vilken commit den kommer ifrån?

Memos använder versionsnummer baserade på kalenderdatum, exempelvis 26.10.0, i stället för att använda latest.
I release.yml hämtas versionsinformationen i jobbet prepare (rad 27–63).

När containerimagen byggs skickas versionsnumret och Git-commitens SHA med som build arguments:
VERSION – versionsnumret.
COMMIT – commitens SHA.
Detta sker i build-push på rad 274–283.

Därefter publiceras imagen med olika taggar i jobbet merge-images (rad 337–349). Taggarna genereras av scripts/release_version.sh.
På så sätt går det att koppla en byggd image till både en specifik version och den commit som användes när den byggdes.

**1.3: Förklara Dockerfilen**
*Vilka steg (FROM) finns och vad är syftet med varje steg?

Dockerfilen använder två steg: 

Steg 1 - Backend (rad 1)
*FROM --platform=$BUILDPLATFORM golang:1.27.4-alpine AS backend*
Det första steget använder en go-image baserad på Alpine Linux. Här installeras byggberoenden, Go-moduler laddas ned och applikationens källkod kompileras till en körbar binärfil.

Steg 2 - Monolithic (rad 30)
*FROM alpine:3.21 AS monolithic*
Det andra steget är den slutgiltiga imagen. Den använder en mindre alpine-image och innehåller endast det som behövs för att köra applikationen. 

Rad 33–37: Installerar runtime-beroenden och skapar en användare och grupp.
Rad 40–41: Kopierar den färdiga binärfilen och entrypoint-skriptet från det första steget.
Rad 44–57: Konfigurerar användare, arbetskatalog, volym, miljövariabler och startkommando.

*Vad följer med i den färdiga imagen och vad lämnas kvar?

Den färdiga imagen innehåller: 
- Den kompilerade Memos-binärfilen.
- Entrypoint-scriptet som hanterar uppstart och behörigheter.
- Alpine Linux som bas.
- Runtime-beroenden som tzdata, ca-certificates och su-exec.
- En katalog för applikationens data.

Det som lämnas kvar från byggsteget är bland annat Go-kompilatorn, källkoden, Git och byggberoendena. 
Detta gör slutimagen mindre och minskar mängden onödiga komponenter som finns i produktionscontainern.

*I vilken ordning kopieras filerna och hur påverkar det byggcachen?

Först så kopieras go.mod och go.sum (rad 8). Därefter laddas Go-beroendena ned (rad 9-10).
Först efter detta kopieras resten av källkoden med COPY . . på rad 13.
Ordningen är viktig eftersom Docker kan återanvända tidigare bygglager (cache). Om endast källkoden ändras behöver Docker inte ladda ned alla Go-beroenden igen.
Om däremot go.mod eller go.sum ändras så måste beroendena laddas ned på nytt.

*Vilken användare startar processen som? Vad innebär det i OKD, där varje podd får ett slumpmässigt UID?

I dockerfilen anges USER som root (rad 44), det innebär att containerns entrypoint initialt startas som root.
Entrypoint-scriptet hanterar sedan behörigheterna och byter till en icke-root-användare med UID och GID 10001 som standard. Detta sker med su-exec.

Det finns dock en viktig skillnad i OKD. Där tilldelas containrar ofta ett slumpmässigt UID genom dess säkerhetspolicy. 
Det kan skapa problem eftersom Dockerfilen förutsätter att den kan starta som root och ändra ägarskapet på datakatalogen. Om OKD startar containern med ett slumpmässigt UID körs inte root-
delen av entrypoint-scriptet. 
Då måste kataloger och volymer redan ha rätt behörigheter för att den slumpmässiga användaren ska kunna skriva data.
Det är därför viktigt att containerimagen är anpassad för att fungera med godtyckliga UID:n, exempelvis genom lämpliga gruppbehörigheter och skrivbehörigheter till datakatalogen.

**1.4: Var slutar CI och var börjar CD?**

*Vad är skillnaden mellan CI, continuous delivery och continuous deployment?

**Continuous Integration(CI)**: innebär att utvecklare regelbundet integrerar sin kod i ett gemensamt repository. När kod pushas eller en pull request skapas körs automatiska kontroller och tester för att upptäcka fel tidigt.

**Continuous Delivery**: innebär att koden efter godkända tester automatiskt byggs och paketeras så att den är redo att driftsättas. Själva driftsättningen kräver dock fortfarande ett manuellt godkännande eller en manuell åtgärd.

**Continuous Deployment**: innebär att varje ändring som klarar alla automatiska kontroller även driftsätts automatiskt till produktionsmiljön utan manuellt godkännande.

*Vilka delar av detta finns i projektet i dag och vad saknas?

Memos har redan en omfattande Ci-process genom GitHub Actions.
Exempel på vad som finns:
- Automatiska backend- och frontendtester.
- Linting och statisk kodanalys.
- Byggande av frontend och backend.
- Tester för installation och databasmigreringar.
- Byggande och publicering av containerimages till Docker Hub och GitHub Container Registry.
- Versionshantering av releaser.

Detta innebär att projektet har både CI och delar av Continues Delivery. En färdig containerimage publiceras och blir tillgänglig för användning.
Det som saknas i den befintliga GitHub Actions-processen är automatisk driftsättning till ett kubernetes- eller OKD-kluster. 
I mitt projekt kompletteras detta med GitOps. ArgoCD övervakar mitt GitOps-repo och synkroniserar Kubernetes-manifesten med klustret. På så sätt hanteras driftsättningen separat från GitHub Actions.

*Varför ska projektets GitHub Actions inte ha inloggningsuppgifter till ditt kluster?

GitHub Actions behöver inte direkt åtkomst till klustret eftersom ArgoCD sköter driftsättningen-
Detta är en säkerhetsfördel eftersom klustrets inloggningsuppgifter inte behöver lagras som GitHub Secrets eller exponeras för CI-processen.
Om GitHub Actions skulle få tillgång till klustret skulle en komprometterad workflow eller en läckt hemlighet kunna ge angripare möjligheten att ändra eller ta bort resurser i klustret. 
Med GitOps får ArgoCD i stället ansvara för kommunikationen med klustret. GitHub Actions behöver bara bygga och publicera applikationen samt uppdatera GitOps-konfigurationen när det behövs.
Detta ger en tydligare ansvarsfördelning och minskar mängden behörigheter som GitHub Actions behöver.

**1.5: Granska och föreslå förbättringar**
*Föreslå två förbättringar av projektets CI. Beskriv för varje förslag problemet, lösningen och vad den kostar, till exempel i byggtid eller underhåll. Har du valt Quizz ger du fyra förslag och skriver dessutom ett av dem som färdig YAML.

Förslag 1 – Automatiserad säkerhetskontroll av beroenden

Problem:
Memos använder många externa beroenden i både Go och frontend. Om ett beroende innehåller en känd säkerhetsbrist kan det påverka applikationen utan att det upptäcks av vanliga tester eller linting.

Lösning:
Lägga till automatiserad sårbarhetsskanning i GitHub Actions, exempelvis med govulncheck för Go och pnpm audit för frontend. Kontrollerna kan köras vid pull requests och vid uppdateringar av beroenden.
På så sätt upptäcks kända säkerhetsproblem innan ändringar slås ihop med huvudgrenen.

Kostnad:
Det innebär något längre byggtid eftersom ytterligare kontroller behöver köras. Det tillkommer även ett visst underhåll eftersom verktygen behöver uppdateras och rapporterade sårbarheter behöver granskas.

Förslag 2 – Säkerhetsskanning av containerimages

Problem:
Memos bygger och publicerar containerimages till Docker Hub och GitHub Container Registry. Även om applikationens kodtester lyckas kan den färdiga imagen innehålla sårbara systempaket eller bibliotek.

Lösning:
Lägga till en automatisk säkerhetsskanning av den färdigbyggda containerimagen, exempelvis med Trivy. Skanningen kan kontrollera både operativsystemets paket och applikationens beroenden efter kända sårbarheter.
Om allvarliga sårbarheter hittas kan publiceringen stoppas tills problemet har åtgärdats.

Kostnad:
Skanningen innebär extra byggtid och kan göra releaseprocessen något långsammare. Det krävs även underhåll av verktyget och hantering av falska positiva resultat. Vissa sårbarheter kan dessutom sakna tillgängliga uppdateringar, vilket kräver manuell bedömning.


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

**DEL 3**

**3.1**
Startades Podden om?
Ja, eftersom ConfigMap-namnet ändrades och därmed Pod-templaten.
Med en vanlig ConfigMap med fast namn hade vi behövt trigga en rollout manuellt, exempelvis med oc rollout restart, eller använda en annan mekanism för att uppdatera Pod-template.

**3.2**







