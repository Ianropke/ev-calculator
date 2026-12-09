# 📄 GLOBAL_CODE_QA.md – Projektlæringer & Kvalitetssikringsanalyse

Dette dokument samler en grundig analyse af hele chat-forløbet, kildekoden, beslutningsprocesserne og nøglelæringerne fra udviklingen af **Ladeberegneren** (EV Charging Cost Calculator).

---

## 1. Projekt-overblik & Brugerkontekst

* **Formål**: At bygge en avanceret, visuel og brugervenlig dansk webapplikation, som evaluerer den mest økonomiske og praktiske ladeløsning for en elbilsejer (Clever One vs. Serviceaftaler vs. E.ON Drive Plus vs. Pay-As-You-Go / Spotpris).
* **Specifik Brugerprofil**:
  * **Bilmodel**: BMW iX1 (eDrive20) med det mindre batteri (**64,7 kWh** nettopakke & **16,8 kWh/100 km** WLTP-forbrug).
  * **Bopæl & Infrastruktur**: Frydenhøjparken 247, Hvidovre. Ingen mulighed for hjemmeopladning (0% hjemme, 90% offentlig lynladning, 10% arbejdsopladning).
* **Teknologistak**: Next.js (App Router, TypeScript), Tailwind CSS, Recharts, Vitest, Energi Data Service API (DayAheadPrices), Vercel.

---

## 2. Kronologisk Analyse af Chat-forløbet & Udviklingsfaserne

### Fase 1: Grundlæggende Arkitektur & API-migration
* **Udfordring**: Energi Data Service har udfaset det ældre dataset `Elspotprices`.
* **Læring**: For at sikre stabil og fremtidssikret dataindhentning skal man altid verificere live API-endpoints. Endpointet blev opdateret til `DayAheadPrices` (`PriceArea: DK2`), og MWh-priser blev korrekt omregnet til DKK/kWh med caching (revalidate 3600s) og fallback (0.85 DKK/kWh).

### Fase 2: Port-håndtering & Lokalt Udviklingsmiljø
* **Udfordring**: Standardporten `3000` var optaget af en eksisterende applikation (*Friendsync*), hvilket forårsagede forbindelsesfejl for brugeren.
* **Læring**: Når en lokal udviklingsserver startes i et fler-projekt miljø, skal man eksplicit angive en ledig port (fx `npm run dev -- -p 3080`) og kommunikere den eksakte portadresse til brugeren.

### Fase 3: Køretøjsspecifikationer & Transparens i UI
* **Brugerbehov**: Specifikke data for den nyeste BMW iX1 eDrive20.
* **Læring**: Tekniske antagelser skal gøres synlige i brugerfladen. Der blev tilføjet et fremhævet informationsbadge øverst i `InputForm`: *"🚗 Forudindstillet til BMW iX1 (eDrive20): 64,7 kWh batteri & 16,8 kWh/100 km forbrug (WLTP)"*.

### Fase 4: Udvidelse til Rigtige Danske Lademarked-modeller
* **Udfordring**: En simpel binær sammenligning (Clever vs. PAYGO) giver ikke et retvisende billede af det danske marked.
* **Læring**: Beregningsmotoren blev udvidet fra 2 til 4 reelle markedskategorier:
  1. **Clever One**: Fast månedlig abonnement (Flatrate).
  2. **Pay-As-You-Go / Spotpris**: Ren forbrugsafregning uden abonnement.
  3. **Serviceaftale med afgiftsrefusion (Spirii/OK/Looad)**: Lavt månedligt gebyr (79 kr.) + skatte-elafgiftsrefusion.
  4. **E.ON Drive Plus**: Abonnementsrabat på offentlige DC-lynladere (99 kr./md + 3,45 kr./kWh).

