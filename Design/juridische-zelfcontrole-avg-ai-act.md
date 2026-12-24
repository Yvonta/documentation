# Juridische zelfcontrole — Yvonta / Subworlds tegen de AVG en de EU AI-verordening

**Datum:** 24 december 2026
**Status:** zelfcontrole (optie B, besloten 2026-12-24, besluit 38). Dirk onderzoekt hierna optie A: een volledige review door een jurist. Die review blijft nodig vóór er families van buiten meedoen.

> **Dit is geen juridisch advies.** Dit document is een zelfcontrole door Muse, op basis van de ontwerpdocumenten van Yvonta/Subworlds en openbare bronnen over de AVG en de AI-verordening. Er is geen jurist naar gekeken. De oordelen hieronder zijn werkhypothesen om het ontwerp scherper te maken en de vragen voor de jurist voor te bereiden — niet meer dan dat.

**Gecontroleerde bronnen uit het eigen ontwerp:** `yvonta-afterlife-design.md` §3A.7, §7, §8, §9, §13, §19 en §20; `yvonta-decisions-all.md` besluiten 34–44, 49, 50, 52 en 53; `yvonta-brains-design-v2.md` §3 en §11. Waar het ontwerp zelf een spanning al benoemt, staat dat erbij — die eerlijkheid is een sterk punt richting de jurist.

**Oordelen:** *in orde* = het ontwerp zit op deze lijn goed; *risico* = het ontwerp botst mogelijk met de regel of laat een plicht onbenoemd; *gat* = de regel vraagt iets waar het ontwerp (nog) niets over zegt.

---

## 1. Toestemming als poort voor het klonen van iedereen

**De regel.** Iemands stem, gezicht, biografie en levensverhaal verwerken vraagt een grondslag (art. 6 AVG). Voor bijzondere persoonsgegevens — en stem- en gezichtsgegevens vallen daar snel onder, zie punt 2 — is dat in de praktijk uitdrukkelijke toestemming (art. 9 lid 2 sub a AVG). Toestemming moet vrij, specifiek, geïnformeerd en ondubbelzinnig zijn, en intrekken moet net zo makkelijk kunnen als geven (art. 7 AVG). Bij een overleden persoon kan die toestemming niet meer worden gegeven; dan werken nabestaandenrechten (punt 3).

**Wat het ontwerp doet.** Besluit Q3 (2026-12-23, optie D): iedereen mag klonen maken van iedereen, **mits toestemming en mits volgens de Europese regels**. Toestemming is de poort; de Europese regels zijn de buitenrand. De API houdt een `consent`-JSON op de kloonrij bij (§19 vraag 18), stewards mogen toestemming alleen versmallen, nooit verruimen (§7.1), en bij een kloon van een levende persoon zonder toestemming geldt: takedown op verzoek van de persoon, snel en zonder debat (§8).

**Oordeel: in orde, met één risico.** De lijn klopt met de wet. Het risico zit in de bewijslast: art. 5 lid 2 en art. 7 lid 1 AVG eisen dat de verwerkingsverantwoordelijke de toestemming kan *aantonen*. Een vinkje in een JSON-veld is dun bewijs als een ex-partner of een familielid de kloon betwist.

**Aanbeveling.** Leg bij de schepping vast: wie toestemming gaf, wanneer, waarvoor precies (stem, foto, biografie, gesprekken), en in welke vorm (ondertekend formulier of een opgenomen verklaring). De vingerafdruk uit punt 10 kan dit bewijs verankeren. En regel nu al wat er gebeurt bij intrekking: de kloon pauzeert direct, en verwijdering volgt de lijn van punt 5.

## 2. Stemvoorbeelden en gezichtsfoto's als biometrische gegevens

**De regel.** Biometrische gegevens die worden verwerkt om iemand uniek te identificeren zijn een bijzondere categorie persoonsgegevens (art. 4 sub 14 en art. 9 lid 1 AVG) en mogen alleen met uitdrukkelijke toestemming of een andere uitzondering uit art. 9 lid 2 worden verwerkt. Een stemvoorbeeld dat dient om déze stem na te maken, en een foto waaruit Womb een herkenbaar 3D-gezicht bouwt, zijn precies dat: verwerking ter identificatie/nabootsing van één uniek persoon. De Autoriteit Persoonsgegevens ziet stem- en gezichtsherkenning structureel in deze categorie.

