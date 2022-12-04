# A rendszer biztonsága

## Bizalmasság szempontjából
Jelszóhoz kötött a bejelentkezés. Csak bejelentkezés után érhetők el az alkalmazás funkciói, így a felhasználói adatokhoz sem lehet bejelentkezés nélkül hozzáférni. A bejelentkezett felhasználó csak a saját adataihoz fér hozzá.
A CAFF és CIFF file-ok metaadataihoz nem férnek hozzá a felhasználók, mivel ezen adatok egy metadata.json nevű fájlba kerülnek egy-egy CAFF file feltöltése után, melyet teljesen elszeparáltan tárolunk a filerendszerben a publikus adatoktól. CAFF-okra szintén ez vonatkozik. Mind a CAFF file-hoz való hozzáférés, mind a metaadatokhoz való hozzáférés korlátozott a követelményeknek megfelelően.
A CAFF-ok előnézetei és a kommentek publikusak.

## Integritás szempontjából

A CAFF fájlok formátumára jellemző követelményeket mind ellenőrzi a CAFF parser.
- Ha a CAFF első blokkja nem a header-nek megfelelő, akkor nem olvassuk tovább, és a "Wrong CAFF:Header block id!" üzenettel térünk vissza
- Ha a CAFF magic nem jó, akkor "Wrong CAFF Magic!" üzenettel térünk vissza és nem olvassuk tovább a fájlt
- Ha több credit blokkot találunk egy CAFF-ban a MultipleCreditsException-el térünk vissza
- CIFF olvasásakor, ha a lehetséges magic értékektől eltérőt talál, nem olvassa tovább a file-t, és a "Wrong CIFF magic" üzenettel tér vissza
- Bármilyen hiba esetén a megfelelő hibaüzenet bekerül a metadata.json file-ba. Nem létező block id esetén az "Unknown block id in file!" üzenet.


A felhasználók csak saját adataikat módosíthatják belépés után
Felhasználók csak a saját fiókjukat törölhetik belépés után
Az adminisztrátorok minden felhasználó hozzászólását, törölhetik
Az adminisztrátorok minden felhasználó CAFF fájlját törölhetik
Az adminisztrátorok törölhetnek felhasználókat
Csak CAFF típusú fájlt lehet feltölteni

## Elérhetőség szempontjából

A szerver által biztosított funkcionalitásokat interneten keresztül érhetik el a felhasználók.

## Autentikáció és autorizáció szempontjából
A legbiztonságosabb és legidő- és energiatakarékosabb megoldásnak a KeyCloak autentikációs szolgáltatását használjuk, mely gondoskodik a jelszavak hash-eléséről és titkosításáról. Illetve segítségével mind szerepkörök, mind egyéni felhasználók szerint biztonságosan kezeli az alkalmazás a jogosultságokat. A felhasználók csak a saját adataikhoz férnek hozzá, és ezeket is a KeyCloak által biztosított felületen tudják kezelni. A szerviz használatával nincs szükség semmilyen jelszó eltárolására az alkalmazás adatbázisában - ezzel is csökkentve a támadó felületet. Arra is jó ez a szolgáltatás, hogy kényelmesen beállíthatók vele Password Policy-k, melyek teljesülését regisztrációkor ellenőrzi. Ezt az alábbi módon lehet megtenni:
Tehát végül nem csak az ígért megkötéseket, melyek a jelszó hosszára, illetve a tartalmazott számjegyek számára vonatkoznak, hanem egyéb megkötéseket is könnyen beállíthattunk. Mindezekkel elősegítettük, hogy a felhasználónak ne legyen könnyen kitalálható jelszava, illetve, hogy időnként frissítse azt.
Az alkalmazás funkciói bejelentkezés után érhetők csak el. Két féle szerepkört különböztetünk meg: adminisztrátorit és alap felhasználóit.
Az alapfelhasználók a következő funkciókat érik el:
- Regisztráció
- bejelentkezés
- CAFF file-ok feltöltése
- CAFF file-ok letöltése
- CAFF file-ok böngészése
- CAFF file-ok szűrése
- CAFF file-okhoz megjegyzés hozzáfűzése

Az adminisztrátorok mindent tudnak, amit az alapfelhasználók, kiegészítve a következő funkciókkal:
- képekhez fűzött megjegyzéseket módosítani
- képeket törölni.

A felhasználó törlése szerepkörhöz között - csak saját magát tudja törölni a felhasználó, illetve adminisztrátor bárkit
Más felhasználók CAFF fájljainak és megjegyzéseinek törlése admin szerepkörhöz kötött
## Auditálás szempontjából
A beérkező felhasználói kérések naplózásra kerülnek, függetlenül a szerepkörüktől. Ezzel követhetővé tesszük az eseményeket, így kiszűrhetők a gyanús kéréseket, 

## További biztonsági lépések
Az alkalmahzás konténerizált, ezért könnyen hordozható, ráadásul bármilyen probléma esetén lehetővé teszi, hogy a lehető legrövidebb ideig essenek ki az alkalmazás szolgáltatásai, hiszen egy előre bekonfigurált rendszerről van szó, melyet bármikor bármilyen gépen el lehet indítani. Erről gondoskodnak a következő artifaktok:
- /backend/requirements.txt: tartalmazza a telepítendő python könyvtárakat
- .env: ebben vannak (biztonsági megfontolásokból) konfigurálandó értékek, mint például a jelszavak, melyeket érdemes generálni, illetve a felhasználónevek, de mindenképpen megkönnyíti a rendszer újbóli üzembehelyezését. További részletek itt találhatók: https://github.com/xShipi/magic_raccoons/wiki/Environment-Setup.
- compose.yaml
- dockerfile

##  Támadó modellek elleni mechanizmusok
A veszélyforrások rendszerezéséhez a STRIDE keretrendszert használjuk.
#### Megszemélyesítés (spoofing)
A támadás:
Bármilyen regisztrálatlan, külső szereplő indíthat olyan támadást, melynek során regisztrált alap felhasználónak vagy adminisztrátornak adja ki magát, és így próbál a rendszer felé kéréseket küldeni.
Védekezés:
- KeyCloak-ban role-ok létrehozása, jogosultságok beállítása.
- JWT access token használata és ellenőrzése.
- A jogosultsági kérdéseket a KeyCloak kezeli.
- A végpontok meghívása előtt már lefut az access token ellenőrzés.
- regisztrált, bejelentkezett user-t # TODO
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