### Fase 5: Geografisk Netværksanalyse (Frydenhøjparken 247)
* **Brugerbehov**: Økonomi er kun halvdelen af beslutningen; tilgængelighed af ladestandere i nærområdet er afgørende.
* **Læring**: Tilføjede komponenten `LocalChargingInfo.tsx`, som kortlægger de konkrete ladestandere omkring Frydenhøjparken i Hvidovre:
  * **Hvidovre C (Clever)**: 300 kW ultra-lynlader (3,0 km) – gør Clever One yderst praktisk.
  * **Friheden Station (Spirii)**: 22 kW AC-lader (1,7 km) – oplagt til Serviceaftaler.
  * **Hvidovre Torv 11 (E.ON)**: 50 kW hurtiglader (3,1 km).
  Der blev bygget et stjerne-scorecard, som opvejer økonomi mod fysisk bekvemmelighed.

### Fase 6: Prisstigninger 2026 & Dynamisk Abonnementslogik
* **Markedsændring**: Clever offentliggjorde prisstigninger gældende fra sept 2026 (Clever One u/ladeboks steg til 999 kr./md. og m/ladeboks til 849 kr./md.).
* **Læring**: Beregningslogikken blev gjort dynamisk, så slideren for hjemmeopladning automatisk justerer Clevers abonnementspris (0% hjemme = 999 kr./md., >0% hjemme = 849 kr./md.). Dette afslørede, at **E.ON Drive Plus** (ca. 968 kr./md.) faktisk vinder over Clever One (999 kr./md.) ved 90% udeladning!

### Fase 7: UX, Graf-læsbarhed & Dansk Sprogtilpasning ("Af-AI'sering")
* **Udfordring**: Hover-afhængige grafer og stiv, maskinoversat "AI-dansk".
* **Læring**:
  * **Graf-UX**: Tilføjede `<LabelList>` i Recharts søjlediagrammet, så de eksakte månedlige kronebeløb vises direkte oven over søjlerne uden krav om hover.
  * **Sprog & Tone**:
    * Overskrift ændret fra engelsk "EV Cost Calc." til **"Ladeberegneren"**.
    * Engelsk særskrivning rettet: "Breakeven Punkter" -> **"Breakeven-punkter"**, "Super hurtig" -> **"Superhurtig"**.
    * Perspektiv ændret fra 3. person ("i hendes nærområde") til direkte 2. person (**"i dit nærområde"**).

### Fase 8: Test-Suite (11 Omfattende Use Cases)
* **Læring**: Implementerede en 11-punkts testmatrix i `calculator.test.ts` med Vitest for at garantere matematisk korrekhed i alle scenarier (lav/høj kørsel, 0% vs 100% hjemmeladning, ingen breakeven osv.).

---

## 3. Oversigt over de 11 Test Use Cases (`calculator.test.ts`)

| # | Use Case Beskrivelse | Forventet Resultat | Status |
|---|---|---|---|
| **1** | Månedligt kWh-forbrug | (20.000 km / 100) * 18 / 12 = **300 kWh/md** | ✅ PASSED |
| **2** | Clever One omkostning (Baseline) | 849 kr. + (240 kWh * (1.75 - 1.10)) = **1.005 kr./md** | ✅ PASSED |
| **3** | Pay-As-You-Go omkostning | (240 * 1.75) + (45 * 4.50) = **622,50 kr./md** | ✅ PASSED |
| **4** | Serviceaftale omkostning | 79 kr. + (240 * (1.75 - 0.95)) + (45 * 4.50) = **473,50 kr./md** | ✅ PASSED |
| **5** | E.ON Drive Plus omkostning | 99 kr. + (240 * 1.75) + (45 * 3.45) = **674,25 kr./md** | ✅ PASSED |
| **6** | Identifikation af billigste model | Serviceaftale identificeres som billigst | ✅ PASSED |
| **7** | Breakeven Clever vs PayGo | Skæringspunkt beregnes; A dyrere før, billigere efter | ✅ PASSED |
| **8** | Breakeven Clever vs Serviceaftale | Skæringspunkt beregnes korrekt | ✅ PASSED |
| **9** | Ingen Breakeven | Returnerer `null` ved 100% arbejdsopladning (parallelle kurver) | ✅ PASSED |
| **10**| Lav-kilometer scenarie (5.000 km/år) | Variable modeller (Service/PayGo) slår fladpris abonnementer | ✅ PASSED |
| **11**| Høj-kilometer u/hjemmeladning (35k km) | Clever One vinder over variabel ladning ved høj lynopladning | ✅ PASSED |