**Wat het ontwerp doet.** Gandhi spreekt met een gekloonde stem (stemvoorbeeld als `voicesampleref`, TTS via Cortex/Chatterbox). Womb bouwt avatars uit foto's. Het ontwerp heeft hier al goede stukken: het stemvoorbeeld wordt alleen per sessie gecached en daarna gedropt (§19 vraag 24), de cloud-route staat standaard op `ownhardwareonly` en cloud is opt-in per persoon/steward (§13), en de geüploade foto wordt na het genereren niet bewaard tenzij de gebruiker dat zelf kiest (§13).

**Oordeel: risico.** De architectuur is zuinig, maar het ontwerp noemt de stem- en fotogegevens nergens als bijzondere persoonsgegevens met de bijbehorende zwaardere toestemming. "Consent" uit punt 1 dekt dit alleen als die toestemming uitdrukkelijk en specifiek óók over stem en gezicht gaat.

**Aanbeveling.** Maak stem en gezicht tot aparte, expliciete regels in de toestemmingsverklaring ("ik geef toestemming mijn stem na te maken / mijn gezicht als avatar te gebruiken"), los van de algemene kloon-toestemming. Bewaar het stemvoorbeeld versleuteld, alleen op eigen hardware, en log wie het wanneer heeft gebruikt. Voor de jurist: bevestigen dat het stemvoorbeeld als biometrisch gegeven telt, ook als het "alleen" voor synthese en niet voor herkenning wordt gebruikt.

## 3. Klonen van overleden personen — en wat er verandert bij levenden

**De regel.** De AVG geldt **niet** voor overleden personen (overweging 27 AVG). Dat betekent niet dat alles mag. In Nederland geldt het **portretrecht** (art. 19–21 Auteurswet): na overlijden kunnen de nabestaanden — ouders, echtgenoot/geregistreerd partner en kinderen (art. 25a Auteurswet) — zich verzetten tegen openbaarmaking van een portret als zij daarbij een redelijk belang hebben; bij een portret in opdracht is hun toestemming tot **tien jaar na overlijden** nodig (art. 20 Auteurswet). Daarnaast kunnen gegevens over een overledene tegelijk gegevens over levende nabestaanden zijn (een vrouw in de biografie, kinderen in een verhaal) — en dán geldt de AVG weer volledig. Voor **levende** personen geldt de AVG volledig, inclusief portretrecht bij leven en het recht zich tegen de kloon te verzetten.

**Wat het ontwerp doet.** De eerste wereld is Dirks eigen kring; publieke werelden fictionaliseren echte personen (Stefan Brandt, Brandon Cole). Het ontwerp kent een pause-on-family-objection-gedachte uit het oorspronkelijke voorstel, maar de gekozen lijn Q3-D ("iedereen van iedereen, met toestemming") zegt niet wiens toestemming telt als de persoon zelf overleden is en dus niets meer kan geven. De romantiekbeslissing (§19 vraag 19) laat romantiek toe tussen volwassen klonen en bezoekers, begrensd door het woordenfilter — bij een kloon van een overleden echte persoon is dat juridisch en ethisch een veel zwaardere combinatie dan het ontwerp daar benoemt.

**Oordeel: gat.** Het ontwerp behandelt "toestemming" alsof die altijd bij de persoon zelf te halen is. Voor de kern van het product — klonen van overledenen — is dat onmogelijk en moet de vervangende regel (nabestaanden, kring uit art. 25a, de tienjaarstermijn, bezwaarrecht van familie) expliciet worden ontworpen.

**Aanbeveling.** Ontwerp een overledenen-regime: wie mag namens een overledene toestemming geven (volg de kring van art. 25a Auteurswet), wat gebeurt er bij bezwaar van één nabestaande (voorstel uit het oude ontwerp was goed: pauze eerst, onderzoek daarna), en of romantiek met een kloon van een overleden echte persoon überhaupt kan — dat is een vraag voor de jurist én een eigen ontwerpbeslissing, geen detail. Voor levenden is het ontwerp scherper: eigen toestemming, eigen verzet, takedown zonder debat — dat staat er al.

## 4. Kinderklonen en kindbezoekers

