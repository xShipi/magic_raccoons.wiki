# A rendszer biztonsága

## Bizalmasság szempontjából
Jelszóhoz kötött a bejelentkezés. Csak bejelentkezés után érhetők el az alkalmazás funkciói, így a felhasználói adatokhoz sem lehet bejelentkezés nélkül hozzáférni. A bejelentkezett felhasználó csak a saját adataihoz fér hozzá.
A CAFF és CIFF file-ok metaadataihoz nem férnek hozzá a felhasználók, mivel ezen adatok egy metadata.json nevű fájlba kerülnek egy-egy CAFF file feltöltése után, melyet teljesen elszeparáltan tárolunk a fájlrendszerben a publikus adatoktól. CAFF-okra szintén ez vonatkozik. Mind a CAFF file-hoz való hozzáférés, mind a metaadatokhoz való hozzáférés korlátozott a követelményeknek megfelelően.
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

Az alkalmazás konténerizált, ezért könnyen hordozható, ráadásul bármilyen probléma esetén lehetővé teszi, hogy a lehető legrövidebb ideig essenek ki az alkalmazás szolgáltatásai, hiszen egy előre bekonfigurált rendszerről van szó, melyet bármikor bármilyen gépen el lehet indítani. Erről gondoskodnak a következő artifaktok:
- /backend/requirements.txt: tartalmazza a telepítendő Python könyvtárakat
- .env: ebben vannak (biztonsági megfontolásokból) konfigurálandó értékek, mint például a jelszavak, melyeket érdemes generálni, illetve a felhasználónevek, de mindenképpen megkönnyíti a rendszer újbóli üzembehelyezését. További részletek itt találhatók: https://github.com/xShipi/magic_raccoons/wiki/Environment-Setup.
- compose.yaml
- dockerfile

## Autentikáció és autorizáció szempontjából
Azt a döntést hoztuk, hogy egy ipari szinten is jól bevált módszert alkalmazunk autentikáció és autorizációs szolgáltatásnak. Ezt indokolja a biztonság szem előtt tartása, illetve, hogy lehetőséget se adjunk az implementációkból (fejlesztői mulasztásokból) eredő hibáknak. A KeyCloak autentikációs szolgáltatására esett a választásunk. A szolgáltatás gondoskodik a jelszavak hash-eléséről és titkosításáról. Illetve segítségével mind szerepkörök, mind egyéni felhasználók szerint biztonságosan kezeli az alkalmazás a jogosultságokat. A felhasználók csak a saját adataikhoz férnek hozzá, és ezeket is a KeyCloak által biztosított felületen tudják kezelni. A szerviz használatával nincs szükség semmilyen jelszó eltárolására az alkalmazás adatbázisában - ezzel is csökkentve a támadó felületet. Arra is jó ez a szolgáltatás, hogy kényelmesen beállíthatók vele Password Policy-k, melyek teljesülését regisztrációkor ellenőrzi. Ezt az alábbi módon lehet megtenni:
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

A felhasználó törlése szerepkörhöz kötött - csak saját magát tudja törölni a felhasználó, illetve az adminisztrátor bárkit.
A felhasználói adatokat csak saját magának tudja szerkeszteni minden felhasználó a KeyCloak felületén keresztül.

## Auditálás szempontjából

A beérkező felhasználói kérések naplózásra kerülnek, függetlenül a szerepkörüktől. Ezzel követhetővé tesszük az eseményeket, így kiszűrhetők a gyanús kérések. Emellett úgy döntöttünk, hogy nem az összes eseményt, hanem csak a legfontosabbakat naplózzuk (feltöltés, letöltés, olyan események ,amik adat változással járnak, hibakezelt események), mert a túl gyakori log-olás túlterhelheti a rendszert, mellyel egy eszközt adnánk egy potenciális támadó kezébe a rendszer szabotálására.

##  Támadó modellek elleni védekezés

A veszélyforrások rendszerezéséhez a STRIDE keretrendszert használjuk.

#### Megszemélyesítés (spoofing)

Támadások:

- Bármilyen regisztrálatlan, külső szereplő indíthat olyan támadást, melynek során regisztrált alap felhasználónak vagy adminisztrátornak adja ki magát, és így próbál a rendszer felé kéréseket küldeni.
- Előfordulhat, hogy egy alapfelhasználó adminisztrátornak adja ki magát és megpróbálja például más kommentjét vagy CAFF fájlját törölni, holott erre csak adminisztrátoroknak van jogosultsága.

