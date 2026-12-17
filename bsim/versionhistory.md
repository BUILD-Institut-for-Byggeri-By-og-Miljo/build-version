# BSim — Ændringslog

## Version 8.26.12.17

Ændringerne er i forhold til version 8.26.12.1. Punkter markeret **(resultater)** kan give andre simuleringsresultater end tidligere versioner for de samme modeller.

### Simulering

- **Reg. System Time Step virker (resultater)** — Indstillingen kan vælges igen og har nu en virkning: Varme og køl reguleres i hvert tidsskridt i stedet for én gang pr. halvtime, så setpunkterne holdes bedre. Uden flueben er resultaterne uændrede. Det erstatter rettelsen i 8.26.12.1, hvor indstillingen blev vist gråt.
- **Resultater pr. tidsskridt** — Under *Tsbi5 Options › General* er der kommet en ny boks, *Time Step Results*. Med *Save Time Step Results* skriver simuleringen filen `<model>_steps.txt` i modellens mappe. Filen har én række pr. tidsskridt med enten alle parametre eller kun dem fra en valgt parameterliste. Timegennemsnittet af tidsskridtene svarer til timeværdien.
- **Varme- og fugtflux** — Der er fire nye resultatparametre på konstruktionerne: *HeatFlux1/2* (W/m²) og *MoistureFlux1/2* (g/m²h) gennem fladens to overflader. De er positive fra side 1 mod side 2.
- **Naturlig ventilation** — Hvis en zone med naturlig ventilation ikke har vinduer eller åbninger, der kan åbnes, vises der en advarsel i check-listen. Advarslen stopper ikke simuleringen.
- **Save in Log** — Logfilen kan nu gemmes med mere end 32767 parametre og blive større end 2 GB. Logfiler med højst 32767 parametre har samme format som før.

### Fugt

- **Bundet vand i varmekapaciteten (resultater)** — Med fugtberegning tæller vandet i konstruktionen med i dens varmekapacitet. Fugtige, tunge konstruktioner svinger derfor lidt mindre i temperatur. Uden fugtberegning er resultaterne uændrede.
- **Luft gennem konstruktionen med latent varme (resultater)** — Når både fugt og latent varme er slået til, regnes luftstrømmen gennem en konstruktion med filtration nu rigtigt. Forskellen er typisk under 0,3 K i enkelte timer.

### Brugerflade

- **Simuleringsvalg gemmes** — Ændringer på fanen *Options* kommer med, når modellen gemmes, også selvom fanen stadig er åben. BSim spørger nu om at gemme, hvis kun en simuleringsoption er ændret.
- **Reg. System Time Step og Multizone Model** — De to flueben huskes hver for sig og påvirker ikke længere hinanden.
- **Parameters-fanen** — Alle afkrydsede output-parametre kommer med i *Parameter List*, også ved hurtige klik, og siden blinker ikke længere.
- **Edit › Property** — Kommandoen (også Alt+Enter) åbner det element, der er markeret i træet, og ikke elementet bag menuen.
- **Flere skærme** — Højrekliksmenuen i træet åbner ved musen, også på skærme til venstre for eller over hovedskærmen.
- **Ventilation** — Advarslen om inlet-temperatur under *VAVCtrl* og *VAV2Ctrl* kommer først ved Apply/OK. *VAV2Ctrl* er ikke længere markeret som BETA. Der blinker ikke længere en liste op ved skift til *NightCoolCtrl*.
- **Dialoger og træ** — Hele teksten *Multizone Model (beta)* vises nu. Gruppeboksene i varmepumpedialogen overlapper ikke længere. Ikonet for en flades opbygning i træet viser, om fladen har en opbygning.

### BSimCLI

- **Tidsskridt** — Anbefaler beregningen flere tidsskridt, går kørslen automatisk videre med op til 4096 tidsskridt, som ved Ja i BSim. Tidligere stoppede den med exitkode 40 ved 256 eller flere.
- **Resultater pr. tidsskridt** — Funktionen slås til med options-bit 32768.
- **Site og vejrfil** — Kun den bygning, der simuleres, tjekkes for *Site* og vejrfil.
- **--database** — Hvis modellens egen database findes og bruges i stedet for den, der er angivet med *--database*, skrives det i loggen.