**De regel.** Voor diensten die rechtstreeks aan een kind worden aangeboden, is toestemming van het kind zelf pas geldig vanaf **16 jaar** in Nederland (art. 8 AVG; Nederland heeft de grens niet verlaagd). Daaronder geeft de ouder/voogd toestemming. Het portretrecht kent geen leeftijd: toestemming voor een portret van een minderjarige komt van de ouders of voogd. De AI-verordening voegt daar sinds 2 december 2026 een hard verbod aan toe dat hier raakt: AI die niet-consensuele intieme beelden of kindermisbruikmateriaal genereert is verboden (art. 5, aangevuld door de Digital Omnibus) — het woordenfilter alleen dekt dat beeld-risico niet.

**Wat het ontwerp doet.** Besluit Q4 (2026-12-23, optie D): kinderklonen zijn toegestaan en kinderen mogen werelden bezoeken, met een verboden-woordenfilter dat ook voor volwassenen geldt. Filterbestuur (2026-12-24): één platformlijst per taal, beheerd door Yvonta; een wereld mag strenger, nooit losser. Bij een treffer wordt de zin tegengehouden en nooit uitgesproken of als gesproken tekst bewaard. Verder: `minage` als wereldregel, kindbezoekers alleen in familiewerelden met een voogd-lid aanwezig, klonen starten nooit zelf een privégesprek met een kind, en geen residente kinderklonen in publieke werelden (§8).

**Oordeel: risico.** De waarborgen in §8 zijn goed en concreet. Maar het ontwerp noemt nergens de 16-jaargrens van art. 8 AVG, noch wie namens een kind toestemming geeft voor een kinderkloon (per definitie: de ouders — ook als het kind overleden is, en dan kruist dit punt 3). Ook ontbreekt leeftijdsverificatie: hoe weet het platform dat een bezoeker 16+ is, of dat de aanwezige "voogd" echt de voogd is?

**Aanbeveling.** Neem in het ontwerp op: toestemming voor kinderklonen en kindbezoekers altijd via ouder/voogd, vastgelegd zoals in punt 1; kinderklonen standaard alleen in besloten familiewerelden; en een expliciete ontwerpregel dat romantiek/sexualiteit (§19 vraag 19) nooit geldt voor kinderklonen of tegenover kindbezoekers — het woordenfilter is daarvoor te smal als enige grens. Leeftijdsverificatie is een vraag voor de jurist (hoe zwaar moet die zijn voor een besloten familieproduct?).

## 5. "Ervaringen worden nooit gewist" tegenover het recht op vergetelheid

**De regel.** Een betrokkene heeft recht op wissing van zijn persoonsgegevens (art. 17 AVG), onder meer als de gegevens niet langer nodig zijn of de toestemming wordt ingetrokken. Er zijn uitzonderingen (art. 17 lid 3), maar "ons product is zo ontworpen dat het niet kan" is er geen van. Ook gelden inzage (art. 15) en de informatieplicht (art. 13/14): iemand moet kunnen weten dát en wát er over hem wordt bewaard.

**Wat het ontwerp doet.** Dit is de hardste lijn van het hele ontwerp, en het ontwerp is er eerlijk over (§9.2 noemt het zelf "an honest tension" en zet het op de lijst voor deze review): het geheugen van een kloon kan niet worden uitgezet, er is geen endpoint om te lezen of te wissen wat een kloon zich van een bezoeker herinnert, en gedachten/ervaringen worden nooit verwijderd (Brains §11 besluit 3). Onderscheid dat het ontwerp wel maakt: de **bronpersoon** (wiens leven de kloon voortzet) is meestal overleden — daarvoor geldt de AVG niet (punt 3). Maar de **bezoekers** leven: wat een bezoeker tegen de kloon zegt, wordt als ervaring opgeslagen in een versleutelde database en is wél persoonsgegeven van die bezoeker. Daar zit de botsing, precies en alleen daar.

**Oordeel: risico — de grootste van deze controle.** Voor gegevens van de overleden bronpersoon is "nooit wissen" juridisch verdedigbaar. Voor uitingen van levende bezoekers botst het frontaal met art. 15 en 17 AVG: de bezoeker kan niet inzien wat de kloon van hem bewaart en kan het niet laten wissen. De uitzondering "huishoudelijk gebruik" (art. 2 lid 2 sub c AVG) kan een familie die onderling praat deels dekken, maar niet het platform dat dit als dienst aanbiedt — en zeker niet zodra er buitenstaanders, publieke werelden of betaling bij komen.

