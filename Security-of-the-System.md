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
- .env: ebben vannak (biztonsági megfontolásokból) konfigurálandó értékek, mint például a jelszavak, melyeket érdemes generálni, illetve a felhasználónevek, de mindenképpen megkönnyíti a rendszer újbóli üzembehelyezését. További részletek itt találhatók: https://github.com/xShipi/magic_raccoons/wiki/Handbook.
- compose.yaml
- dockerfile

Továbbá korlátoztuk az alkalmazás által befolyásolható tárterületet a caff mappára a docker-en belül.
Hogy minimalizáljuk a támadó eszköztárát, ügyeltünk arra, hogy valóban csak az applikáció szempontjából elengedhetetlen könyvtárakat importáljuk, különös tekintettel a python os moduljára, melyből csak a makedirs és a listdir függvényeket importáltuk. (A caff file-ok feldolgozása kapcsán volt erre szükség, hogy külön mappában tudjuk létrehozni a publikus és a privát tartalmakat, illetve hogy a generált képeket megtaláljuk a fájlrendszerben és egy gif fájlá konvertáljuk összeségüket.) A felesleges import-ok kiszűrésében a PEP8 és a Sonarlint is segítségünkre volt.
Ügyeltünk arra is, hogy felesleges végpontokat ne hozzunk létre.