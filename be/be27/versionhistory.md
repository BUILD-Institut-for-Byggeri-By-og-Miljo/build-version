# Be27 — Ændringslog

## Version 11.26.12.17

### Pakke-ændringer

- **Be26 hedder nu Be27** — Programmet, beregningskernen (`Be27Eng.dll`, `Be27Engine.exe`) og dokumenterne (`Be27_*.html`) har fået det nye navn. Funktionerne i kernen (`Be06Calc`, `Be06Temp` m.fl.) og deres parametre er uændrede. I uddata har to navne ændret sig: logfilens rodelement hedder `<be27log>` (før `<be26log>`), og resultatfilens titeltabel (`title_res`) hedder "Be27 resultater: …". En installeret Be26 genkendes som en tidligere version.
- **Firma, copyright og version i filegenskaberne** — `Be27Eng.dll`, `Be27Engine.exe` og programmet angiver nu "BUILD, Aalborg Universitet" som firma og har copyright-oplysning. `Be27Engine.exe` viser nu sin rigtige version (før 5.9.8.4).
- **Beregningen følger EBM-regnearket af 23.11.2026 og 15.12.2026** — Rettelserne står herunder. Resultaterne ændres for mange bygninger, især dem med køling, ventilation, fjernvarme, udhæng, solvarme, varmepumpe eller batteri og for lagerbygninger.
- **Tabellen "Bidrag til energibehovet" (`contribution`) regnes som i Be18** — "El til bygningsdrift" vises nu uden faktoren 1,9, "Varme" omfatter gas til varmt brugsvand, og rækken "Overtemperatur i rum" (`contribution_overtemp`) er med igen. Ganges Varme og El med deres faktorer og lægges Overtemperatur til, fås det samlede energibehov (for bygninger uden VE-fradrag). Før var el-faktoren allerede ganget på, så den nemt blev regnet med to gange. Ellers er resultat-XML'ens struktur uændret.

### Fejlrettelser i beregningen

- **Udhæng over 63°** — Skyggefaktoren falder nu til 0 ved 90° udhæng for alle hældninger som i regnearket. Før afhang det af vinduets hældning.
- **Fjernvarmevekslerens varmetab** — Fremløbstemperaturen tager varmt brugsvand med, så snart veksleren er i drift, også når den ikke leverer varmt brugsvand. Tabet var for lavt.
- **El fra VE til bygningsdrift vægtes med 0** — Som regnearket og bygningsreglementet. Før blev det trukket fra med faktor 1, så det samlede energibehov kunne blive for lavt.
- **Overtemperatur-køling** — Ventilationens regulering (VGV/FV) i de ukølede zoner trækkes fra varmetabet som i regnearket. Elforbruget til at fjerne overtemperatur var for lavt.
- **Ventilatorernes elforbrug i bygninger med både kølede og ukølede zoner** — Hver zone bruger nu sine egne andele. Før blev alle zoner regnet som kølede.
- **Solvarme til rumopvarmning** — Dækningen kan ikke overstige behovet.
- **Varmepumpe til varmt brugsvand** — Temperaturen er den højeste af brugsvandstemperaturen og beholder 1's udløbstemperatur, ikke den varmeste beholder.
- **Batteri** — Batteriet regnes kun med, når det er slået til.
- **Varmetab og udnyttelsesfaktor** — Nettovarmetabet er aldrig negativt i en måned. Rumvarmebehovet er uændret, men tabellens varmetab og udnyttelsesfaktor svarer nu til regnearket.
- **Sommerkomfort** — Natventilationen regnes i timerne 0-7 (ikke 0-8), og den mindste rumtemperatur er altid 21 °C.
- **Lagerbygninger** — Lagertemperaturen og den dimensionerende lagertemperatur bruges alle steder, regnearket gør det: i ventilationsvarmeflade, varmefordeling, kedel, varmtvandsbeholder og rør, solvarme, varmepumpe og dimensionerende varmetab.
- **Ventilationsvarmeflade** — Regnes med arealet gange faktoren Fo. Før brugte den hele arealet, hvilket ramte alle bygninger med Fo under 1.
- **Dimensionerende ventilationstab** — Regnes med fuld luftmængde gange Fo og faktoren 1,2 som i regnearket. Resultattabellen og fanen "Samlet varmetab" regner det nu på samme måde (før udelod den ene Fo, og den anden vægtede med driftstiden).
- **Varmefordelingsanlæg er altid med** — Varmerør giver tab, også når elvarme var valgt uden varmefordelingsanlæg. Ingen ændring i eksemplerne.

### Fejlrettelser i brugerfladen

- **Feltet "Varmefordelingsanlæg (hvis elvarme)" er fjernet** — Anlægget regnes altid med.
- **Advarsel ved reduktionsfaktor 0 for cirkulationspumpen** — Rørene i frem og retur ganges med faktoren, så de gav intet tab. Parcelhuseksemplerne har nu faktor 1 (uden ændring i resultatet).
- **Luftskifte op til 99 l/s m²** — Ventilationens luftskifte blev stille sat ned til 6 l/s m². Grænsen er nu 99 som i Be18.
- **Bebygget areal kontrolleres** — Er det bebyggede areal større end det opvarmede etageareal plus 40 % af den opvarmede kælder, vises en fejl, fordi rammen for det dimensionerende transmissionstab så bliver for mild. Der kan stadig regnes.
- **Vinduer og døre** — Felterne for dimensionerende ind- og udetemperatur kan nu ses og ændres.
- **Datagitre** — Et tredje klik på en kolonneoverskrift fjerner sorteringen.
- **U-værdier og linjetab vises med 2 decimaler** — Den gemte værdi er uændret.
- **Navnedialogen** — Teksten er markeret ved åbning, Enter gemmer, og Escape fortryder.
- **Nyt app-ikon.**

