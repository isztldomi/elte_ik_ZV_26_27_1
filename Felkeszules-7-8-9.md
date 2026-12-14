# A 7–9. tétel szakmai ellenőrzése és szóbeli gyakorló

Az [ELTE IK tételsorának](PTI%20BSc%20ZV%20tetelek%202018-as%20tantervhez%20260515.pdf) 2. oldalához és a repó `a70d25c` változatához készült. Az oldalszámok a PDF-olvasóban látható sorszámok. A gyakorlófeladatok saját javaslatok, az egyetem nem adott hozzájuk pontozási útmutatót a tételsorban.

| Tétel | Mit fed le? | Mivel kezdd? |
|---|---|---|
| [7. Programozás](7.%20Programozás/build/main.pdf) | Négy kért felsoroló, hat algoritmusséma, visszavezetés és tesztelés is szerepel. | Javítsd fejben a 6. oldal képletét. Vezesd le a 19–20. oldal példáját üres tartományra és holtversenyre is. |
| [8. Objektumelvű modellezés](8.%20Objektumelvű%20modellezés/build/main.pdf) | Mind a nyolc kért diagramtípus szerepel. A legtöbb félrevezető definíció itt van. | Az állapotátmenet, a kompozíció és a navigálhatóság javítását vedd előre. Rajzolj egy teljes szekvenciát. |
| [9. Objektumelvű tervezés](9.%20Objektumelvű%20tervezés/build/main.pdf) | Mind a hat megközelítés, az öt SOLID-elv, MV, MVVM, MVC, mind a 12 minta és a DevOps-blokk is megvan. | Pontosítsd a tesztelési fogalmakat, majd gyakorold a tervezési döntések indoklását. |

## 7. Programozás

### Amit pontosíts a jegyzetben