Védekezés:

- KeyCloak-ban role-ok létrehozása, jogosultságok beállítása.
- JWT access token használata és ellenőrzése.
- A jogosultsági kérdéseket a KeyCloak kezeli.
- A végpontok meghívása előtt már lefut az access token ellenőrzés, így csak bejelentkezett felhasználóknak engedjük a végpont használatát.
- Ezután regisztrált, bejelentkezett user szerepkörét ellenőrizzük, ha adminisztrátori jogosultságra van szükség az adott funkció eléréséhez.

Támadás:

Egy felhasználó egy másik felhasználónak kiadva magát megpróbálhatja annak személyes adatait módosítani, vagy az ő nevében megjegyzést írni, fájl feltölteni stb.

Védekezés:
A fentieken kívül ügyeltünk arra is, hogy a grafikus felületen ne jelenjenek meg olyan elemek, melyek funkcióját az adott jogosultsági szinten lévő felhasználónak nem lenne szabad tudni használni.

Támadás:

Egy támadó, ha hozzáfér a webszerver és az autentikációs szerver közötti hálózathoz, megpróbálhatja megszemélyesíteni valamelyiküket és így kérést intézni a másikhoz.

Védekezés:
- KeyCloak-al generálható egy titkos kulcs, amit ismernie kell a kliensnek, különben nem tud kapcsolatba lépni az autentikációs szerverrel.

#### Hamisítás (tampering)

Támadás:
A támadó root jogosultsággal hozzáfér a fájlrendszer egészéhez.

Védekezés:
A konténer létrehozásakor az alkalmazást és függőségeit root jogosultsággal hozzuk létre, de a további műveletekhez már egy új user group-ot hozunk létre egy új felhasználóval. A group jogosultságát a /caff/data mappára korlátoztuk, hiszen egyedül ide írhat és innen olvashat az alkalmazás. Az alkalmazást ezzel a korlátozott jogosultsági körrel rendelkező user-el tudjuk csak elindítani a konténerbe lépve, így az alkalmazás is csak a /caff/data mappát éri el. 

Támadás:

CAFF fájlnak álcázva malware feltöltése.
Védekezés:
- CAFF és CIFF formátum ellenőrzése.

Támadás:

A felhasználói adatbázishoz hozzáférve átírhatják a felhasználók adatait, például akár adminisztrátori jogosultsággal is felruházhatnak egy alap felhasználót. Megkísérelhetik mindezt SQL injection-el.
Védekezés:
- Valgrind segítségével ellenőriztük, hogy biztonságosan kezeljük-e a memóriát.
- SonarLint használatával kiszűrtük a tipikusan hibákhoz vezető kódolási mintákat.
- python backend-en használt SQLAlchemy toolkit fel van készítve SQL injection ellen.

Támadás:

A log fájlok megmásításával akár el is fedhetők támadások, így akadályozva a rendszert abban, hogy észleljen egy adott támadást.
Védekezés:
- az rendszer eseményeit sql adatbázisba naplózzuk
- log-olásra csak GET végpont van, amelyhez csak az adminisztrátorok férnek hozzá.
- python backend-en használt SQLAlchemy toolkit fel van készítve SQL injection ellen.
- Valgrind segítségével ellenőriztük, hogy biztonságosan kezeljük-e a memóriát.
- SonarLint használatával kiszűrtük a tipikusan hibákhoz vezető kódolási mintákat.

Támadás:

Egy támadó, ha hozzáfér a webszerver és az autentikációs szerver közötti hálózathoz, megpróbálhatja az egymáshoz intézett kéréseit úgy módosítani, hogy egy sikertelen autentikáció sikeresnek hasson.

Védekezés:
- KeyCloak-ban role-ok létrehozása, jogosultságok beállítása.
- JWT access token használata és ellenőrzése.
- A jogosultsági kérdéseket a KeyCloak kezeli.
- A végpontok meghívása előtt már lefut az access token ellenőrzés, így csak bejelentkezett felhasználóknak engedjük a végpont használatát.
- Ezután regisztrált, bejelentkezett user szerepkörét ellenőrizzük, ha adminisztrátori jogosultságra van szükség az adott funkció eléréséhez.

#### Tevékenységek  letagadása (repudiation)

Probléma:

Egy adminisztrátor letagadhatná, hogy törölt egy kommentet vagy egy fájlt. A felhasználó letagadhatná egy fájl feltöltését vagy egy megjegyzés publikálását.
- az rendszer eseményeit sql adatbázisba naplózzuk
- logolásra csak GET végpont van, amelyhez csak az adminisztrátorok férnek hozzá.
- Python backend-en használt SQLAlchemy toolkit fel van készítve SQL injection ellen.

#### Információ szivárgás (information disclosure)

Probléma:

Ez a veszély bármilyen adattárolót, adatfolyamot vagy belső folyamatot érinthet. Például mivel a Parser C++ nyelven kerül implementálásra, ezért a memóriahasználatot is a fejlesztők "manuálisan" oldják meg. Hibás memóriahasználat esetén publikusan elérhető adatok közé kerülhetnek szenzitív adatok.

Védekezés:

- az rendszer eseményeit sql adatbázisba naplózzuk
- logolásra csak GET végpont van, amelyhez csak az adminisztrátorok férnek hozzá.
- python backend-en használt SQLAlchemy toolkit fel van készítve SQL injection ellen.
- Valgrind segítségével ellenőriztük, hogy biztonságosan kezeljük-e a memóriát.
- SonarLint használatával kiszűrtük a tipikusan hibákhoz vezető kódolási mintákat.
- nincsenek felesleges végpontok kivezetve.
- az alkalmazás csak a caff mappához fér hozzá.
- a publikus adatoktól külön tároljuk a védeni kívánt adatokat.
- a védeni kívánt adatokat tároló mappák neveit generáljuk, így nem találhatók ki könnyen.
- a lehető legkevesebb metódus importálunk külső könyvtárakból. Egész könyvtárak importálását kerültük.

Támadás:

Akár a felhasználó és a webszerver közötti kommunikációt is megpróbálhatják lehallgatni (vagy bármelyik másik komponensek közötti párbeszédet).

Védekezés:

- KeyCloak-ban role-ok létrehozása, jogosultságok beállítása.
- JWT access token használata és ellenőrzése.
- A jogosultsági kérdéseket a KeyCloak kezeli.
- A végpontok meghívása előtt már lefut az access token ellenőrzés, így csak bejelentkezett felhasználóknak engedjük a végpont használatát.
- Ezután regisztrált, bejelentkezett user szerepkörét ellenőrizzük, ha adminisztrátori jogosultságra van szükség az adott funkció eléréséhez.

#### Szolgáltatás-megtagadás (denial of service)

Támadás:

Inaktív session-ök fenntartásával próbálja terhelni a támadó a  renszdert.

Védekezés:
5 perc inaktivitás után kijelentkeztetjük a felhasználót.

Támadás:

A támadó megpróbálja kéréseivel túlterhelni a rendszert.

Védekezés:

Csak a legérdekesebb eseményeket, mint az adatbázist módosító kéréseket (a letagadhatatlanság miatt) és a különösebb hibákat naplóztuk, ezzel erőforrást megtakarítva.

Támadás:

A támadónak sikerül a rendszert leállítania.

Védekezés:

- mivel az alkalmazás konténerizáltan fut, ezért:
  - csak indirekten fér hozzá a számítógép erőforrásaihoz, korlátoltan
  - probléma esetén könnyen újra üzembe helyezhető, mivel jól fel van konfigurálva

#### Jogosultsági szint emelése (elevation of privilege)

Támadás:

SQL injection segítségével próbálja a támadó megváltoztatni a szerepkörét adminisztrátorra, így új jogosultságokat nyerve.

Védekezés:

A python backend felel azért, hogy biztosítsa az adatbázis elérését és módosíthatóságát. Mindezt az SQLAlchemy toolkit segítségével implementáltuk. A toolkit egyben védelmet biztosít az SQL injection ellen. Az SQLAlchemyben egyáltalán nem használunk natív SQL utasításokat, ami támadási lehetőség lenne. A speciális karakterek pedig URL encode-decode mechanizmussal biztosítva vannak.

## További megfontolások az alkalmazás minőségéért

Python FastAPI használatával készítettük el a backend Rest API-ját. Ennek előnyei:

- webes keretrendszerek között nagyon hatékonynak számít
- támogatja a konkurrens működést
- automatikus típusellenőrzést hajt végre a beérkező kérések paraméterein. Probléma esetén egy JSON üzenet formájában informál

## Tesztelés

A tervezés során leírt összes tesztelési módszer szerint tesztelésre került az alkalmazás.
A grafikus felületet manuálisan teszteltük.