### Installation

- **Afinstallation kræver ikke administrator** for en installation pr. bruger, og der efterlades ingen mapper eller WebView2-data. "Fjern tidligere versioner" rydder også rester fra den forrige version.

### Hjælp

- **Samlet varmetab** — Hjælpen forklarer, at W/m² i fanen er pr. opvarmet areal plus 40 % kælder, mens resultattabellen bruger 50 % som i Be18, og at summer kan afvige 0,1 på grund af afrunding.
- **Bebygget areal, vinduer og døre, cirkulationsrør** — Hjælpen beskriver de nye regler og felter.

## Version 11.26.10.9

### Pakke-ændringer

- **Dokumentationen er samlet** — Referencedokumenterne beskriver kun den aktuelle version. Forskellene i forhold til Be18 står samlet i `Be27_vs_Be18.html`, som erstatter de to tidligere Be18-sammenligninger, og diagnostikken (E001/E002) står i `Be27_Diagnostik.html`, som erstatter `DiagnosticsAndBreakingChanges.html`. Ændringsloggen og oversigten over ændringer siden 11.26.9.14 følger ikke længere med pakken. Datamodel og resultatformat er gennemgået felt for felt mod beregningskernen.
- **E001 på dansk bruger decimalkomma** — Den danske fejltekst skriver fx "0,4" i stedet for "0.4". Koden og den engelske tekst er uændrede.
- Ingen ændringer i API'et eller i strukturen af resultat-XML'en. Resultaterne ændres for bygninger med gas-vandvarmer og i tabellen for brændselsfordeling (se herunder).

### Fejlrettelser i beregningen

- **Gas-vandvarmerens varmetab regnes som i Be18** — Varmetabet er varmetabskoefficienten (W/K) gange forskellen mellem brugsvandstemperaturen og temperaturen i opstillingsrummet, bestemt af b-faktoren. Be27 brugte koefficienten direkte som en effekt i W, så tabet blev alt for lille, og b-faktoren blev ikke brugt. Samtidig udfyldes rækkerne "Dec. gasvarmer" og "Tab dec. gasvandvarmere" under varmt brugsvand, som stod på 0, og "Dec. gasvandvarmere" under dækning af varmebehovet viser den leverede varme i stedet for gasforbruget.
- **Brændselsfordelingen vægtes over alle kedler** — Andelene af olie, gas og biobrændsel beregnes som i Be18 ud fra antal × nominel effekt for hver kedel. Be27 brugte kun den første kedels brændsel og viste 0 for alle brændsler, når varmeforsyningen ikke var kedel, selv om modellen havde en kedel (fx eksempelfilerne, der nu viser gas 1,00).
- **Antal varmtvandsbeholdere kan være et decimaltal** — Et antal skrevet som fx "2.0" blev læst som 1.

### Fejlrettelser i brugerfladen

- **Pilotflammen for gas-vandvarmere når beregningen** — Feltet blev gemt i kW under et navn, som beregningen ikke læser, så pilotflammen indgik aldrig. Feltet gemmes nu i W i Be18-feltet, og eksisterende filer omregnes ved åbning. Grænsen er 0-500 W.
- **Antal kedler gemmes i Be18-feltet** — Antallet blev gemt under et eget navn, så antallet fra Be18-filer blev vist som 1. Eksisterende filer omregnes ved åbning.

### Hjælp

- **Vandvarmere** — Temperaturfaktoren b er 0, når vandvarmeren står i den opvarmede zone, og 1, når den står ude (hjælpen sagde det modsatte). Varmetabet angives i W/K for både el- og gas-vandvarmere.

## Version 11.26.9.29

### Pakke-ændringer

- **Sommertemperaturberegningen afviser nu de samme filer som resten af kernen** — `Be06Temp` kontrollerer nu modellen for E001 (gammel kølingsandel fra Be18) og E002 (klimafil mangler eller er ugyldig) ligesom `Be06Calc`. Tidligere blev en sådan fil beregnet uden fejl, eller beregningen stoppede blot med returkode 3. Nu skrives en `_tmp.xml`, der kun indeholder fejlkoden og en forklaring (`<diagnostics>`), og funktionen returnerer 0.
- **XML-erklæring i alle outputfiler** — Fejlsvar (`<diagnostics>`), `_log.xml` og `_tmp.xml` starter nu med `<?xml version="1.0" encoding="ISO-8859-1"?>` ligesom resultatfilerne, så danske tegn altid læses korrekt.
- **Manualen `Be27EngV11.pdf` er fjernet fra pakken** — `README.txt` beskriver nu de eksporterede funktioner, kaldkonventionen og filerne.
- Ingen ændringer i API'et eller i strukturen af resultat-XML'en. Beregningen er kun ændret for pumper i varmefordelingsanlægget, hvor antallet nu ganges med (se herunder).

### Fejlrettelser i beregningen

- **Antal pumper indgår i elforbruget** — Pumper i varmefordelingsanlægget har et antal, som Be18 gangede med i elforbruget, men Be27 regnede hver linje som én pumpe. En bygning med fx én linje for 89 ens pumper fik derfor alt for lavt elforbrug til pumper. Elforbruget regnes nu som antal × nominel effekt × fp. Mangler fp i filen, bruges 1,0, som skemaet viser. Filer, hvor alle pumper har antal 1, er upåvirkede.