---

## 4. Relevante Kildefiler i Projektet

* 📄 **[`src/lib/calculator.ts`](file:///Users/ianropke/.gemini/antigravity/scratch/ev-calculator/src/lib/calculator.ts)** – Ren beregningsmotor for alle 4 lade-modeller og breakeven-logik.
* 📄 **[`src/lib/calculator.test.ts`](file:///Users/ianropke/.gemini/antigravity/scratch/ev-calculator/src/lib/calculator.test.ts)** – Vitest testsuite med 11 anvendelsesscenarier.
* 📄 **[`src/lib/api.ts`](file:///Users/ianropke/.gemini/antigravity/scratch/ev-calculator/src/lib/api.ts)** – Energinet `DayAheadPrices` API integration.
* 📄 **[`src/components/Dashboard.tsx`](file:///Users/ianropke/.gemini/antigravity/scratch/ev-calculator/src/components/Dashboard.tsx)** – Hovedkomponent med tilstandsstyring og overordnet layout.
* 📄 **[`src/components/InputForm.tsx`](file:///Users/ianropke/.gemini/antigravity/scratch/ev-calculator/src/components/InputForm.tsx)** – Interaktiv formulardel med slidere, BMW iX1-badge og dynamiske pris-skift.
* 📄 **[`src/components/ResultsDisplay.tsx`](file:///Users/ianropke/.gemini/antigravity/scratch/ev-calculator/src/components/ResultsDisplay.tsx)** – Dynamisk vinderbanner og rangering af alle 4 udbydere.
* 📄 **[`src/components/CostComparisonChart.tsx`](file:///Users/ianropke/.gemini/antigravity/scratch/ev-calculator/src/components/CostComparisonChart.tsx)** – Recharts søjlediagram med direkte DKK-værdietiketter.
* 📄 **[`src/components/BreakevenChart.tsx`](file:///Users/ianropke/.gemini/antigravity/scratch/ev-calculator/src/components/BreakevenChart.tsx)** – Multi-linje skæringsdiagram.
* 📄 **[`src/components/LocalChargingInfo.tsx`](file:///Users/ianropke/.gemini/antigravity/scratch/ev-calculator/src/components/LocalChargingInfo.tsx)** – Geografisk netværksanalyse for Frydenhøjparken 247, Hvidovre.

---

## 5. Konklusion & Generelle Best Practices for Fremtidige Projekter

1. **Domænespecifik Præcision**: Beregninger i komplekse forbrugsdomæner (som elbilopladning og elafgifter) skal tage højde for de faktiske markedsvilkår (f.eks. om ladeboks er inkluderet, og hvilke lynladepriser der gælder).
2. **Kulturel & Sproglig Kvalitet**: Undgå direkte engelske låneord eller AI-genererede særskrivninger. Et naturligt, professionelt sprog på brugernes eget modersmål øger troværdigheden markant.
3. **Geografisk Kontekstualisering**: Økonomiske værktøjer bør parres med fysisk virkelighed (som fx afstand til nærmeste 300 kW lynlader vs 22 kW standardlader), da det giver et komplet beslutningsgrundlag.
4. **Test-Driven Reliability**: Omfattende enhedstests sikrer, at fremtidige ændringer i prisstrukturer eller bilmodeller ikke ødelægger de underliggende matematiske modeller.
