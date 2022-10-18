# Követelemények

Ebben a fejezetben összefoglaljuk a webshoppal kapcsolatos követelményeket. A használati eseteken keresztül felsoroljuk a rendszerrel szemben támasztott funkcionális követelményeket. Kifejtjük továbbá a rendszerrel szemben támasztott biztonsági követelményeket, az azokhoz szükséges funkcionalitásokat és értékeljük az alkalmazás assetjeit.

## Funkcionális követelmények

Jelen részfejezetben felsoroljuk a funkcionális követelményeket bemutatjuk a rendszer Use-case diagramját, melyen minden követelmény megtalálható. A rendszer felhasználóit két csoportba soroljuk. A felhasználók csoportjába tartoznak a hagyományos vásárlók, az adminisztrátorok pedig az alkalmazás üzemeltetéséért felelnek. A webshop finomított funkcionális követelményei a következők:
1. A felhasználóknak tudniuk kell regisztrálni.
1. A felhasználóknak tudniuk kell bejelentkezni.
1. A felhasználóknak tudniuk kell CAFF file-okat feltölteniük.
1. A felhasználóknak tudniuk kell CAFF file-okat letölteniük.
1. A felhasználóknak tudniuk kell CAFF file-okat böngészniük, nézegetniük, keresniük.
1. A felhasználóknak tudniuk kell CAFF file-okhoz megjegyzést hozzáfűzniük.
1. A rendszer adminisztrátorainak tudniuk kell a képekhez fűzött megjegyzéseket módosítaniuk.
1. A rendszer adminisztrátorainak tudniuk kell a képeket törölniük.

A rendszer Use-case diagrammja az 1.ábrán látható:

![image](https://user-images.githubusercontent.com/50055926/195296485-6348e4fc-5347-4e58-b296-0c1dea5ab3b0.png) \
*1. ábra: A rendszer use case diagramja*

## Biztonsági követelmények

Ebben a fejezetben ismertetjük az alkalmazás biztonsági követelményeit a funkcionális követelmények ismeretében. Célunk a rendszer határainak definiálása és a károkat okozó működés megakadályozása. A biztonsági követelményeket a CIA és AAA módszerek alapján modelleztük, ezek alapján hat kategóriába sorolhatjuk:
### Bizalmasság (confidentiality):
* A felhasználók csak a saját személyes adatait láthatják.
* A CAFF és CIFF file-ok adatait a felhasználók nem láthatják.
* A képekhez fűzött megjegyzéseket a felhasználók is láthatják.
### Integritás (integrity)
![image](https://user-images.githubusercontent.com/61625324/194169922-c6d2f1a3-6277-46b8-8c18-8414018e36a6.png) \
*2. ábra: A rendszer és környezete*

* Sem felhasználók sem adminisztrátorok nem változtathatnak CAFF file-okat.
* CAFF file-okat csak az adminisztrátorok törölhetnek. 
* A felhasználók és az adminisztrátorok is tölthetnek fel, tölthetnek le és böngészhetnek CAFF file-okat.
### Elérhetőség (availability)
* Az alkalmazás nem támaszt követelményeket az elérhetőséggel szemben.
### Autentikáció (authentication)
* Biztonsági okoból azt a döntést hoztuk, hogy minden funkció csak autentikáció és autorizáció után érhető el.
* Felhasználói fiókokat regisztrációval lehet létrehozni.
### Autorizáció (authorization)
* A rendszer funkciói autorizáció után érhetőek el.
### Auditálás (auditing)
* A felhasználók kéréseit és az adatbázis műveleteket naplózni kell.

## Threat assessment

### Asset-ek
Az alábbi ábrán láthatók a rendszer assetjei, illetve az adatok lehetséges tartalma és útja a rendszer komponensei és szereplői között.

![adatfolyam_abra](https://user-images.githubusercontent.com/101016752/195159178-d6cb4691-575d-443e-ac7b-a1f165eefdb4.PNG)
*3. ábra: A rendszer adatfolyam ábrája*
#### Fizikai asset-ek
Legalább egy szerver gépre lesz szükség, melyen a szoftver fut, de a felhasználók száma akár indokolhatja több szervergép használatát is, illetve a szervergépek által nyújtott szolgáltatások elérhetővé tételéhez hálózati eszközökre is szükség van.
#### Emberi asset-ek
Maguk az alap felhasználók és az adminisztrátorok a rendszer emberi asset-jei.
#### Logikai asset-ek
Két adatbázis szükséges a rendszer által kezelt adatok tárolásához:
- felhasználói adatokat tartalmazó adatbázis
- és a CAFF fájlokhoz tartozó adatokat tartalmazó adatbázis.

Utóbbihoz érdemes két táblát használni. Az egyik táblában CAFF fájlonként pontosan egy rekordot veszünk fel, mely tartalmazza a CAFF fájl elérésének útvonalát, a preview útvonalát, a CIFF fájljainak tag-eit egy szövegként, illetve egy azonosítót. A másik tábla rekordjai a megjegyzésekre vonatkoznak. A megjegyzések attribútumai az adott CAFF fájl azonosítója, a komment szövege, időpontja és a kommentelő felhasználóneve.

Továbbá szükség lesz egy komponensre, mely a felhasználók autentikációjáért felelős, hiszen minden tevékenység csak a bejelentkezést követően lehetséges. Ezen komponens számára hozzáférhetővé kell tenni a felhasználói adatokat. Ezt a felhasználói adatokat kezelő komponens biztosítja számára. A felhasználói adatkezelőn keresztül intézhető a regisztráció és a felhasználói adatok módosítása is (tehát nem csak olvasni tudja az adatokat, hanem írni is). A CAFF fájlok adatainak kezeléséhez is szükség van egy komponensre. CAFF fájlok fel- és letöltését, kereshetőségét, törlését és megjegyzés hozzáfűzését egy erre dedikált komponens végzi el, mely írni és olvasni is képes a CAFF fájlok adatait. Mivel pl. megjegyzés hozzáfűzése során publikus lesz a megjegyzést író felhasználóneve, ezért a CAFF fájlkezelő is kérhet le adatokat a felhasználói adatkezelőtől.

###  Támadó modell
A veszélyforrások rendszerezéséhez a STRIDE keretrendszert használjuk.
#### Megszemélyesítés (spoofing)
Bármilyen regisztrálatlan, külső szereplő indíthat olyan támadást, melynek során regisztrált alap felhasználónak vagy adminisztrátornak adja ki magát, és így próbál a rendszer felé kéréseket küldeni.
Előfordulhat, hogy egy alapfelhasználó adminisztrátornak adja ki magát és megpróbálja például más kommentjét vagy CAFF fájlját törölni, holott erre csak adminisztrátoroknak van jogosultsága.
Egy felhasználó egy másik felhasználónak kiadva magát megpróbálhatja annak személyes adatait módosítani, vagy az ő nevében megjegyzést írni, fájl feltölteni stb.
Egy támadó, ha hozzáfér a webszerver és az autentikációs szerver közötti hálózathoz, megpróbálhatja megszemélyesíteni valamelyiküket és így kérést intézni a másikhoz.
#### Hamisítás (tampering)
Mivel az egyik a rendszer által biztosított funkció a fájlfeltöltés, ezért ez a legkézenfekvőbb módja a hamisításnak. Például CAFF fájlnak álcázva malware is kerülhet így az adatbázisba, mely további támadási lehetőségeket nyithat meg a támadó előtt. A felhasználói adatbázishoz hozzáférve átírhatják a felhasználók adatait, például akár adminisztrátori jogosultsággal is felruházhatnak egy alap felhasználót. A log fájlok megmásításával akár el is fedhetők támadások, így akadályozva a rendszert abban, hogy észleljen egy adott támadást.
Egy támadó, ha hozzáfér a webszerver és az autentikációs szerver közötti hálózathoz, megpróbálhatja az egymáshoz intézett kéréseit úgy módosítani, hogy egy sikertelen autentikáció sikeresnek hasson.
#### Tevékenységek  letagadása (repudiation)
Egy adminisztrátor letagadhatná, hogy törölt egy kommentet vagy egy fájlt. A felhasználó letagadhatná egy fájl feltöltését vagy egy megjegyzés publikálását.
#### Információ szivárgás (information disclosure)
Ez a veszély bármilyen adattárolót, adatfolyamot vagy belső folyamatot érinthet. Például mivel a Parser C++ nyelven kerül implementálásra, ezért a memóriahasználatot is a fejlesztők "manuálisan" oldják meg. Hibás memóriahasználat esetén publikusan elérhető adatok közé kerülhetnek szenzitív adatok. Akár a felhasználó és a webszerver közötti kommunikációt is megpróbálhatják lehallgatni (vagy bármelyik másik komponensek közötti párbeszédet).
#### Szolgáltatás-megtagadás (denial of service)
A támadó megpróbálhatja leállítani a rendszert, vagy annyi kérést intézni felé, hogy ne tudja kiszolgálni a valós felhasználóit. Utóbbit például úgy próbálhatja meg minél gyorsabban elérni, hogy sosem fejezi be a handshake-et a szerverhez csatlakozáskor, így feleslegesen hosszan életben tartva minden elindított handshake során egy session-t.
#### Jogosultsági szint emelése (elevation of privilege)
Például a felhasználói adatbázisban egy felhasználó szerepét meghamisítva egy alap felhasználó adminisztrátori jogosultságokat szerezhet, így elérve a csak adminisztrátoroknak szánt funkciókat.

## Szükséges biztonsági funkcionalitások

A biztonsági követelmények kielégítéséhez többféle biztonsági funkcionalitást kell megterveznünk, implementálnunk és tesztelnünk. A szükséges biztonsági funkcionalitások listáját a biztonsági követelmények és abuse case-ek elemzésével kaphatjuk meg.

#### Autentikáció
Mivel alkalmazásunkkal böngészőn keresztül lépnek interakcióba a felhasználók, így a jelszó alapú azonosításra épülő autentikáció használata mellett döntöttünk.
A jelszóra vonatkozó követelmények:
- legalább 8 karakter hosszú,
- tartalmazzon nagybetűt, kisbetűt és számot
#### Autorizáció
Kétféle szerepkört tudunk meghatározni:
- felhasználó (vásárló)
  - CAFF fájl feltöltés/letöltés/keresés
  - belépés
  - CAFF fájlhoz megjegyzés hozzáfűzése
- adminisztrátor
  - minden, amit a vásárló tud
  - CAFF fájl törlése/módosítása

Ennek a megvalósításához szerep alapú autorizációs mechanizmust kell implementálnunk.

# Architektúra tervek
![image](https://user-images.githubusercontent.com/50055926/196441468-0b85d31f-4a12-4c42-899c-b4e18773d0d9.png)
*4. ábra: A rendszer komponens diagramja*

## A rendszer struktúrája
A rendszer interfészeinek leírása:
* **Felhasználói fiók létrehozása:** Ezen az interfészen tudják létrehozni a felhasználók a saját fiókjukat.
* **Bejelentkezés:** Ezen az interfészen keresztül tudnak a felhasználók belépni a rendszerbe.
* **Felhasználói adat módosítása:** A felhasználók ezen az interfészen keresztül képesek az adataik módosítására.
* **Felhasználói adat lekérdezése:** Ez az interfész szolgál az egyes felhasználóak adatainak lekérdezésére.
* **CAFFfeltöltése:** Ezen az interfészen keresztül lehet új CAFF fájlokat feltölteni a rendszerbe.
* **CAFF letöltése:** Ezen az interfészen keresztül lehet a CAFF fájlokat letölteni a rendszerből.
* **CAFF keresése:** A felhasználók ezen az interfészen keresztül tudnak keresni a különböző CAFF fájlok között.
* **CAFF-hoz megjegyzés hozzáfűzése:** Ez az interfész szolgál arra hogy a felhasználók megjegyzéseket fűzzenek a CAFF fájlokhoz.
* **CAFF módosítása:** Ezen az interfészen keresztül tudják az adminisztrátorok a CAFF fájlokhoz kapcsolódó adatokat módosítani.
* **CAFF törlése:** Az adminisztrátorok ezen az interfészen keresztül tudják törölni a CAFF fájlokat.

A felhasználói adatok és CAFF-ok adatbázisa két adatbázis, hogy megfelelően el legyenek választva egymástól. Ezekhez az adatbázisokhoz külön-külön tartozik egy logikai komponenst ami a szükséges kéréseket végrehajtja. Mivel a CAFF-on végzett műveletek elvégzése előtt a rendszernek figyelembe kell vennie a felhasználói szerepköröket, így a kettő logikai komponensnek kommunikálnia kell egymással, vagyis a CAFF komponens egy meghatározott interfészen keresztül eléri a felhasználók jogköreihez tartozó és a számára szükséges felhasználó azonosító adatokat. A CAFF kezelő a feltöltött CAFF-ok feldolgozását a CAFF-parser komponens segítségével végzi el, aminek a feladata például az előnézeti kép létrehozása, metadatok kiolvasása, megfelelő formátum ellenőrzése. Miután ezek megtörténtek és érvényes a CAFF, akkor eltárololásra kerül az adatbázisba a kinyert adatokkal. Annak érdekében hogy, a rendszerben történő események utólag is kereshetőek legyenek, esetleg javítási, ellenőrzési vagy egyéb okokból, mind a kettő fő logikai komponens naplózza tevékenységeit.

Az architektúra tervezésénél fontos rendszerhez biztonsági követelmények pontos leírása hogy a későbbi szakaszokban már ezekre fel tudjuk készülni, ezért az architektúra terveket kiegészítettük ezen adatokkal az UMLsec szabványt használva.

![image](https://user-images.githubusercontent.com/50055926/196464467-1a505ca2-df90-423e-ac99-6df0a28e736d.png)
*5. ábra: A rendszer komponens diagramja UMLsec kiegészítésekkel*

A rendszer szempontjából a legfontosabb erőforrásokat a naplók és az adatbázisok jelenik, amit a **<<critical>>** sztereotípiával jeleztünk. A követelmények pontos dokumentációja érdekében tagged-value-kal is elláttuk ezeket. A rendszerben különböző komponensek függenek egymástól, az ezek során felmerülő biztonsági követeleményeket szintén sztereotípiával jeleztünk. A felhasználók felé elérhető interfészeken tagged-value-k jelzik azokat az aspektusokat amikre ügyelni kell az interakció során.

## A rendszer viselkedése
A rendszer use-case-eihez tartozik egy szekvencia leíró szekvencia diagram, ezeken a rendszer magas szintű viselkedése található, így a funkciók részletes megoldása az implementációra van bízva. A rendszerben történő események naplózva vannak, viszont ez explicit nem szerepel az ábrákon, megjegyzésként van megjelenítve a könnyebb átláthatóság érdekében.

![image](https://user-images.githubusercontent.com/50055926/194429742-d06264e9-51ca-42c1-ad95-4264a1443752.png) \
*6. ábra: Opcionális regisztrációt és belépést ábrázoló szekvencia diagram*

A rendszer eléréshez kötelező a regisztráció, így azt biztosítani kell hogy csak a megfelelő autentikáció után várjon elérhetővé a rendszer. Sikertelen belépés vagy regisztráció után ezt az eseményt jelzi a rendszer.

![image](https://user-images.githubusercontent.com/50055926/196462315-751492c1-5b70-47f7-b9a7-92d28dd9aebb.png) \
*7. ábra: CAFF feltöltés szekvencia diagramja*

A CAFF feltöltés során a felhasználói jogok ellenörzése után első lépésben a CAFF-parser feldolgozza a fájlt, és az eredményt visszadja. Ha a CAFF jó formátumú, akkor az adatbézisba is lementésre kerülne kaz adatok a fájllal. Ha érvénytelen a CAFF akkor ez az esemény naplózásra kerül és a felhasználó kap visszajelzést hogy sikertelen volt az interakció.

![image](https://user-images.githubusercontent.com/50055926/196455314-ce3d490b-2f0f-4650-b54f-305d22683ff8.png) \
*8. ábra: Felhasználói szerepkör által elérhető többi művelet szekvencia diagramja*

A szekvencia diagram ábrázolja az egyszerű felhasználói körrel rendelkező felhasználói interakciót folyamatát. A keresés, letöltés, megjegyzés folyamatok végrehajtása hasonló, ezért egy szekvencia diagramon lettek ábrázolva. Első lépésként a CAFF-rendszer ellenőrzi hogy ezek a jogok ténylegesen megvannak-e. Ha nincsenek akkor a kérések feldolgozása sem indul-el, hasonlóan a következő szekvencia diagramhoz. A műveletek végén visszatér a rendszer az eredménnyel, ami lehet sikeres vagy sikertelen (például feltöltés során nem érvényes a CAFF fájl, lekérdezni kívánt CAFF fájl nem található).

![image](https://user-images.githubusercontent.com/50055926/194430011-821ad7e5-0116-4a0d-ba71-1583d858521e.png) \
*9. ábra: Adminisztrátor szerepkör által elérhető műveletek szekvencia diagramja*

A szekvencia diagram az adminisztrátori jogosultsággal elérhető interakciók folyamatábrát írja le. Az interakciók kezelése megegyezik a felhasználói kérésekével, viszont a jogok ellenőrzése máshogy történik, ezt szemlélteti a diagram(az interakciót kezelő megegyező részek le lettek egyszerűsítve). Jogosultságot igénylő kérés feldolgozása előtt a rendszer ellenőrzi a jogokat és csak adminisztárori jogokkal indítja el a kérést, majd a végén az eredményt jelzi a felhasználó felé.

# Tesztelési tervek

## Funkcionalitás

A funkcionalitás teszteléséhez az egyik választott eszköz a Unit tesztek, hogy a megfelelő modulok az elvárt szolgáltatásokat biztosítsák.

Másik eszköz az e2e tesztelés melyben az egész rendszer funkcionalitását teszteljük manuálisan vagy automatikusan.

## Biztonsági
Biztonsági tesztelésben segítségül vesszük a már létező statikus kódellenőrző programokat hogy kiszűrjük a tipikus, gyakori hibákat a fejlesztés során.
Egyik ilyen eszköz a Sonarlint ami beépül a fejlesztő környezetekbe, vagy futtatható magában is.

A statikus kódelemzők sokszor képesek betartani kódolási konveciókat (Coding Standard), és kód stílusokat (Coding style) is. Ezekre platform specifikus eszközöket válaszottunk az általános Sonarlint ajánlások mellett. A webes felület-en azt a feladatot ESLint végzi el, melyben az alapértelmezett ajánlásokat fogjuk használni, kiegészítve kód formázási szabályokkal, míg Pythonban a pep8 könyvtárat fogjuk használlni, a PEP8 szabvánnyal.

Az alkalmazás kritikus része a CAFF feldolgozó ezért ennek az ellenőrzéséhez több eszközt is használni fogunk a Sonarlint-en kívül.
Mivel ebben a modulban nincs garbage collector, így a memóriakezelésre figyelni kell, a hibákat minnél hamarabb kiszűrni, ezért a memóriakezelést valgrind-el fogjuk ellenőrízni.
Másik eszköz az infer ami segíthet a hibák hamarabbi megtalálásában.

A szerepkörök biztosítása is lényeges figyelmet igényel, így a különböző funkciók elérése tesztelve lesz különböző szerepkörökkel: vendég(nincs belépve), felhasználó, adminisztrátor.

A naplózás ellenőrzése is a központban van, itt a tesztelés célja a naplófájlok formátumának ellenőrzése(feldolgozható, kereshető) és a hozzáférés engedélyek megvizsgálása.