### Fejlrettelser i brugerfladen

- **Skyggeforhold: udhæng og sideskygge er vinkler i grader, ikke meter** — Felterne for udhæng og sideskygge (venstre og højre) var mærket i meter, men beregningen og Be18 bruger dem som vinkler i grader. Etiketter, grænser (0-90°) og hjælpetekst er rettet. Beregningen er uændret, og gemte modeller er upåvirkede.
- **Advarsel om ugemte ændringer ved lukning** — Lukkede man Be27 med ugemte ændringer, lukkede programmet uden at spørge, og ændringerne gik tabt. Nu vises "Gem / Kassér / Annullér" som ved åbning af en anden fil, når vinduet lukkes på Windows, og ved Afslut (Cmd+Q) på Mac.
- **Ugemte ændringer gendannes efter nedbrud** — Desktop-programmet gemmer nu en gendannelseskopi, så længe der er ugemte ændringer. Lukkes programmet uden at spørge (Macs røde lukkeknap, nedbrud, tvungen lukning), tilbydes ændringerne ved næste start, og modellen står som ugemt. Kopien fjernes, når modellen gemmes, eller når ændringerne kasseres ved lukning.
- **Setpunkt for rumopvarmning: standard er 20 °C** — Feltet viste "standard 21", mens en ny fil og beregningen bruger 20 °C.
- **Belastningsfaktor for mekanisk køling må være over 1** — Faktoren er forholdet mellem den interne belastning i kølede og ikke-kølede rum, og en ny fil har standardværdien 1,2. Grænsen 0-1 gav en fejlmeddelelse i en ny fil; grænsen er nu 0-10.
- **Belysning: tabeloverskrifterne overlappede** — De lange overskrifter ombrydes nu på 2-3 linjer, så de ikke løber ind i hinanden.
- **Programmets data flyttes til `%LOCALAPPDATA%\BUILD` (Windows)** — Indstillinger, licens og seneste filer lå i en mappe med navnet "User Name" (en rest fra projektskabelonen). De kopieres automatisk til den nye mappe ved første start, så intet går tabt.
- **Engelske menunavne** — "Boilers and district heating" hedder nu "Boilers", og "District heating exchanger" hedder "District heating".
- **Antal pumper kan angives** — Pumpetabellen under Varmefordelingsanlæg har fået kolonnen "Antal", som i Be18.
- **Varmt brugsvand kan oprettes i en ny model** — En ny bygning havde intet anlæg til varmt brugsvand, og siden kunne ikke oprette det. Siden har nu knappen "Tilføj varmt brugsvand".
- **Varmekapacitet for det kritiske rum** — Under Sommerkomfort kan rummets egen varmekapacitet igen angives, som beskrevet i SBi-anvisning 213 (2026). 0 betyder bygningens varmekapacitet.

### Be27-programmet

- **Nye ikoner i sidemenuen** — Menuen har fået et samlet sæt ikoner, hvor hvert punkt har et motiv, der svarer til indholdet (fx rør for varmefordeling, varmepumpe og gasbrænder under forsyning).

### Hjælp

- **Belysningsniveau** — Hjælpen angiver nu 500 lux for kontorarbejde efter DS/EN 12464-1 (tidligere 300 lux) og 300 lux for klasselokaler i skoler.

## Version 11.26.9.28

### Pakke-ændringer

- **E001 afviser færre filer** — Beregningskernen afviser nu kun filer, hvor den gamle Be18-andel med mekanisk køling (`cooling_frac`) reelt ikke kan oversættes: andel mellem 0 og 1, mekanisk køling slået til og ingen zoner med `mech_cooling`/`incl_in_cooling_frac`. Fejlteksten for E001 er omskrevet og nævner nu andelen og antallet af zoner. Se `Aendringer_siden_11.26.9.14.md` og `DiagnosticsAndBreakingChanges.html`.
- **Varmepumper uden alle felter regnes med skemaets standardværdier** — Ændrer resultatet for filer, hvor en varmepumpe mangler felter (se nedenfor). Filer, der er gemt af Be18 eller af Be27 med alle felter, er upåvirkede.
- **Ingen ændringer i API'et eller i strukturen af resultat-XML'en.**

### Be27-programmet

- **Be27 til macOS** — Be27 findes nu også som signeret og notariseret program til Mac med Apple Silicon.
- **Licens i webudgaven** — Licensoplysningerne gemmes nu i den enkelte browser, og licensen kontrolleres, før der regnes. Sammenligning med regneark viser en besked, hvis licensen mangler.

### Flere varmepumper i samme zone

- **Varmepumpe tilføjet i Be27 blev regnet med forkert varmeafgiver** — En varmepumpe, der er oprettet med "Tilføj varmepumpe", fik kun gemt de felter, brugeren selv havde udfyldt. For de manglende felter viste skemaet "Udeluft/Varmeanlæg", mens beregningen stille regnede med "Rumluft" som varmeafgiver, og for den manglende relative COP ved 50 % viste skemaet 0,8, mens beregningen brugte 0. Med en udeluftvarmepumpe til gulvvarme gav det en for høj COP og dermed for lavt elforbrug til varmepumpen (776 mod regnearkets 1012 kWh i eksemplet Parcelhus med ventilations- og udeluftvarmepumpe). Beregningen bruger nu de samme standardværdier, som skemaet viser.
- **Nye varmepumper gemmes med alle felter** — "Tilføj varmepumpe" skriver nu alle felter for rumopvarmning og varmt brugsvand med standardværdier, som Be27 altid har gjort, så filen også kan læses af ældre C++-baserede beregningskerner, der afviste den sparsomme fil.
- **Afkrydsningsfelt i stedet for minus foran andelen** — At en anden varmepumpe dækker resten af samme zone blev angivet med et minus foran "Andel af etageareal". Det angives nu med afkrydsningsfeltet "Anden varmepumpe dækker resten af zonen", og andelen vises altid positiv. Filformatet er uændret (fortegnet gemmes stadig), så Be18-filer og beregningskernen forstår det samme. Hjælpen er opdateret.
- **Sammenligning med regneark** — Et parcelhus med ventilationsvarmepumpe, udeluftvarmepumpe og el til varmt brugsvand sammenlignes nu automatisk med Be05-regnearkets RESULTAT-ark.