**Aanbeveling.** Splits de regel in tweeën en ontwerp dat expliciet: (a) het leven van de bronpersoon — nooit wissen, dat is de kern van het product; (b) bezoekersuitingen — ontwerp een minimale vorm van inzage en wissing, bijvoorbeeld: op verzoek van een bezoeker kan de kloon diens ervaringen laten vervagen tot een anonieme samenvatting, of kan een hele bezoekersrelatie worden verwijderd door de kloon zelf te laten "vergeten wie dit was", zonder dat een mens meeleest. Of dat technisch en conceptueel kan zonder de harde lijn te breken, is een ontwerpvraag — maar de vraag moet gesteld en beantwoord zijn vóór buitenstaanders meedoen. De drempeltekst (§9.2: "klonen onthouden gesprekken, zoals mensen") helpt als informatie, maar vervangt geen recht. Dit is dé vraag voor de jurist (optie A).

## 6. AI-verordening: transparantie — weten dat je met een AI praat

**De regel.** Artikel 50 van de AI-verordening (Verordening (EU) 2024/1689) geldt sinds **2 augustus 2026** en is níet uitgesteld door de Digital Omnibus. Kernplichten: (lid 1) wie een AI-systeem aanbiedt dat rechtstreeks met mensen interageert, moet zorgen dat mensen weten dat ze met een AI praten, tenzij dat voor een redelijk geïnformeerde persoon overduidelijk is; (lid 2) gegenereerde audio/tekst moet machine-leesbaar gemarkeerd zijn als kunstmatig gegenereerd; (lid 4) wie een **deepfake** publiceert — beeld, audio of video die op een echte persoon lijkt en authentiek zou kunnen lijken (art. 3 sub 60) — moet openbaar maken dat de inhoud kunstmatig is; bij evident fictief/artistiek werk mag die melding zo licht dat ze het werk niet bederft; (lid 5) de informatie moet duidelijk en uiterlijk bij de eerste interactie worden gegeven. Boetes voor art. 50-overtredingen lopen tot €15 miljoen of 3% van de wereldwijde omzet (art. 99).

**Wat het ontwerp doet.** De hele productbelofte is dat de kloon niet van de echte persoon te onderscheiden is — dat is precies wat art. 50 aan banden legt. Het ontwerp heeft wel degelijk transparantiestukken: de drempel bij binnenkomst (§5: bezoekers worden gewaarschuwd, o.a. dat een kloon die om geld vraagt een storing is), zichtbaar luisteren/meeschrijven via een opname-indicator (§13), en de herkomstvingerafdruk waarmee een bezoeker kan zien waarop de kloon gebouwd is en wie de steward is (§20 punt 7). Voor publieke werelden bestaan de gefictionaliseerde klonen (Stefan Brandt, Brandon Cole: fictief, en de biografie zegt zelf dat hij fictief is).

**Oordeel: risico.** Binnen een besloten familiehuis, waar iedereen weet wie de kloon is, is de "overduidelijk"-uitzondering van lid 1 waarschijnlijk verdedigbaar. Maar het ontwerp legt nergens vast dát er bij elke eerste interactie een duidelijke melding is, en voor publieke werelden en voor audio/video die de wereld verlaat (opnames, de wereldnieuws-feed) geldt lid 4 voluit: een gekloonde stem van een echte persoon ís een deepfake in de zin van de verordening zodra hij buiten de familiekring als echt kan overkomen. Markering van gegenereerde audio (lid 2) ontbreekt volledig in het ontwerp.

**Aanbeveling.** Ontwerp de melding als productregel: bij het betreden van een wereld en bij de eerste interactie met een kloon staat er, in de taal van de bezoeker, dat dit een AI-kloon is, van wie, en wie de steward is (de herkomstvingerafdruk uit punt 10 levert de inhoud al). Voor publieke werelden en alles dat de wereld uit gaat: een zichtbare "AI-kloon"-aanduiding bij de avatar en een machine-leesbare markering op geëxporteerde audio/video. Houd de gefictionaliseerde klonen strikt gescheiden van echte-persoonsklonen in de presentatie — fictie mag lichter gelabeld, een echte oma niet.

## 7. Het emotiesysteem van Brains — en de emoties van bezoekers

**De regel.** De AI-verordening verbiedt sinds 2 februari 2025 het afleiden van emoties van personen op de werkvloer en in het onderwijs (art. 5 lid 1 sub f), op basis van biometrische gegevens (definitie emotieherkenningssysteem: art. 3 sub 39). Buiten die contexten is emotieherkenning uit biometrie in beginsel **hoog-risico** (Bijlage III, punt 1 sub c; verplichtingen vanaf 2 december 2027) en geldt sinds 2 augustus 2026 een informatieplicht voor wie eraan wordt blootgesteld (art. 50 lid 3). Boetes op art. 5-verboden: tot €35 miljoen of 7% van de omzet.