### Hjælp

- **Simuleringsvalg** — *Reg. System Time Step* er beskrevet, som den virker nu. Den nye boks *Time Step Results* og filen `<model>_steps.txt` er beskrevet under de generelle valg.
- **Resultatparametre** — *HeatFlux1/2* og *MoistureFlux1/2* er med i listen over parametre i resultatloggen.
- **Fugt** — Hjælpen beskriver, at bundet vand indgår i materialernes varmekapacitet.
- **Naturlig ventilation** — Advarslen for zoner uden vinduer eller åbninger, der kan åbnes, er beskrevet.
- **VAV2-regulering** — Ny side om *VAV2Ctrl* med figurer.
- **Om BSim og værktøjsbjælken** — Siden om *About BSim* har nyt billede og ny tekst, og siden om værktøjsbjælken er skrevet om.
- **Rettelser** — Listen over parametre i resultatloggen er rettet, henvisninger til *BEAT*, *BSimBatch* og *Edit / Register* er fjernet, og en række links og billeder er rettet.

## Version 8.26.12.1

Ændringerne er i forhold til version 8.26.11.25. Punkter markeret **(resultater)** kan give andre simuleringsresultater end tidligere versioner for de samme modeller.

### Vejrdata

- **Referenceår 2025 uden tidsforskydning (resultater)** — *Danmark_2025.dry* er erstattet af *Danmark_DRY2025_2026-12-01.dry*. DMI's timeværdier gælder allerede for timen i dansk normaltid, så den forskydning på én time, der blev lagt ind i 8.26.11.18, gav en time for meget. Filen svarer nu til det, BSim selv laver ud fra DMI's EPW-fil. Eksempelmodellerne bruger den nye fil. *Danmark_2025.dry* følger ikke længere med, så modeller, der bruger den, skal have valgt den nye fil.
- **Nye filnavne** — Vejrfiler, der følger med BSim, navngives med område, datasæt og konverteringsdato, fx *Danmark_DRY2025_2026-12-01.dry*. *Danmark_2013.dry* beholder sit navn.

### Brugerflade

- **Select Systems** — Listen over systemer i *ThermalZone Property* viser alle systemer uden at scrolle, også ved 100 % skalering i Windows.
- **Reg. System Time Step** — Indstillingen under simuleringsvalgene vises gråt. Den har ikke haft nogen virkning siden 2011.

### Hjælp

- **Versionshistorik** — Versionshistorikken er samlet på én side nederst i menuen, med de ældre revisioner under de nyere.
- **Reg. System Time Step** — Hjælpen oplyser, at indstillingen i øjeblikket er deaktiveret.

## Version 8.26.11.25

Ændringerne er i forhold til version 8.26.10.2. Punkter markeret **(resultater)** kan give andre simuleringsresultater end tidligere versioner for de samme modeller.

### Modelfiler

- **Ny filendelse .bsimxml** — Modeller gemmes med endelsen *.bsimxml*. Indholdet er det samme XML-format som i *.disxml*, men ældre versioner af BSim viser ikke filerne i deres fildialog og åbner dem ikke ved dobbeltklik. Filer med endelsen *.bsimxml* åbnes i BSim ved dobbeltklik.
- **Gamle filer bevares** — Gemmes en model, der er åbnet fra en *.disxml*- eller *.dis*-fil, skrives en *.bsimxml*-fil i samme mappe, og den oprindelige fil ændres ikke.
- **Filformatets version** — Modelfilen indeholder filformatets versionsnummer. En model gemt i et nyere filformat, end programmet kan læse, åbnes ikke, og der vises en besked.
- **Ingen lokal sti** — Filhovedet indeholder kun filnavnet og ikke længere hele stien til filen på den computer, hvor modellen blev gemt.
- **Eksempelmodeller** — Eksempelmodellerne i mappen Models er gemt som *.bsimxml* og bruger den nye vejrfil og standarddatabasen, så de kan åbnes og simuleres uden at vælge database eller vejrfil.

### Vejrdata