### Fejlrettelser i brugerfladen

- **Rotation kan angives fra -360 til 360°** — Grænsen -180 til 180° var alene en indtastningsgrænse; beregningen normaliserer alle vinkler modulo 360, og Be18 tillod 0 til 360°. Ved fokusskift blev fx 270° klemt ned til 180° og modellen ændret.
- **Skyggeforhold: "Vindueshul" er i procent, ikke meter** — Feltet var mærket "Lysning, m" med grænsen 0-10 m, mens kolonneoverskriften, modeldokumentet, Be18 og selve beregningen (knæk ved 10, 20 og 30 %) alle bruger procent. En Be18-fil med fx 14 % blev vist som fejl og klemt ned til 10 ved fokusskift. Feltet hedder nu "Vindueshul, %" med grænsen 0-100, og hjælpeteksten er rettet.
- **Tabelvisning: kolonnebredderne hoppede ved scroll** — Kolonnerne fulgte indholdet i de synlige rækker og skiftede bredde, hver gang der blev scrollet. Felterne har nu faste bredder pr. type (navn, valgliste, tal), så kolonnerne står stille. Gælder alle tabelsider.
- **Tabel- og kortvisning hakkede ved scroll** — Lange lister blev genopbygget for hvert scroll-trin, hvilket især var tungt i webudgaven. Lister under 200 rækker (60 kortrækker) vises nu fuldt ud én gang, så browseren scroller selv, og større lister genopbygges sjældnere. Gælder alle syv tabelsider og deres kortvisninger.
- **Tabelvisning skifter ikke længere til stablet mobilvisning på smalle skærme** — Tabellen blev stablet række for række på smalle skærme, hvilket gjorde den ulæselig. Tabellen beholder nu sine kolonner og scroller vandret; kortvisningen er fortsat valget til små skærme.

### Be18-filer med kølingsandel (E001)

- **Be18-feltet `cooling_frac` oversættes ved indlæsning** — Be18 gemte andelen med mekanisk køling som ét tal på bygningen; Be27 angiver mekanisk køling pr. ventilationszone. Programmet fjerner nu feltet, når en fil åbnes, og markerer zonerne: har bygningen ikke mekanisk køling (eller er andelen 0), fjernes feltet blot; er andelen 1, markeres alle zoner; er andelen en brøkdel, markeres alle zoner, og en meddelelse beder om at fjerne markeringen på de zoner, der ikke køles. Modellen markeres som ændret, så den gemmes i nyt format, og feltet skrives aldrig ved gem. Tidligere blev feltet bevaret ved gem, så en Be18-fil blev ved med at blive afvist af kernen (E001), selv efter zonerne var sat, og resultatsiden viste blot tomme faner.
- **Andelen med mekanisk køling udledes af zonerne** — Programmet læser ikke længere det gamle felt, men beregner andelen af zonernes arealer og flag som kernen gør. Feltet "Andel mek. køling" i regnearkssammenligningen er dermed skrivebeskyttet.
- **E001 udløses kun, når andelen reelt er tvetydig** — Kernen afviser nu kun filer med `0 < cooling_frac < 1`, hvor bygningen har mekanisk køling, og ingen zone bærer `mech_cooling`/`incl_in_cooling_frac`. Filer uden mekanisk køling, filer med andel 1 og filer, der allerede har zoneflag, beregnes. Tidligere blev fx en Be18-fil med 27 zoner og køling slået fra afvist, og det samme gjorde filer i nyt format, der stadig bar det gamle felt. Desktop-programmet, webudgaven og DLL'en bruger nu den samme kontrol.
- **Resultatsiden viser kernens afvisning** — Afviser kernen modellen (E001/E002), viser fanen Beregning nu koden og kernens forklaring i stedet for tomme faner, og for E001 en henvisning til Ventilation. Kernens tekst følger programmets sprog.
- **Webudgaven bruger samme kontrol** — Webudgavens beregning afviser nu de samme filer som kernen (E001) og melder E002, hvis modellen henviser til en klimadatafil, som webudgaven ikke kan læse; tidligere blev der stille regnet med referenceklimaet.

## Version 11.26.9.14

### Pakke-ændringer

- **Automatisk signering af DLL-pakken** — `Be27Eng.dll` (32-bit) og `Be27Engine.exe` signeres nu automatisk med Azure Artifact Signing som en del af pakningen, på samme måde som Be27-installationsprogrammet. Signaturnavnet er `Aalborg Universitet`; tidligere pakker var signeret som `Aalborg University`. Integrationer, der kontrollerer signaturens udsteder, skal opdateres til det nye navn (se `Aendringer_siden_11.26.9.14.md`).
- **Ingen ændringer i beregningskernen** siden 11.26.8.26. API, eksporterede funktioner og resultat-XML er uændrede.

### Be27-programmet