**6. oldal, [202–204. sor](7.%20Programozás/source/main.tex#L202).** A legmagasabb ember első előfordulását keressük. A képlet utolsó részében a kötött változó `j`, ezért `A[j]` kell az ott szereplő `A[i]` helyére. A kimeneti indexet is fel kell venni az állapottérbe. A bemenet változatlanságát feltételezve az alábbi megfogalmazás egyértelmű.

- Bemenet az 1-től N-ig indexelt A tömb, kimenet a k index.
- Előfeltétel · N ≥ 1, a magasságok pozitívak. A maximum létezéséhez a nemüresség számít, a pozitivitás az alkalmazásból ered.
- Utófeltétel · 1 ≤ k ≤ N, minden 1 ≤ i ≤ N esetén A[i] ≤ A[k], és minden 1 ≤ j < k esetén A[j] < A[k].
- Ellenőrzés · A = [165, 182, 182] esetén k = 2. A harmadik index az első két kikötést teljesíti, a harmadikat megsérti.

**8. oldal, [263–283. sor](7.%20Programozás/source/main.tex#L263).** Két 16 bites bemenetnek 2³² = 4 294 967 296 lehetséges párja van, ami tízjegyű szám. A = 0 önmagában nem teszi értelmezetté az A/B műveletet, hiszen B is lehet nulla. A független tesztelő új hibákat találhat, de a fejlesztő is képes hatékonyan tesztelni a saját kódját.

**13–15. oldal, [501–508. sor](7.%20Programozás/source/main.tex#L501).** Különböztesd meg az elemet, az értéket és az indexet. Ha a felsoroló túrákat ad, akkor az elem egy túra, az érték annak hossza. Ha indexet kérnek, felsorolhatsz indexeket, és használhatod az f(i) = A[i] függvényt. A puszta értékből ismétlődéskor a pozíció nem állapítható meg.

**A [melléklet](7.%20Programozás/source/progtetel_felsorolo.pdf) 3–5. oldala kimaradt a kész PDF-ből.** Ezeken szerepel a felsoroló további használata, az előre olvasott fájl és az indexes jelölés. A 15. oldal konkrét lineáris keresése találatkor is végrehajtja a `Next()` műveletet. A találat az `elem` változóban marad, a felsoroló már a következő elemen vagy a végén áll. A kiválasztás ábráján a találatnál áll meg. Más kódváltozatban ez eltérhet. A melléklet 4. oldalán a sikeres keresés utáni aktuális fájlelemet ezért ne azonosítsd automatikusan a találattal.

### Amit táblán is tudj megmutatni

**A felsorolás protokollja.** A szokásos teljes bejárásban egyszer indítunk. A `Current()` és a `Next()` csak érvényes aktuális elemnél használható. Ha már van előre olvasott elem, azt dolgozzuk fel először.

| Gyűjtemény | First | End | Current | Next |
|---|---|---|---|---|
| [m..n] egész intervallum | i ← m | i > n | i | i ← i + 1 |
| A[1..n] tömb, értékekkel | i ← 1 | i > n | A[i] | i ← i + 1 |
| s véges sorozat, a jegyzet szerinti jelöléssel | i ← 1 | i > hossz(s) | sᵢ | i ← i + 1 |
| Szekvenciális inputfájl | első olvasás | nincs érvényes rekord | az olvasott rekord | újabb olvasás |

A jegyzet fájlmodelljében az olvasási státusz jelzi a végét. Üres fájlnál már az első olvasás után vége van. Egyetlen rekordnál az első olvasás sikeres, a rekordot feldolgozzuk, és csak a második olvasás jelzi a végét. A sorozat indexes jelölése önmagában nem garantálja az állandó idejű indexelést minden megvalósításban.

| Algoritmus | Mit őrzöl a feldolgozott részről? | Mi történik üres bemeneten? |
|---|---|---|
| Összegzés | Az eddigi elemek képeinek összegét | Az egységelem az eredmény. |
| Számlálás | A feltételt teljesítő elemek számát | Nulla. |
| Maximumkiválasztás | Az eddigi legjobb elemet és értékét | Sérül a nemüresség előfeltétele. |
| Feltételes maximumkeresés | Volt-e megfelelő elem, és ha igen, melyik a legjobb | Hamis a találatjelző. Az érték és az elem ilyenkor nem használható. |
| Lineáris keresés | Találat előtt az eddig vizsgáltak közül egyik sem felel meg | Sikertelen keresés. |
| Kiválasztás | A kihagyott elemek egyike sem megfelelő, a találat létezése garantált | Sérül az előfeltétel. |

**Visszavezetés a 19–20. oldal horpadásos példáján.** A legmagasabb szigorú lokális minimumot keressük. A felsoroló a 2..n−1 indexeket adja, a feltétel x[i−1] > x[i] és x[i] < x[i+1], az értékfüggvény x[i], a rendezés a valós számok szokásos rendezése. A feltételnek megfelelő elem létezése nincs garantálva, ezért feltételes maximumkeresés kell.

```text
van ← hamis
minden i-re 2-től n−1-ig
    ha x[i−1] > x[i] és x[i] < x[i+1]
        ha nincs még jelölt
            van ← igaz
            k ← i
        különben ha x[i] > x[k]
            k ← i
```

A ciklus elején pontosan akkor van jelölt, ha az eddig vizsgált indexek között volt horpadás. Ilyenkor k a legmagasabbak közül az első. Az első találat létrehozza, a szigorú javulás lecseréli a jelöltet. A többi lépés változatlanul hagyja. A hátralévő indexek száma minden lépéssel csökken. A futásidő lineáris, a segédtár állandó, ha a tömb elérése állandó idejű.

| Bemenet | Elvárt eredmény | Mit ellenőriz? |
|---|---|---|
| [4, 1] | nincs | Nincs belső index. |
| [2, 1, 2] | k = 2, érték = 1 | Egyetlen jelölt. |
| [3, 2, 2, 3] | nincs | A szigorú összehasonlítást. |
| [3, 2, 3, 2, 3] | k = 2, érték = 2 | A 20. oldal táblájában 2 és 4 egyaránt maximális hely. A konkrét kód szigorú javítással a 2-est adja. |
| [0, −5, 0, −2, 0] | k = 4, érték = −2 | Az utolsó jelölt javít. A nullára inicializált maximum itt hibás lehet. |

**Szóbeli próba.** Mi változik, ha az utolsó legmagasabb horpadást kérik? Miért nem kérdezheted le a maximumot sikertelen keresés után? Mikor állhat le a kiválasztás végtelen sorozaton is?

**Válaszkulcs.** Balról jobbra haladva egyenlőségnél is cserélj. Sikertelenség esetén nincs megfelelő elem, ezért nincs hozzá tartozó maximum. Végtelen felsorolásnál elegendő, ha véges sok lépésben elérhető egy megfelelő elem, és az egyes lépések befejeződnek.

## 8. Objektumelvű modellezés

### Amit pontosíts a jegyzetben

| Hely | Vizsgán használható megfogalmazás |
|---|---|
| 3. oldal, [73–80. sor](8.%20Objektumelvű%20modellezés/source/main.tex#L73) | Egy leszármazott példánya az ős típusán keresztül is használható. A két példányhalmaz egyenlősége nem általános szabály. A `Jarmu j = new Busz()` példában a változó statikus típusa már az inicializáláskor különbözik a hivatkozott objektum futásidejű típusától. |
| 4. és 6. oldal, [110–113.](8.%20Objektumelvű%20modellezés/source/main.tex#L110) és [199. sor](8.%20Objektumelvű%20modellezés/source/main.tex#L199) | Ugyanahhoz a modellhez több osztálydiagram tartozhat. Más részletet emelhet ki a fizetés és a foglalás nézete. A diagramnak nem kell összefüggőnek lennie. Az objektumdiagram példányokat és konkrét kapcsolatokat mutathat egy adott pillanatban. |
| 4–5. oldal, [156–171. sor](8.%20Objektumelvű%20modellezés/source/main.tex#L156) | Az asszociáció két vége és a navigálhatóság külön fogalom. A nyitott nyílhegy a bejárható vég felé mutat. Jelölés vagy kimondott konvenció hiányában a navigálhatóság meghatározatlan. |
| 5. oldal, [181–189. sor](8.%20Objektumelvű%20modellezés/source/main.tex#L181) | Az üres rombusz megosztott aggregációt jelöl, pontos jelentése modellfüggő. A kitöltött rombusz a kompozíció egész oldalán van. A rész egy időben legfeljebb egy kompozit egészhez tartozhat. Az egész törlésekor a még hozzá tartozó objektumrészek is törlődnek. Később is hozzáadható rész, és ha a modell engedi, törlés előtt leválasztható. |
| 7. oldal, [9. ábra](8.%20Objektumelvű%20modellezés/source/main.tex#L229) | A kompozíciós példánál az ábrafelirat aggregációt mond. A rombusz kitöltéséből és az egész–rész viszonyból indulj ki. |
| 9. oldal, [281–295. sor](8.%20Objektumelvű%20modellezés/source/main.tex#L281) | A gráf éle átmenet. Az átmenet szokásos felirata `kiváltó esemény [őrfeltétel] / hatás`. A perjel után az átmenet végrehajtásakor történő művelet áll. A kezdőpont pszeudoállapot, a végállapot a régió befejezését jelzi. |
| 10. oldal, [323–329. sor](8.%20Objektumelvű%20modellezés/source/main.tex#L323) | A kommunikációhoz a küldőnek el kell érnie a címzettet, de ehhez nem kell mindig tartós osztályszintű asszociáció. Egy metódus paraméterként is kaphatja a címzettet. |

A jelölésekhez használd az [OMG UML 2.5.1 szabványt](https://www.omg.org/spec/UML/2.5.1/PDF) a 9., 11., 14., 17. és 18. fejezetnél. Rövid ábrás emlékeztető az [asszociációkhoz](https://www.uml-diagrams.org/association-reference.html) és az [állapotátmenetekhez](https://www.uml-diagrams.org/state-machine-diagrams.html).

### Rajzpróba a 13. oldal foglalási példájához

A szekvenciadiagramnál a jegyzet külön életvonalakat mutat. Gyakorold a teljes üzenetváltást is. Az alábbi ábrán az egyik ág sikeres, a másik elutasított foglalást ír le.

```mermaid
sequenceDiagram
    participant K as Kliens
    participant F as Foglalási szolgáltatás
    participant T as Túra
    participant E as Értesítő
    K->>F: foglal(túra, túrázó)
    F->>T: helyetFoglalHaLehet(túrázó)
    T-->>F: eredmény
    alt siker
        F->>E: visszaigazolástKüld(foglalás)
        F-->>K: visszaigazolva
    else megtelt
        F-->>K: nincs hely
    end
```

| Nézet | Mit rajzolj ugyanerről? |
|---|---|
| Osztály | Túra és Foglalás között a Túra végén 1, a Foglalás végén 0..*. A konkrét kapacitást külön megszorítás fejezi ki. |
| Objektum | Aláhúzott `kék:Túra`, `f1:Foglalás`, `anna:Túrázó` példányok, a köztük lévő kapcsolatok és az állapotértékek. |
| Csomag | A felület csomagból szaggatott függőségi nyíl az alkalmazási szolgáltatások felé. A nyíl a használt elemre mutat. |
| Komponens | A foglalási komponens nyújtott foglalási interfésze kör, az igényelt értesítési interfésze félkör. Kösd össze az értesítő nyújtott interfészével. |
| Állapotgép | Egy foglalás életútja. Függő → Visszaigazolt az `elfogadás [vanHely] / helyLefoglalása` felirattal. Adj hozzá egy lemondási átmenetet is. |
| Szekvencia | A fenti ábra. A szinkron hívás, a visszatérés és az alternatív ágak legyenek felismerhetők. |
| Kommunikáció | Ugyanazok a résztvevők. A kapcsolatokon 1 foglal, 1.1 helyetFoglalHaLehet, 1.2 [siker] visszaigazolástKüld. A számozás a sorrendet és a beágyazást adja meg. |
| Használati eset | A Túrázó a rendszerhatáron kívül áll. A Helyfoglalásból az `«include»` nyíl a kötelező kapacitásellenőrzésre mutat. A választható Biztosításkötésből az `«extend»` nyíl a Helyfoglalásra mutat. |

**Szóbeli próba.** Miért fér össze a 0..* multiplicitás a tízfős kapacitással? Mi történik hamis őrfeltételnél? Mi az eltérés az `alt`, az `opt` és a `loop` között?

**Válaszkulcs.** A multiplicitás a modellezett kapcsolat megengedett darabszámát írja le. Az aktív foglalásokra túránként külön korlát adható, a lemondottak is megmaradhatnak. Hamis őrfeltételnél az adott átmenet nem hajtható végre, másik engedélyezett átmenet lehetséges. Az `alt` alternatívákat, az `opt` feltételesen végrehajtott egyetlen ágat, a `loop` ismétlést fejez ki.

## 9. Objektumelvű tervezés

### Amit pontosíts a jegyzetben

**5–6. oldal, [213–225. sor](9.%20Objektumelvű%20tervezés/source/main.tex#L213).** A 7. tételben szereplő megkülönböztetéshez igazodj. A fekete- és fehérdobozos technikát az választja el, hogy mire alapozzuk a tesztet. A hiba helyének felderítése a hibakeresés feladata. A validáció a használati célra is kiterjed. Lásd az [ISTQB tananyag 4. fejezetét](https://www.istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf#page=39) és a [NASA validációs útmutatóját](https://swehb.nasa.gov/pages/viewpage.action?pageId=23200749).

| Fogalom | Milyen kérdést tennél fel a túrafoglalásnál? |
|---|---|
| Verifikáció | Az elkészült megoldás teljesíti az előírást, hogy az utolsó helyet legfeljebb egy jelentkező kapja meg? |
| Validáció | A szervező valós munkájában használható a megoldás? Mi van, ha családokat is együtt kell foglalnia, és erről a specifikáció hallgatott? |
| Feketedobozos teszt | A megadott kapacitás alapján milyen eredményt várunk 9, 10 és 11 jelentkezőnél egy tízfős túrán? |
| Fehérdobozos teszt | Lefutott-e az elutasítást végző kódág és az utolsó helyért versengő kérések ütközését kezelő ág? |

A tesztszint és a teszttervezési technika két külön tengely. Az 5. oldali egység- és rendszerteszt mellett a 8. oldali V-modellből tanuld meg az integrációs és átvételi szintet is.

**8–9. oldal, [312–335. sor](9.%20Objektumelvű%20tervezés/source/main.tex#L312).** Az 5. ábrán Boehm spirálmodellje látható, az „Evolúciós modell” felirat téves. A spirál minden fordulójának központi kérdése a kockázat. A vízesésnél a fázisok sorrendjét, a V-modellnél a fejlesztési eredmények és a hozzájuk tervezett vizsgálatok kapcsolatát magyarázd el. A Scrum Sprint Review során a csapat az érintettekkel együtt áttekinti az eredményt és a következő lépéseket. A Retrospective a csapat működésének javításáról szól. A Kanbanhoz mondj WIP-korlátot és ciklusidőt, az XP-hez egy piros teszt → működő kód → szerkezetjavítás példát. [Scrum Guide](https://scrumguides.org/docs/scrumguide/v2020/2020-Scrum-Guide-US.pdf#page=10)

**9–10. oldal, [349–380. sor](9.%20Objektumelvű%20tervezés/source/main.tex#L349).** Webes MVC-ben a vezérlő feldolgozza a kérést, meghívja a megfelelő műveletet, majd kiválasztja a választ. Nézetalapú válasznál a nézet állítja elő a megjelenítést. Az üzleti modellt ne szűkítsd le az adatbázisra. MV-ben a modell és megjelenítés szétválasztása a lényeg, MVVM-ben a nézet számára kötésre alkalmas állapot és parancsok kerülnek a nézetmodellbe. [Microsoft – az MVC nézeteinek feladata](https://learn.microsoft.com/en-us/aspnet/core/mvc/views/overview?view=aspnetcore-10.0)

### Öt SOLID-elv egy foglalási szolgáltatáson

A [341–345. sor](9.%20Objektumelvű%20tervezés/source/main.tex#L341) definícióihoz gyakorolj példát és ellenpéldát.

- **S – Egyetlen felelősség.** A foglalási szabályok és a levél kinézete más okból változnak. Különítsd el az üzenetsablont a foglalástól.
- **O – Nyílt/zárt.** Új kedvezményt külön árképzési stratégiával lehessen hozzáadni, a foglalás menetének átírása nélkül.
- **L – Helyettesíthetőség.** Ha az alaptípus minden érvényes foglalás lemondását elfogadja, egy leszármazott nem követelhet ehhez új feltételként prémium tagságot. Az előfeltételt nem erősítheti, az ígért utófeltételt nem gyengítheti, az invariánsokat fenn kell tartania.
- **I – Interfészek szétválasztása.** A férőhelyeket megjelenítő nézet csak lekérdezést használ. Ne kelljen a lemondási és adminisztrációs műveletektől is függenie.
- **D – Függőségmegfordítás.** A foglalási szabályok az értesítés absztrakcióját használják. A konkrét levelező ehhez igazodik. A konstruktoros átadás ennek egyik megvalósítási eszköze. Egy konkrét levelezőosztály átadásától még fennmarad a függés a konkrét típustól.

### A 12 kért minta egy helyen

A jegyzet 13–16. oldalán két fejezetre oszlanak. A Prototípus és az Állapot hasznos kiegészítés, a tételsor tételes felsorolásában nem szerepelnek. A Figyelő és a Megfigyelő itt ugyanaz az Observer minta.

| Csoport | Minta | Mi indokolja a választást? | Mire kérdezhetsz rá? |
|---|---|---|---|
| Létrehozási | Egyke | Egy adott hatókörben egyetlen közös példányhoz kell hozzáférni. | Hogyan kerülöd el a párhuzamos első létrehozást és a tesztek közös állapotát? |
| Létrehozási | Gyártó művelet | Az exportálás menete közös, a dokumentum konkrét típusát a leszármazott választja ki. | Mi a gyártó művelet visszatérési típusa? |
| Létrehozási | Építő | Opcionális lépésekből áll össze az útiterv. | Hol ellenőrzöd a kész objektum érvényességét? |
| Szerkezeti | Helyettes | A hozzáférést kell szabályozni, például a térkép betöltését késleltetni. | Mikor jön létre a valódi objektum? |
| Szerkezeti | Díszítő | Meglévő értesítőt akarsz naplózással bővíteni, azonos interfészen. | Számít-e a csomagolás sorrendje? |
| Szerkezeti | Összetétel | Szakaszok és szakaszcsoportok hosszát közös művelettel kérdezed le. | Mit csinál a levél és mit az összetett elem? |
| Viselkedési | Stratégia | Cserélni akarod az útvonalkeresés algoritmusát. | Ki választ stratégiát és mikor? |
| Viselkedési | Sablonfüggvény | Az import lépéssorrendje kötött, a beolvasás módja változhat. | Melyik lépést írja felül a leszármazott? |
| Viselkedési | Figyelő | Több nézet reagál ugyanazon túra változására. | Ki iratkozik le és mikor? |
| Viselkedési | Iterátor | Elkülöníted a bejárás állapotát a gyűjteménytől. | Hogyan tarthat két bejárás különböző helyen? |
| Viselkedési | Parancs | A műveletet sorba kell állítani vagy vissza kell vonni. | Mit tárolsz az előző állapot helyreállításához? |
| Viselkedési | Kezelési lánc | A kérést egymást követő kezelők próbálhatják megoldani. | Mi az eredmény, ha senki sem kezeli? |

### Szóbeli próba a teljes fejlesztési folyamatról

**Feladat.** Két ügyfél megkapta az utolsó helyet. A hiba az éles rendszerben van. Mondd el, hogyan jut el a javítás a bejelentéstől a kiadásig.

**Válaszkulcs.** Mérd fel a hatást, állíts fel prioritást és adj ellenőrizhető elfogadási feltételt. Írj reprodukálható integrációs tesztet két párhuzamos kéréssel. A kapacitásvizsgálat és a foglalás egyetlen atomi művelet legyen. GitFlow esetén a sürgős javítás a kiadott változatról indul. A revíziót azonosítsd a commitjával. A javítás kerüljön a kiadási főágba és a fejlesztési ágba is. Konfliktusnál ellenőrizd mindkét változtatás szándékát, feloldás után futtasd újra a teszteket. A CI ellenőrzi a közös változatot. Continuous Delivery mellett az élesítés külön döntés lehet, Continuous Deployment mellett a sikeres ellenőrzések után automatikus. Figyeld a túlfoglalások és a téves elutasítások számát is. Az érintett korábbi foglalások rendezése külön feladat.

**Visszakérdezések.** Miért kevés a foglalás gomb letiltása? Miért maradhat logikai hiba tiszta összeillesztés után? Melyik Clean Code elv segít, ha három helyen eltérően számolják a szabad férőhelyeket?

**Ellenőrzés.** Két kliens külön-külön is kezdeményezhet foglalást. A Git szöveges összeillesztése nem ellenőrzi az üzleti szabályokat. A közös szabályt egyetlen jól elnevezett műveletbe érdemes szervezni, határesetekkel tesztelve.

---

## Mikor lépj tovább?

Takard le a megoldásokat. Tételenként egy üres lapra írd fel a vázlatot, majd mondd el hangosan. Másnap változtass a példán, és ellenőrizd, hogy még mindig meg tudod-e indokolni a döntéseidet.

- [ ] **7.** Fel tudom írni mind a hat algoritmus lényegét. Megmondom, mi az előfeltétel, mit őrzök a ciklusban, mitől áll le, és mi az eredmény üres bemeneten.
- [ ] **8.** Mind a nyolc nézethez tudok kérdést és rajzot adni. El tudom magyarázni az összes nyíl, rombusz, szám és őrfeltétel jelentését.
- [ ] **9.** Minden kért mintához megnevezem a problémát, a szereplőket és egy kompromisszumot. Ugyanazon példán végig tudom vezetni a tesztelést, verziókezelést és kiadást.