- **Ny vejrfil Danmark_2025.dry (resultater)** — DMI's nutidige referenceår (Referenceår 2025), konverteret fra DMI's EPW-fil og flyttet fra UTC til dansk normaltid. Der tages ikke højde for sommertid. De eksisterende vejrfiler følger fortsat med.
- **Relativ fugt ved konvertering** — Relativ fugt regnes om til absolut fugt med samme mætningstryk og samme lufttryk som simuleringen. Tidligere blev der brugt et forenklet polynomium og fast 1013 hPa. Den relative fugt, BSim viser, svarer nu til kildedataene. Eksisterende DRY-filer skal konverteres igen for at få gavn af rettelsen.
- **Ens DRY-filer** — Samme kildefil giver altid samme DRY-fil. Tidligere kom der tilfældige bytes i den ubrugte del af filens header.

### Model og beregning

- **Relativ fugt over vand (resultater)** — Den relative fugt i resultaterne (udeluft og zoner) regnes over vand ved alle temperaturer, som i DMI's og andre vejrdata. Tidligere blev den regnet over is under 0 °C, hvilket gav op til ca. 7 procentpoint for høj relativ fugt i frostvejr. Fugtmodellen regner fortsat over is.
- **CO₂ fra personer (resultater)** — Personernes bidrag til zonens CO₂-koncentration var ca. 800 gange for lavt, og den sidste CO₂-afgivelse fortsatte uden for personbelastningens tidsprofil. Begge fejl er rettet. Modeller med CO₂-styret ventilation kan få mærkbart andre energi- og temperaturresultater.
- **Beregnet solafgang gennem ruderne (resultater)** — Feltet *Lost* er fjernet fra zonedialogen. BSim beregner nu, hvor meget sol der går ud igen gennem ruderne, ud fra glasareal, rudernes optik og fladernes absorptans, og solen reflekteres mellem fladerne. En gemt *Lost*-værdi bruges ikke. En *.dis*-fil gemt med denne version kan ikke åbnes i ældre versioner.
- **ToAir** — Andelen af solen direkte til rumluften er 0 i nye zoner. Eksisterende modeller beholder deres værdi.
- **XSun (resultater)** — Den direkte sol lander, hvor solpletten falder, også når *Longwave* er slået fra, og kun på den første flade, strålen når indefra. Rammer pletten en rude, går en del ud, en del reflekteres, og en del optages i glasset. Sol gennem indvendige vinduer og huller går videre til naborummet. Feltet *Fraction* er fjernet, så resultatet kun afhænger af modelfilen.
- **Åbninger (resultater)** — En åbning uden glas slipper al sol igennem, og et uigennemsigtigt vindue slipper ingen igennem.
- **Varmeanlæg (resultater)** — Strålingsdelen fra radiatorer, gulvvarme, køling og lys går ikke længere tabt ved timeskift og når fladerne i samme tidsskridt. Flere anlæg i samme zone lægges sammen, og hver tarif får sin egen strålingsdel. Gulvvarme inde i en konstruktion uden termisk forsinkelse når nu konstruktionen.
- **Konstruktioner (resultater)** — Med himmelstråling og med luft ind gennem konstruktionen forsvinder der ikke længere varme fra ydervæggen. Med stratificering regnes zonens varmebalance med luften i fladens højde. Et vindue mellem to rum i samme zone giver ikke længere en falsk varmekapacitet.
- **Nye resultatkolonner** — *qHeatBal* (zonens varmebalance), *qFaceBal* (konstruktionens energibalance), *qConvGap* og glassets sol til rudens anden side (*qSunGlassOut*, *qSunGlassAdj*).

### Hjælp

- **Forfattere og copyright** — Forsiden viser forfatterne til brugervejledningen og programudviklingen, og copyright er opdateret til SBi 1999-2019 og BUILD, Aalborg Universitet, 2020-2026.

### BSimCLI

- **--options** — Ny parameter, der overskriver modellens simuleringsvalg. Exitkode 32, hvis valgene kræver noget, databasen eller maskinen mangler. Kun den bygning, der simuleres, skal have en *Site*.

## Version 8.26.10.2

Første udgivelse siden videreudviklingen af BSim blev genoptaget i 2026. Ændringerne er i forhold til version 7.23.5.31. Punkter markeret **(resultater)** kan give andre simuleringsresultater end tidligere versioner for de samme modeller.

### Brugerflade