- **Nyt moderne temaudtryk** — Et nyt, roligere udtryk med nye ikoner kan vælges under temaindstillingerne; det gamle udtryk kan fortsat vælges.
- **Engelsk hjælp** — Hjælpen findes nu også på engelsk og følger programmets sprogvalg.
- **Hjælpetekster opdateret** — Hjælpen er gennemgået og udvidet, blandt andet for "Vis som tabel", import/eksport-knappen på tabelsiderne og fortryd-konflikter. Beregner-siden er fjernet fra hjælpen.
- **Sprogvalg** — Det valgte sprog markeres med en ramme, og der advares, hvis decimaltegnet i Windows ikke svarer til sproget.

## Version 11.26.8.26

### Fejlrettelser i brugerfladen

- **Andet elforbrug: store værdier blev skåret ned til grænsen** — Felterne "Udebelysning (dagslysstyret)" og "Særligt apparatur, i brugstiden" er absolut el-effekt i W for hele bygningen, men grænserne var sat, som om værdierne var pr. m² (0-100 og 0-200). Overskridelser blev ikke blot markeret røde: ved fokusskift blev værdien rettet ned til grænsen, så inddata reelt blev ændret i modellen. Eksempelmodellen for en administrationsbygning har 180 W udebelysning og 600 W apparatur og blev dermed skåret ned til 100 og 200 W. Grænserne er nu 0-1.000.000 W. Samtidig rettet: valideringsteksten for apparatvarme skrev "W/m²", og den engelske label for udebelysning skrev "W/m²" - begge er W.
- **Fjernvarmeveksler: forkert enhed på varmetabet** — Feltet "Varmetab fra veksler" var angivet i kW. Værdien er W/K, som i Be18. Beregningen har hele tiden brugt den som W/K (varmetabet ganges med temperaturdifferensen), og både modeldokumentet og valideringsteksten skrev W/K - kun feltets label var forkert. Gemte modeller er upåvirkede.

### Fejlrettelser i resultater

- **Resultatark: "Samlet dimensionerende varmetab"** — Tabellen viser bygningens dimensionerende varmetab, altså varmetabet ved de dimensionerende temperaturer, men overskriften sagde blot "Samlet varmetab, W/m²". Ordet "dimensionerende" er nu med. Tabel- og række-ID'er er uændrede.

### Nyheder

- **Nyt hjælpesystem med semantisk søgning** — Be27 har fået en indbygget hjælp, der åbnes med F1 eller ?-knappen i værktøjslinjen: 31 emnesider og 263 felthjælp-ankre, der dækker alle skemaer. Søgningen er semantisk og finder emner på betydning frem for ordlyd, så et spørgsmål formuleret i egne ord rammer det rigtige afsnit, selv om det ikke bruger skemaets ord. Sprogmodellen (multilingual-e5-small) kører **lokalt på maskinen** - ingen API-nøgle, ingen konto, og hverken søgetekst eller modeldata forlader computeren. Indekset over hjælpeteksterne er bygget på forhånd og følger med programmet; ved et opslag omsættes kun selve søgestrengen. Er modellen ikke hentet ned, falder søgningen tilbage til almindelig tekstsøgning, og resten af hjælpen virker uændret.
- **"Vis mig hvor"** — Fra et hjælpeemne kan man springe direkte til det felt, emnet handler om. Ligger feltet på en anden side, navigerer programmet derhen; ligger det i et sammenklappet panel eller på en inaktiv fane, foldes det ud først, og feltet fremhæves med et blink.
- **Felthjælpen er flyttet ind i panelet** — De gamle ?-ikoner ved hvert felt og deres popovers er væk. Hjælpen til et felt vises nu i hjælpepanelet sammen med resten af sidens emner, så man kan læse videre i sammenhængen i stedet for at lukke en boble og åbne den næste.
- **Hjælpen åbner på den side, man står på** — Hjælpepanelet åbnede på indholdsfortegnelsen. Det slår nu den aktuelle side op og viser sidens egne emner. Findes der ikke et hjælpedokument for siden, vises indholdsfortegnelsen som før.
- **Versionscheck ved opstart** — Be27 spørger nu `https://versions.build.dk/be/be27/latest-version.txt`, om der er udgivet en nyere version, og giver besked én gang pr. udgivelse. Om-siden viser din version over for den seneste, med en knap til at søge manuelt og et link til versionshistorikken. Checket kan slås fra under **Indstillinger → Opstart**. Det kører løsrevet fra opstarten og kan hverken forsinke eller afbryde den; svarer den kanoniske adresse ikke, forsøges GitHub Pages-adressen i stedet. Der sendes ingen oplysninger om bruger eller beregning - serveren ser kun IP-adressen, som ved ethvert andet websideopslag.

## Version 11.26.7.8

### Fejlrettelser i beregningsmodel (varmepumper)

- **Aftræks-varmepumper (udsugningsluft) gav for lavt elforbrug og forkert ydelse** — For en varmepumpe med kold side "Aftræk" (VpA) brugte motoren indblæsningstemperaturen (tilluft efter varmegenvinding) som fordampertemperatur i stedet for afkasttemperaturen. Det gav en for høj COP. Fordamperen bruger nu afkasttemperaturen `th − NyVgv·(th − Tu)` (som regnearket). Retter varmepumpens elforbrug og ydelse for alle Aftræk-typer (Aftræk–Rum, Aftræk–Indblæsning, Aftræk–Varmeanlæg). Eksempel Aftræk–Varmeanlæg: HP-elforbrug (Q281) 847 → 956 kWh (regneark 955,8), HP-ydelse (Q263/Q265) 2,55 → 2,13 MWh (regneark 2,13). Udeluft- og jordslange-varmepumper er uændrede.