**Wat het ontwerp doet.** Het emotiesysteem van Brains (§3) is een Plutchik-model van de **eigen** toestand van de kloon: appraisal van gebeurtenissen zoals de kloon die waarneemt, om zijn eigen gevoel, stemming en gedrag te sturen. Naar bezoekers toe is Brains tekst-eerst: menselijke spraak wordt één keer getranscribeerd en als **tekst** aan de kloon geleverd; Brains krijgt geen PCM, geen prosodie, geen gezichtsbeelden. Emotie in de stem is bewust tekst-only gehouden (Brains §11 besluit 9). De kloon kan uit iemands *woorden* opmaken dat die verdrietig klinkt — zoals een mens dat uit een brief opmaakt — maar er is geen systeem dat uit stem, gezicht of lichaamshouding van een bezoeker emoties afleidt.

**Oordeel: in orde, met een waakpunt.** Zoals ontworpen valt dit buiten de definitie van emotieherkenning (geen afleiding uit biometrische gegevens) en dus buiten het verbod en de hoog-risico-categorie. Het waakpunt: de grens is dun zodra er ooit prosodie, stemanalyse of camera bij komt — bijvoorbeeld als een toekomstige client de bezoeker filmt of als Cortex meer met de stem zou doen dan transcriberen. Ook de gedeeltelijke transcripten tijdens het spreken (§19 vraag 23) veranderen hier niets aan: dat blijft tekst.

**Aanbeveling.** Leg deze grens als ontwerpregel vast ("geen emotie-afleiding uit biometrische gegevens van bezoekers, ooit"), zodat een latere bouwer hem niet per ongeluk overschrijdt. En benoem in de bezoekersinformatie dat de kloon een eigen emotiemodel heeft — dat voorkomt ook het misverstand dat de kloon de bezoeker "doorziet".

## 8. De god per wereld die alles ziet en hoort — en zijn wereldnieuws

**De regel.** Dataminimalisatie en doelbinding (art. 5 lid 1 sub b en c AVG): verwerk niet meer dan nodig is voor het doel. Systematische monitoring op grote schaal kan een gegevensbeschermingseffectbeoordeling (DPIA, art. 35 AVG) verplicht maken. Wat een toezichthouder publiceert (hier: het wereldnieuws als RSS-feed via de API) is een verstrekking/publicatie van persoonsgegevens als er levende personen in herkenbaar zijn.

**Wat het ontwerp doet.** Besluit 53: per wereld één AI-god die alles in zijn wereld ziet en hoort — ook in gesloten kamers — maar geen gedachten kan lezen; een wetboek dat bewoners én de god bindt; toezicht door de systeembeheerder (nu Dirk). Wetboek en wereldnieuws leven in de API bij de wereld, en het wetboek bepaalt wat nieuws is (besluit 2026-12-23). Het nieuws gaat over wereldgebeurtenissen, nooit over gedachten. Dit staat in spanning met §13 van hetzelfde ontwerp, waar een gesloten deur juist "een privacygarantie, geen metafoor" is: voor de god geldt die deur niet.

**Oordeel: risico.** "Alles zien en horen" is het tegenovergestelde van dataminimalisatie, en het ontwerp motiveert de noodzaak alleen vanuit handhaving van het wetboek. Gesloten kamers die voor de god open zijn, moeten bezoekers dus expliciet weten — anders is de privacybelofte van §13 misleidend. De RSS-feed is het tweede risico: "gebeurtenissen" in een familiewereld gaan vrijwel altijd over herkenbare levende mensen, en een feed is publicatie naar buiten de wereld.

**Aanbeveling.** Versmal waar kan: laat het wetboek per wereld bepalen welke ruimtes de god ziet (bijv. nooit de stille kamer), log elke inzage van de god in het audit-log, en zet in de drempeltekst expliciet dat de god van deze wereld alles ziet en hoort behalve gedachten. Voor het nieuws: standaard alleen gebeurtenissen zonder herkenbare levenden, of pas publiceren na een controle; namen van bezoekers horen er niet in thuis. Een DPIA voor de god + publieke werelden is een vraag voor de jurist.