- **Nyt programikon og ny About-dialog** — BSim- og BUILD-logo og opdaterede kontaktoplysninger: support bsim-support@build.aau.dk, debat sbi-bsim@lists.aau.dk.
- **Nye ikoner** — Værktøjslinje, modeltræ, menuer og titellinjen på dialoger og egenskabsvinduer bruger et ensartet ikonsæt. Brugerfladen tegnes skarpt på skærme med høj opløsning, også når skærmene har forskellig skalering.
- **Værktøjslinjen** — *Clean model* og *Export to Radiance* er tilføjet. *Print*, *Print preview*, *Model documentation*, *ModelList*, *Export to Be10* og *Beat Tool* er taget af værktøjslinjen og findes fortsat i menuerne.
- **Udgåede menupunkter** — *Beat*, *BSimBatch* og *Edit / Register* er fjernet fra menuerne. Beat og BSimBatch ligger fortsat i installationsmappen.
- **Help-menuen** — *BUILD Home Page* åbner build.aau.dk, *BSim Home Page* åbner www.bsim.dk, *Mail to BSim* skriver til support, og *Subscribe to BSim* åbner tilmeldingssiden for mailinglisten. *Check for new update* henter versionsoplysningerne herfra.
- **Ny hjælp** — Windows-hjælpen (CHM) er erstattet af et nyt hjælpevindue, der viser hjælpebogen lokalt. F1 virker som før. Er hjælpen ikke installeret, åbnes onlinehjælpen på help.bsim.dk. Nyt menupunkt *Online Help*.
- **Opstart** — Splash-skærmen vises ikke længere. Nye modeller gemmes som standard i mappen Dokumenter.

### Licens og installation

- **Én licens** — Enhver gyldig BSim-licens giver adgang til alle funktioner, også fugtmodel, PV, naturlig ventilation og Glazing-ex. Allerede udstedte licenskoder virker uændret.
- **Licensdialog** — Licensen registreres og fjernes i programmet under *Help / License...*, som også viser de installerede licenser og deres udløbsdato. Udløbsdatoen fornyes automatisk online.
- **Uden licens** — BSim starter, men kun Help-menuen kan bruges. Menuerne låses op, så snart en licens registreres, og databasevinduet lukkes, når licensen fjernes.
- **Nyt installationsprogram** — BSim installeres i `Program Files (x86)\BUILD\BSim`, og programfilen hedder nu BSim.exe.
- **Opgradering som standard** — Findes en tidligere BSim, foreslår installationsprogrammet at opgradere den og viser, hvilken mappe der fjernes. Det er stadig muligt at installere ved siden af den tidligere version.
- **Læsbar status under installationen** — Statuslinjen viser trinnene som almindelig tekst, fx "Kopierer nye filer", på installationsprogrammets sprog.

### Database

- **Ingen gæt på databasen** — Findes projektets database ikke på den registrerede sti, bliver brugeren bedt om at vælge en. Tidligere tog BSim uden videre en database med samme navn ved siden af modellen.
- **Rettet databaseopslag** — Opslaget afhang af, hvordan modelfilen blev åbnet.

### Model og beregning

- **Personbelastning** — *PeopleLoad* har fået felter for tør og latent varme og for CO₂, og standardværdierne for personer er opdateret.
- **Solabsorptans på finish-materialer (resultater)** — En brugerdefineret solabsorptans på finish-materialer blev ignoreret og bruges nu.
- **Langbølget stråling (resultater)** — Med *Longwave* slået til tager view factors nu højde for flader, der skygger for hinanden, også i konkave rum og mellem rum forbundet af åbninger.
- **XSun** — Ændring af *Floor* i den termiske zone opdaterer nu solfordelingen, og fordelingen *ToFloor* gemmes korrekt.
- **SimLight (resultater)** — Beregningen af reflekteret lys mellem flader er rettet, og dagslysfaktorer overføres til vinduer med fuld præcision.

### Vejrdata

- **Decimaler** — Konvertering fra EPW/ASHRAE og tekst mister ikke længere decimaler afhængigt af Windows' sprogindstillinger.
- **Skudår og manglende dage** — Skudår sættes automatisk ved konvertering, og manglende vejrdage rapporteres.

### Nyt

- **BSimCLI** — Kommandolinjeprogram, der kører simuleringer af .disxml-modeller uden brugerflade.