### Fejlrettelser i resultater (elforbrug fordelt på brugsprofil)

- **Direkte elopvarmning indgik ikke i brugsprofilens rumopvarmning** — Rækken "Rumopvarmning" (`RESULTAT!Q343`) og dermed "Bygningsdrift"/"Samlet" (Q355/Q357/Q360/Q362) manglede den direkte elopvarmning, selvom den indgår i det samlede elbehov. Beregningen fulgte en ældre formel; det aktuelle regneark medregner den. Bidraget er nu tilføjet. Eksempel: rumopvarmning i profil (Q343) 1026 → 1149 kWh (regneark 1149,3).
- **Varmepumpens standby-el vises nu med 2 decimaler** — Rækkerne "Elbehov, stb. rumopvarmning"/"Elbehov, stb. VBV" (Q282/Q284) blev afrundet til hele kWh (17,52 → 18) og afveg dermed fra regnearket. De vises nu med 2 decimaler som regnearket. (Den beregnede værdi var korrekt; kun visningen ændres.)

### Nyheder

- **Ny energiramme: Renovering nulemissionsklasse** — Bygningsreglementet har en energiramme for eksisterende bygninger til nulemissionsniveau, som ligger mellem Renoveringsklasse 2 og Renoveringsklasse 1 (mere lempelig end klasse 1). SBST har gjort opmærksom på den i deres kommentarer til SBi-anvisning 213. Den er nu tilføjet under **Forudsætninger** (Konstanter/energirammer) og i **Nøgletal** på resultatsiden. Basis/areal: Bolig 63,0 / 2000, Andet 85,5 / 2000 (kWh pr. m²·år). For referencebygningen "Speciel bygning til Metodebeskrivelse" giver det 96,6 kWh/m²·år (svarer til regnearkets RESULTAT!R15).

## Version 11.26.6.9

### Fejlrettelser i beregningsmodel (erhverv / delvist benyttede bygninger)

- **Driftstid (fo) på ventilation indgik ikke** — Ventilationszoner med en driftstidsfaktor (`fo` < 1, fx en kantine der kun bruges en del af tiden) blev regnet med fuldt areal i ventilatorel, ventilationsvarmetab og kølebehov. Faktoren anvendes nu, så zonens effektive areal = areal × fo. I et kontoreksempel faldt ventilatorel fra 2347 → 1740 kWh (regneark 1748), og varmebehov/-tab matcher nu regnearket.
- **Køling fra overtemperatur var for høj (op til +71 % på erhvervsbygninger)** — Den natlige frikøling via ventilation indgik ikke i kølebehovsberegningen: nattens varmeledningsevne brugte dagluftstrømmen i stedet for natstrømmen, så natteventilationens køleeffekt reelt blev sat til nul. Beregningen bruger nu natstrømmen (`qvm_night`), hvilket svarer til regnearkets højere natledningsevne. Kontoreksempel: køling fra overtemperatur 680 → 393 kWh (regneark 396,5).
- **Specialbygning med udluftet zone: overtemperatur-køling faldt fejlagtigt til 0** — For en zone med dagudluftning men uden reel natventilation (`qvm_night` = 0) blev dagudluftningen fejlagtigt anvendt om natten, så rummet blev overkølet og kølebehovet forsvandt. Natventilationen bruger nu kun reel natstrøm; en zone uden natventilation står på grundventilation om natten. (Eksempel: overtemperatur-køling 0 → 62,3 kWh.)

### Fejlrettelser i resultater (sommerkomfort)

- **Solindfald rapporteres nu med bevægelig solafskærmning** — "Solindfald" og "Solindfald – maks." under sommerkomfort rapporteres nu med den bevægelige solafskærmning indregnet (samme værdi som selve temperatursimuleringen og regnearkets `Som_Temp`), i stedet for den geometriske værdi uden bevægelig afskærmning.

### Værktøjer

- **Sammenlign model: nyt konsistens-tjek for VBV-beholderens ladestyring** — En varmtvandsbeholder med en ladeeffekt angivet (> 0) men uden "Pumpe styret"/ladestyring markeres nu som en mulig inddata-fejl. Denne uoverensstemmelse fik kombi-pumpen til at køre hele året og overvurdere pumpe-el, men kunne ikke fanges af den almindelige celle-for-celle-sammenligning (regnearket har ingen separat "reguleret"-celle — reguleringen er underforstået af, at ladeeffekten er udfyldt).

## Version 11.26.5.28

### Be27-programmet

- Tilretning af desktop-versionen. Ingen ændringer i beregningskernen.

## Version 11.26.5.24

### Fejlrettelser i resultater

- **Elbehov pr. m² var ~13 % for høj på bygninger med opvarmet kælder** — Tabellen "Elbehov fordelt på brugsprofil (kWh/m²)" (rækkerne *Bygningsdrift*, *Andet elbehov* og *Samlet elbehov*) blev divideret med det opvarmede etageareal uden kælderbidrag. Regnearket (`RESULTAT!Q360-Q362`) deler med `Aeg = opvarmet areal + 0,5 × opvarmet kælder`. I et etagehuseksempel (Aeg = 1222,5 m²) gav det en konsekvent overskydning på ~13 %; tallene matcher nu regnearket.
- **"Energibehov, Varme" var den rene ydelse i stedet for forbrug minus udnyttet tab** — Rækken viste kedlens ydelse i stedet for kedlens forbrug minus det udnyttede tab, som regnearket bruger. Det undervurderede energibehovet i overgangsmånederne (april og oktober).