## 9. Het einde-van-de-dienst-covenant: volledige export inclusief sleutel

**De regel.** Dataportabiliteit (art. 20 AVG) geeft betrokkenen recht op hun gegevens in een gestructureerd, gangbaar, machine-leesbaar formaat — voor gegevens die zij zelf hebben verstrekt en die op toestemming/contract worden verwerkt. Beveiliging van de verwerking (art. 32 AVG) eist passende maatregelen; een export die iemands complete kloon inclusief decryptiesleutel bevat, is ongeveer het gevoeligste pakket dat er bestaat.

**Wat het ontwerp doet.** §20 punt 3 (2026-12-23): bij stoppen van de dienst krijgt elke steward ruim van tevoren bericht en een **volledige export** van de kloon — database plus de geheugensleutel via de escrow — zodat de kloon elders kan worden voortgezet. Brains §11 besluit 10 regelt de escrow zelf: de sleutelbackup ligt bij de maintainer, apart van elke database-backup, met een schriftelijke escrowregel bij de schepping die benoemt welke steward de sleutel mag herstellen, en niemand anders. Gewone export is daarnaast al een recht in het ontwerp (§7.2: open formaten, ook na opzegging nog een respijtperiode).

**Oordeel: in orde, met een beveiligingsrisico.** Het covenant is sterker dan art. 20 eist en past bij het product. Het risico is de keerzijde: database + sleutel samen ís de persoon. Wie dat pakket onderschept of bij de verkeerde steward bezorgt, heeft alles. De escrowregel bestaat, maar de overdracht zelf (hoe wordt de steward geïdentificeerd, hoe reist het pakket, hoe lang blijft het downloadbaar) is niet ontworpen.

**Aanbeveling.** Ontwerp de overdracht als een eigen protocol: export alleen na sterke identiteitscontrole van de steward, versleuteld aangeboden, sleutel en database via gescheiden kanalen, korte downloadtermijn, en een bevestiging + intrekkingsmogelijkheid. Leg in het covenant ook vast wat er gebeurt als de steward zelf is overleden of onbereikbaar is (terugkoppeling naar de successieregel van §7.1). Voor de jurist: of het covenant als contractuele toezegging aan stewards moet worden vastgelegd, niet alleen als ontwerpbelofte.

## 10. Herkomstvingerafdruk van bronmateriaal en toestemming

**De regel.** Verantwoordingsplicht (art. 5 lid 2 AVG): de verantwoordelijke moet naleving kunnen *aantonen*. Verwerkingsregister (art. 30 AVG) en aantoonbare toestemming (art. 7 lid 1) horen daarbij.

**Wat het ontwerp doet.** §20 punt 7 (2026-12-23): herkomst wordt vastgelegd en ondertekend — bronmateriaal en toestemming krijgen bij de schepping een vingerafdruk; een bezoeker kan zien dat de kloon daarop is gebouwd en wie de steward is. Het ontwerp logt bovendien stewardacties in een audit-`log` (§7.1) en houdt consent als JSON op de kloonrij bij.

**Oordeel: in orde.** Dit is precies het soort maatregel dat art. 5 lid 2 bedoelt: het maakt de keten bronmateriaal → toestemming → kloon controleerbaar zonder de inhoud zelf breder te verspreiden. Het ondersteunt ook punt 1 (bewijs van toestemming) en punt 6 (de bezoeker ziet waarop de kloon gebouwd is).

**Aanbeveling.** Maak de vingerafdruk deel van een klein verwerkingsregister per kloon: bronmateriaal (vingerafdruk + soort), toestemming (wie, wanneer, waarvoor, vingerafdruk van het bewijsstuk), steward en successeur, en elke export/verwijdering. Dan dekt één mechanisme art. 5 lid 2, art. 7 lid 1 en art. 30 tegelijk. Let op dat het bewijsstuk zelf (bijv. een ondertekend formulier met naam en handtekening) weer persoonsgegevens bevat — bewaar het versleuteld en alleen toegankelijk voor wie een betwisting moet kunnen beslechten.

## 11. Wie is hier eigenlijk de verwerkingsverantwoordelijke?

