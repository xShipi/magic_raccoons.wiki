# Követelemények

Ebben a fejezetben összefoglaljuk a webshoppal kapcsolatos követelményeket. A használati eseteken keresztül felsoroljuk a rendszerrel szemben támasztott funkcionális követelményeket. Kifejtjük továbbá a rendszerrel szemben támasztott biztonsági követelményeket, az azokhoz szükséges funkcionalitásokat és értékeljük az alkalmazás assetjeit.

## Funkcionális követelmények

Jelen részfejezetben felsoroljuk a funkcionális követelményeket bemutatjuk a rendszer Use-case diagramját, melyen minden követelmény megtalálható. A rendszer felhasználóit két csoportba soroljuk. A felhasználók csoportjába tartoznak a hagyományos vásárlók, az adminisztrátorok pedig az alkalmazás üzemeltetéséért felelnek. A webshop finomított funkcionális követelményei a következők:
1. A falhasználóknak tudniuk kell regisztrálni.
1. A felhasználóknak tudniuk kell bejelentkezni.
1. A felhasználóknak tudniuk kell CAFF file-okat feltölteniük.
1. A felhasználóknak tudniuk kell CAFF file-okat letölteniük.
1. A felhasználóknak tudniuk kell CAFF file-okat böngészniük, nézegetniük, keresniük.
1. A felhasználóknak tudniuk kell CAFF file-okhoz megjegyzést hozzáfűzniük.
1. A rendszer adminisztrátorainak tudniuk kell a képekhez fűzzött megjegyzéseket módosítaniuk.
1. A rendszer adminisztrátorainak tudniuk kell a képeket törölniük.

A rendszer Use-case diagrammja az 1.ábrán látható:


![image](https://user-images.githubusercontent.com/61625324/194158125-0088ac4b-e9a2-49b5-ba9a-627859b4ed83.png) \
*1. ábra: A rendszer use case diagramja*

## Biztonsági követelmények

Ebben a fejezetben ismertetjük az alkalmazás biztonsági követelményeit a funkcionális követelmények ismeretében. Célunk a rendszer határainak definiálása és a károkat okozó működés megakadályozása. A biztonsági követelményeket a CIA és AAA módszerek alapján modelleztük, ezek alapján hat kategóriába sorolhatjuk:
### Bizalmasság (confidentiality):
* A felhasználók csak a saját személyes adatait láthatják.
* A CAFF és CIFF file-ok adatait a felhasználók nem láthatják.
* A képekhez fűzött megjegyzéseket a felhasználók is láthatják.
* A jelszónak megfelelően biztosítottnak kell lennie.                                        // Ez szerintem nem ide tartozik @Bence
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
A támadó megpróbálhatja leállítani a rendszert, vagy annyi kérést intézni felé, hogy ne tudja kiszolgálni a valós felhasználóit. Utóbbit például úgy próbálhatja meg minél gyorsabban elérni, hogy sosem fejezi be a handshake-et a szerverhez csatlakozáskor, így feleslegesen hosszan életbentartva minden elindított handshake során egy session-t.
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

![image](https://user-images.githubusercontent.com/35422187/194508938-478e9ce3-e86c-49eb-98aa-5032cc60e490.png)
*4. ábra: A rendszer komponens diagramja*
## A rendszer struktúrája
A rendszer interfészeinek leírása:
* **Felhasználói fiók létrehozása:** Ezen az interfészen tudják létrehozni a felasználók a sajét fiókjukat.
* **Bejelentkezés:** Ezen az interfészen ekresztül tudnak a felhasználók belépni a rendszerbe.
* **Felhasználói adat módosítása:** A felhasznélók ezen az interfészen keresztül képesek az adataik módosítására.
* **Felhasználói adat lekérdezése:** Ez az interfész szolgál az egyes felhasználóak adatainak lekérdezésére.
* **Fájl feltöltése:** Ezen az interfészen keresztül lehet új CAFF fájlokat feltölteni a rendszerbe.
* **Fájl letöltése:** Ezen az interfészen keresztül lehet a CAFF fájlokat letölteni a rendszerből.
* **Fájl keresése:** A felhasználók ezen az interfészen keresztül tudnak kereseni a különböző CAFF fájlok között.
* **Fájlhoz megjegyzés hozzáfűzése:** Ez az interfész szolgál arra hogy a felhasználók megjegyzéseket fűzzenek a CAFF fájlokhoz.
* **Fájl módosítása:** Ezen az interflszen keresztül tudják az adminisztrátorok a CAFF fájlokhoz kapcsolodó adatokat mdósoítani.
* **Fájl törlése:** Az adminisztrátorok ezen az interfészen keresztül tudják törölni a CAFF fájlokat.

A felhasználói adatok és CAFF-ok adatbázisa két adatbázis, hogy megefelelően el legyenek váasztva egymástól. Ezekhez az adatbázisokhoz külön-külön tartozik egy logikai komponenst ami a szükséges kéréseket végrehajtja. Mivel a CAFF-on végzett műveletek elvégzése előtt a rendszernek figyelembe kell vennie a felhasználói szerepköröket, így a kettő logikai komponensnek kommunikálnia kell egymással, vagyis a CAFF komponens egy meghatározott interfészen keresztül eléri a felhasználók jogköreihez tartozóm és a számára szükséges felhaszháló azonosító adatokat. Hogy a rendszerben történő események utológ is kereshetőek legyenek, esetleg javításai, vagy egyéb okokból, mind a kettő komponens naplózza tevékenyégeit.

Az architektúra tervezésénel fontos rendszerhez biztonsági követelmények pontos leírása hogy a későbbi szakaszokban már ezekre fel tudjuk készülni, ezért az architektúra terveket kiegészítettük ezen adatokkal az UMLsec szabványt használva.

![image](https://user-images.githubusercontent.com/50055926/195293817-af6ec3cc-f146-4ac9-bbbc-ae11271e18ef.png)
*5. ábra: A rendszer komponens diagramja UMLsec kiegészítesekkel*

A rendszer szempontjéból a legfontosabb erőforrásokat a naplók és az adatbázisok jelenik, amit a **<<critical>>** sztereotípiával jeleztünk. A követelemények pontos dokumentációja érdekében tagged-value-kal is ellátuk ezeket. A rendszerben különböző komponensek függenek egymástól, az ezek során felmerülő bizontsági követeleményeket szintén sztereotípiával jeleztünk. A felhasználók felé elérhető interfészeken tagged-value-k jelzik azokat az aspektusokat amikre ügyelni kell az interakció során.

## A rendszer viselkedése
A rendszer use-case-eihez tartozik egy szekvencia leíró szekvencia diagram, ezeken a rendszer magas szintű viselkedése található, így a funkciók részletes megoldása az implementációra van bízva. A rendszerben történő események naplózva vannak, viszont ez explicit nem szerepel az ábrákon, megjegyzésként van megjelenítve a könnyebb átláthatóság érdekében.

![image](https://user-images.githubusercontent.com/50055926/194429742-d06264e9-51ca-42c1-ad95-4264a1443752.png) \
*6. ábra: Opcionális regisztrációt és belépést ábrázóló szekvencia diagram*

A rendszer eléréshez kötelező a regisztráció, így azt biztonsítani kell hogy csak a megfelelő autentikáció után várjon elérhetővé a rendszer. Sikertelen belépés vagy regisztráció után ezt az eseményt jelzi a rendszer.

![image](https://user-images.githubusercontent.com/50055926/194429947-6bf4dae0-824a-4c92-af6d-5edb455f7f8e.png) \
*7. ábra: Felhasználói szerepkör által elérhető műveletek szekvencia diagramja*

A szekvencia diagram ábrázolja az egyszerű felhasználói körrel rendelkező felhasználói interackiót folyamatát. A feltöltés, letöltés, megjegyzés folyamatok hajthatóak végre, viszont mielőtt ez megtörténne a CAFF-rendszer ellenőrzi hogy ezek a jogok ténylegesen megvannak-e. Ha nincsenek akkor a kérések feldolgozása sem indul-el, hasonlóan a következő szekvencia diagramhoz. A műveletel végén visszatér a rendszer az eredménnyel, ami lehet sikeres vagy sikertelen (például feltöltés során nem érvényes a CAFF fájl).

![image](https://user-images.githubusercontent.com/50055926/194430011-821ad7e5-0116-4a0d-ba71-1583d858521e.png) \
*8. ábra: Adminisztrátor szerepkör által elérhető műveletek szekvencia diagramja*

A szekvencia diagram az adminisztrátori jogosultsággal elérhető interakciók folyamaátát írja le. Hasonlóan a felhasználói kérésekhez a kérés feldolgozása előtt a rendszer ellenőrzi a jogokat és csak adminisztárori jogokkal indítja el a kérést. Majd a végén az eredményt jelzi a felhasználó felé.

# Tesztelési tervek

## Funkcionalitás

A funkcionalitás teszteléséhez az egyik választott eszköz a Unit tesztek, hogy a megfelelő moduluk az elvárt szolgáltatásokat biztosítsák.

Másik eszköz az e2e tesztelés melyben az egész rendszer funkcionaltását teszteljük manuálisan vagy automatikusan.

## Biztonsági
Biztonsági tesztelésben segítségül vesszük a már létező statikus kódellenörző programokat hogy kiszűrjük a tipikus, gyakori hibákat a fejlesztés során.
Egyik ilyen eszköz a Sonarlint ami beépül a fejlesztő környzetekbe, vagy futtatható magában is.

Az alkalmazás kritikus része a CAFF feldolgó ezért ennek az ellenőrzéséhez több eszközt is használni fogunk a Sonarlint-en kívül.
Mivel ebben a modulban nincs garbage collector, így a memórakezelésre figyleni kell a hibákat kiszőrni, ezért a memórakezelést vargrind-et fogunk használni.
Másik eszköz az infer ami segít a hibákat ellenőrízni.

A szerepkörök biztosítása is lényeges figyelmet igényel, így a különböző funciók elérése tesztelve lesz különböző szerepkörökkel: vendég(nincs belépve), felhasználó adminisztrátor.

A naplózás ellenörzése is a központban van, itt a tesztelés célja a naplófájlok formátumának ellenőrzése(feldolgozható, kereshető) és a hozzáférés engedélyek megvizsgálása.