### Fejlrettelser i sommerkomfort-beregning

- **Forkert nævner i time-simuleringen af rumtemperaturen** — Den interne simulering af rumtemperaturen brugte en forkert formel, hvor rummets areal indgik i nævneren. Nævneren følger nu det aktuelle regneark. Påvirker køling fra overtemperatur og sommerkomfort-resultaterne.
- **Ventilationssetpunkt for sommerkomfort hævet fra 23 til 24 °C** — Den faste værdi for, hvornår sommerkomfort-simuleringen udlufter, er hævet fra 23 til 24 °C som i det aktuelle regneark. Den er ikke det samme som feltet "Udluftning / dagventilation".
- **Klimatabeller for skyggevirkning regenereret med fuld præcision** — Tabellerne var afrundet til 2 decimaler, hvilket gav små afvigelser i solindfald og rumtemperatur. Sommerkomfort-resultaterne matcher nu regnearket.

### Fejlrettelser i beregningsmodel

- **Pumper kørte hele året — også ved behovsstyret drift** — En kombi-pumpe (typen "Pumper behovsstyret (fx gulvvarme)") kørte konstant 8760 timer/år, så snart der var en cirkulationspumpe på en varmtvandsbeholder, uanset om beholderen var "Pumpe styret"/reguleret. Driftstiden følger nu varmebehovet og varmtvandsbeholderens regulerede pumpetimer som tilsigtet.
- **Sommer-aktiv solafskærmning gav forkert effekt i april og september** — For vinduer med negativ Fc (sommer-aktiv solafskærmning) anvendte overgangsmånederne april og september en forkert formel. Nu bruges en lineær overgang mellem vinter og sommer som i regnearket.
- **Skyggetabel for syd-sidefin var forskudt** — Tabellen for sideskygge mod syd (90°) blev læst forskudt én måned, så januar-værdien blev 0. Sydvendte vinduer med sideskygge fik derved for lavt solindfald om vinteren.

## Version 11.26.5.22

### Fejlrettelser i resultater

- **Virkningsgrad altid 0** — "Virkningsgrad" under "Kedel/fjernvarmeveksler, Varme" viste 0 i stedet for den korrekte værdi. En direkte fjernvarmeveksler med varmetab 0 viser nu korrekt.
- **Brændselsandel altid gas** — "Brændsel til opvarmning, andel" viste altid Gas = 1,00 uanset forsyningstype. Værdien følger nu kedlens brændselstype (gas/olie/biobrændsel) og er 0 for fjernvarme og elforsyning.
- **Manglende rækker under "Varmebehov (MWh)"** — Følgende rækker var altid 0 og afspejlede ikke modellens reelle indhold:
  - Gasstrålevarmere
  - Køling
  - I alt (manglede bidrag fra ovenstående)
- **Manglende rækker under "Rumopvarmning, Dækning af varmebehov"** — Følgende rækker var altid 0:
  - Brændeovne mm.
  - I alt (manglede bidrag fra brændeovne)
- **Korrekt opdeling af kedel/fjernvarme i rumopvarmning og varmtvand** — Rækken "Kedel/fjernvarme" under rumopvarmning beregnes nu mere præcist.

### Fejlrettelser i beregningsmodel

- **Supplerende rumvarme indgik ikke i beregningen** — Når der var sat flueben i "Suppl. el-opvarmning" eller "Brændeovne / gasstrålevarmere", blev disse bidrag slet ikke trukket fra varmebehovet før hovedforsyningen. Det er nu korrigeret, så supplementets dækning regnes med, før kedel/varmepumpe/solvarme aktiveres.
- **Arealandel for brændeovne** — Feltet for arealandel (`a_frac`) til brændeovne/gasstrålevarmere blev parset forkert; dækningsgraden virker nu som tilsigtet.
- **Kedel og fjernvarmeveksler — fuld EN 15316-model** — Kedlens og vekslerens virkningsgrad og tab beregnes nu efter den fulde CEN-model (EN 15316) med driftsperioder, standbytab og fuld-/dellast i stedet for en forenklet virkningsgrad.
- **Bygningens rotation anvendes nu på vinduer, solceller og solfangere** — Rotationen blev læst, men ikke lagt til orienteringen. Påvirker bygninger med en rotation forskellig fra 0.

## Version 11.26.5.9

### Fejlrettelser

- **Skyggetabeller** — Rettet fejl i opslag i skyggetabeller, der forhindrede beregning.

## Version 11.26.5.7

### Nyheder & Ændringer

- **Hurtigere beregning** — Beregningskernen er optimeret og kører nu hurtigere.
- **Versionsstempel på modelfiler** — Rodelementet `<BE05>` har nu en `version`-attribut, der angiver den Be27-version, der senest har gemt filen. Programmet afviser filer, der er gemt i en *nyere* version end den installerede, så ældre versioner ikke kan overskrive nyere modelfiler og dermed risikere at miste felter. Ældre filer (inklusive filer uden attributten, fx fra Be18) åbnes som hidtil.

### Fejlrettelser

- **Trådsikkerhed** — Rettet trådsikkerhed i beregningskernen.
- **Manglende resultater** — Rettet manglende resultater for rumtemperatur og varmt brugsvand.

## Version 11.26.4.29

### Pakke-ændringer