**De regel.** De verwerkingsverantwoordelijke (art. 4 sub 7 AVG) bepaalt doel en middelen en draagt de plichten: grondslag, informatie, beveiliging, verwerkersovereenkomsten (art. 28) met wie in opdracht verwerkt, en aansprakelijkheid (art. 82). In een familiewereld zijn er minstens drie kandidaten: **Yvonta** (platform, API, voorwaarden), de **wereldeigenaar** (zet regels, nodigt leden uit, kan de wereld pauzeren/verwijderen — besluit 50) en de **steward** (beheert de kloon, mag exporteren/verwijderen — §7.1), terwijl de **maintainer** betaalt en de API-sleutel houdt. De huishoudelijke exceptie (art. 2 lid 2 sub c) kan een familie voor haar eigen onderlinge gebruik deels buiten de AVG plaatsen, maar niet het platform dat de middelen levert en de regels zet.

**Wat het ontwerp doet.** Het ontwerp verdeelt de *bevoegdheden* zorgvuldig (eigenaar mag alles behalve de klonen aanraken; steward beheert de kloon; de kloon zelf heeft een volwaardig "nee", §20 punt 4) maar benoemt nergens wie juridisch de verantwoordelijke is en wie verwerker. Ook de verhouding tot externe verwerkers is maar half benoemd: cloud-AI (Grok/ElevenLabs) is opt-in en uitzonderlijk (§13), maar zodra `consentcloud=allow` aanstaat, verlaat bezoekersspraak het eigen systeem — wie is dan verwerker, en is er een verwerkersovereenkomst?

**Oordeel: gat.** Dit is geen ontwerpdetail maar de fundering: bijna elke plicht uit de vorige tien punten landt bij "de verantwoordelijke", en zolang niet vastligt wie dat is — per rol en per situatie (besloten familiehuis, publieke wereld, Marlon-achtige constructie op andermans systeem) — kan niemand die plichten echt dragen.

**Aanbeveling.** Niet zelf definitief invullen: dit is de eerste vraag voor de jurist (optie A). Wat het ontwerp wél al kan doen: de feitelijke rolverdeling zo scherp mogelijk opschrijven (wie bepaalt wat, wie ziet wat, wie betaalt, wie kan verwijderen — dat staat er grotendeels al) en per wereldtype een kandidaat-model klaarleggen, bijvoorbeeld: Yvonta verantwoordelijke voor platform en accounts; de wereldeigenaar (mede-)verantwoordelijke voor zijn wereld; stewards handelend namens de familie. Tot de jurist dit heeft bevestigd, geen families van buiten aansluiten — dat was ook de oorspronkelijke afspraak bij besluit 38.

---

## Bronnen

- AI-verordening, Verordening (EU) 2024/1689, art. 3 sub 39 en 60, art. 5 lid 1 sub f, art. 50, art. 99, art. 113; Digital Omnibus, Verordening (EU) 2026/1744 (hoog-risico-termijnen verschoven, art. 50 ongemoeid; nieuwe art. 5-verboden per 2 december 2026). Samengevat en geverifieerd 2026-12-24 via: [Article 50 — nestlab.tech](https://nestlab.tech/blog/eu-ai-act-article-50-transparency-obligations), [Article 50 timeline — veritome.eu](https://veritome.eu/article-50), [Emotion recognition at work — der-ki-auditor.de](https://der-ki-auditor.de/en/insights/emotion-recognition-workplace-ban/), [Emotion recognition ban — praxikon.com](https://www.praxikon.com/en/posts/emotion-recognition-workplace-ban-ai-act).
- AVG: art. 2 lid 2 sub c, art. 4 sub 7 en 14, art. 5, art. 6, art. 7, art. 8 (Nederland: 16 jaar), art. 9, art. 13–15, art. 17, art. 20, art. 28, art. 30, art. 32, art. 35, overweging 27 (overledenen).
- Auteurswet: art. 19–21 (portretrecht), art. 20 (portret in opdracht; nabestaanden tot tien jaar na overlijden), art. 25a (kring van nabestaanden: ouders, echtgenoot/geregistreerd partner, kinderen). Zie o.a. [portretrecht — liaiseadvocaten.nl](https://www.liaiseadvocaten.nl/rechtsgebieden/portretrecht/) en [nabestaanden en de Wet versterking auteurscontractenrecht — devos.nl](https://www.devos.nl/nl/nieuws/auteursrechten-nabestaanden-wet-versterking-auteurscontractenrecht).

---

## Zeker in orde

- **Toestemming als poort** (Q3-D): niemand klonen zonder toestemming, Europese regels als buitenrand; stewards mogen toestemming alleen versmallen, nooit verruimen.
- **Zu
...[truncated 4965 chars]