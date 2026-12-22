**Del 1: Förklara projektets CI** 

**Memos**

**1.1: Rita flödet**



**1.2: Förklaring arbetsfödena**
*Vilka händelser (on:) startar arbetsflödena och varför just de?

Backend Tests: Workflowet startas vid push till main eller när en Pull Request riktas mot main. Vid Pull Requests används ett paths-filter, vilket innebär att workflowet endast startar om ändringarna berör ett "Go"-filter, databasmigrationer eller testkonfigurationen. 
Vid vanlig push till main körs workflowet oavsett vilka filer som har ändrats.

https://github.com/usememos/memos/blob/00fcd170281a75fc0e95ec4f2f54f43d32fe81bd/.github/workflows/backend-tests.yml

Frontend Tests: Workflowet startas vid push till main eller när en Pull Request riktas mot main. Vid Pull Request används ett paths-filter som begränsar körningen till ändringar i frontend-katalogen (web/), 
frontendens setup-konfiguration eller själva workflow filen. Vid vanlig push till main körs workflowet oavsett vilka filer som har ändrats.

https://github.com/usememos/memos/blob/00fcd170281a75fc0e95ec4f2f54f43d32fe81bd/.github/workflows/frontend-tests.yml

Release: Workflowet startas när en Git-tagg pushas som matchar versionsmönstret "[1-9][0-9]", exempelvis 26.11.2. Det kan även startas manuellt genom workflow_dispatch i GitHub Actions.
Den automatiska taggningen används för att starta projektets release-process när en ny version ska byggas och publiceras. Vid manuell körning utförs byggprocesssen, men publiceringsjobben för GitHub Release och container image hoppas över.   

https://github.com/usememos/memos/blob/00fcd170281a75fc0e95ec4f2f54f43d32fe81bd/.github/workflows/release.yml

*Vad gör varje jobb? Vad händer med resten om ett jobb misslyckas?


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