- **Selvstændig DLL** — `Be27Eng.dll` er nu en C# NativeAOT-bygget DLL og indeholder vejrdata indlejret. Følgende filer er fjernet fra distributionspakken:
  - `mfc140.dll`, `msvcp140.dll`, `vcruntime140.dll`, `vccorlib140.dll`, `concrt140.dll` — MSVC runtime kræves ikke længere
  - `StepXml7.dll` — XML-håndtering er nu indbygget
  - `DRY_2014-2023.dip` — referenceklimadata er indlejret i DLL'en

  `Be27Engine.exe` (kommandolinjeværktøjet) medfølger fortsat.
- **`lang`-parameteren** — I den C#-baserede kerne styrer `lang` kun sproget i diagnostikmeddelelser (bit 0: 0 = dansk, 1 = engelsk). Resultat-XML skrives altid på dansk med komma som decimaltegn.

### Klimadata

- **Indlejret reference-klima som standard** — Når modelfilens `BE06_CLIM/<dry>` er tom (eller mangler), bruger beregningskernen indlejret 2014–2023 referenceklima. Ingen `.dip`-fil kræves ved siden af DLL'en.
- **Brugervalgt klimafil** — Hvis `BE06_CLIM/<dry>` indeholder et filnavn (kun bart filnavn, fx `MyClimate.dip`), åbner kernen den fil i mappen ved siden af `Be27Eng.dll`.
- **Validering** — `.dry` (Be18-arv) er ikke understøttet og giver E002. Stier (`/`, `\`, `..`, absolutte stier) afvises.

## Version 11.26.3.20

### Fejlrettelser

- **ISO charset** — Fejl i tegnsæt (ISO-8859-1) i XML/HTML output er rettet; danske tegn (æ, ø, å, Å) vises nu korrekt.
- **DIP-fil finding** — Fejl ved åbning af vejrdata-fil (.dip) er rettet; filen findes nu korrekt uanset arbejdsmappe.
- **Manglende VE uden batteri** — Beregning af vedvarende energi uden batteri viste ingen resultater i visse konfigurationer; dette er nu rettet.
- **Negativ udladning for batteri** — Fejl hvor batteriets udladning kunne blive negativ er rettet.

### Ændringer

- **Breaking changes håndhævet** — To tilfælde medfører nu en beregningsfejl i stedet for at give stille forkerte resultater:
  - **E001** — Modelfil indeholder det forældede felt `cooling_frac` (bygningsniveaufraktion). Filen skal migreres; auto-migrering sker automatisk for de simple tilfælde (`cooling_frac = 0` eller `= 1` med én zone). Reglen er lempet i 11.26.9.28. Se `DiagnosticsAndBreakingChanges.html` for de gældende regler.
  - **E002** — Klimafil (`.dip`) mangler ved kørsel. `Be06Keys` og `Be06Res` blokerede tidligere ikke beregningen og returnerede stille forkerte resultater; dette er nu rettet.
- **Diagnostik** — `Be06Keys` og `Be06Res` returnerer nu en `<diagnostics>`-blok i output-XML, når kernen afviser modellen. Ved fejl returneres ingen resultattabeller — kun `<diagnostics>`-blokken. Se `DiagnosticsAndBreakingChanges.html` for XML-struktur og C#-eksempel på parsing.
- **Ændring af resultattabeller** — Tabellen `electricfactors` er omdøbt til `electricwithoutfactors`; ny tabel `electricwithfactors` er tilføjet. Rækkefølgen af outputtabeller er justeret.
- **Tabeller udskrives altid** — Alle 35 resultattabeller skrives nu i hver beregning, også når relevante data mangler (VE/batteri, sommertemperatur, brændsel, Ae=0). Fraværende data giver nul-værdier i rækkerne i stedet for udeladte tabeller, så strukturen er identisk på tværs af modeller. Dette gendanner adfærden fra ældre versioner.
- **Tilretning af nøgletalsberegning** — Fejl i beregnede nøgletalsværdier er rettet; tabellernes rækkefølge og layout er opdateret.
- **VE-allokering** — VE-produktion allokeres nu korrekt: først direkte til bygningens forbrug, derefter til øvrige forbrug, til sidst eksport til nettet.
- **Udvidet `lang`-parameter** — `lang`-parameteren i `Be06Keys` og `Be06Res` er nu et bit-flag, der tvinger outputsprog uanset hvad modelfilen angiver (gælder kun den tidligere C++-kerne; se 11.26.4.29):
  - `lang = 0` — Dansk (standard)
  - `lang = 1` — Engelsk
  - `lang = 2` — Dansk + tving dansk talformat (komma som decimaltegn)
  - `lang = 3` — Engelsk + tving engelsk talformat (punktum som decimaltegn)

  Bit 0 styrer sprog; bit 1 tvinger talformatet. Fejlmeddelelser i diagnostik-XML følger ligeledes det valgte sprog.

### Nye features

- **ID på tabeller og rækker** — Alle resultat- og nøgletalstabeller samt deres rækker har nu unikke ID'er i XML-outputtet, hvilket gør det nemmere at slå specifikke værdier op programmatisk.
- **ID-oversigter** — To nye HTML-referencefiler er inkluderet:
  - `Be27_key-id_oversigt.html` — oversigt over alle nøgletals-ID'er
  - `Be27_resultat-id_oversigt.html` — oversigt over alle resultat-ID'er
- **ID ved mouseover i HTML** — I HTML-rapportoutputtet vises tabel- og række-ID'er som tooltip ved mouseover, så det er let at finde det rigtige ID til brug i integrationer.
- **C# eksempel** — `RunCoreExample.cs` er inkluderet som eksempel på kald af `Be27Eng.dll` fra C# (.NET).
