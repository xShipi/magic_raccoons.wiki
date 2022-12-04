# Előfeltételek
 * Docker
 * Node.JS
 * Python

Ajánlott fejlesztőkörnyezet: VSCode

# Környezeti változók beállítása
A Docker-ben a szükséges paraméterek környezeti változók formájában vannak megadva, és nincsenek verziókezelve. \
A lokális fejlesztés során érdemes ezeket egy .env fájlba lementeni. A jelszavakhoz ajánlott egy generátor használata, \
melyben a megfelelelő méret beállítása (ajánlott a legalább 24) és a speciális karakterek engedélyezése.

_<...>_ karakterek közötti részt ki kell cserélni a lokálisan generált részekre, persze a többi is cserélhető.

> Megjegyzés: A generált jelszavak **NE** legyenek újrafelhasználva!

> Megjegyzés: A felhasználó nevek a lokális fejlesztéshez vannak megadva, éles rendszerben az admin és hasonló nevek használata NEM ajánlott

`.env`

```env  
# MySQL variables 
MYSQL_ROOT_PASSWORD="<Generált jelszó>"  
MYSQL_DATABASE="caffshop"  
MYSQL_USER="caffshop"  
MYSQL_PASSWORD="<Generált jelszó>"
DATABASE_URL="mysql+mysqlconnector://<MYSQL_USER>:<MYSQL_PASSWORD>@mysql:3306/<MYSQL_DATABASE>"

# PostgreSQL variables
POSTGRES_DB="keycloak"
POSTGRES_USR="keycloak"
POSTGRES_PASSWORD"<Generált jelszó>"

# Keycloak variables
KEYCLOAK_ADMIN="admin"
KEYCLOAK_ADMIN_PASSWORD="<Generált jelszó>"
KEYCLOAK_REALM_URL="http://localhost:8080/realms/caffshop" # Keylocak realm elérési útja

# App variables
UI_URL="http://localhost:3000" # Frontend elérési útja
```

`/frontend/.env.local` vagy `/frontend/.env`
```env  
# Keycloak settings
KEYCLOAK_ID="caffshop-client" # Keycloak-ban a kliens ID-je
KEYCLOAK_SECRET="< Keycloak álltal a kliensnek generált secret>"
KEYCLOAK_ISSUER="http://localhost:8080/realms/caffshop" # Keylocak realm elérési útja

# NextAuth variables
# Generate secret with: openssl rand -base64 32
NEXTAUTH_SECRET="<Fenti paranccsal generált secret>"
# http://localhost:3000 in dev environment, otherwise the prod url
NEXTAUTH_URL="http://localhost:3000"

# App variables
NEXT_PUBLIC_API_URL="http://localhost:8000"
NEXT_PUBLIC_CLIENT_ID="caffshop-client" # Keycloak-ban a kliens ID-je
```
# Docker futtása
A **/backend** mappába lépve adjuk ki a következő parancsot:

```bash
docker compose up
```

Ezután várjunk egy keveset hogy elinduljanak az adatbázisok és a Keycloak.
# Keycloak beállítása
## Realm beállítása

Indulás után a [localhost:8080/admin](localhost:8080/admin) linken keresztül elérhető a Keycloak admin felülete. Ekkor a felhasználónév a KEYCLOAK_ADMIN értéke, míg a KEYCLOAK_ADMIN_PASSWORD a jelszó lesz. Ezeket használva lépjünk be!

Bejelentkezés után a következő felület fogad minket:
![Keycloak admin felület](https://user-images.githubusercontent.com/50055926/201993029-ffc85d80-8fa4-4f23-95bf-4ca46c5e845d.png)

Nyissuk le a realm választó menüt, és csináljunk egyet **'caffshop'** névvel (ez név fog majd szerepelni a keycloak url-ekben): \
![New realm gomb](https://user-images.githubusercontent.com/50055926/201993365-97ffa377-5279-427c-9a0b-199aa7620da7.png) \
![New realm page](https://user-images.githubusercontent.com/50055926/201993853-14cc99bb-6128-4a67-8257-31f58b3b97d0.png)

Kapcsoljuk be a regisztrációt, hogy tudjunk fiókokat létrehozni:
![Enable user registration](https://user-images.githubusercontent.com/50055926/201998180-8908bbf7-f11a-47ba-9ffa-dd2fe9aabb5c.png)

## Kliens beállítása frontendnek

Csináljunk egy új klienst a frontend számára. Ekkor **KEYCLOAK_ID** változó értékének a client ID-nak kell lennie: 
![Create new client](https://user-images.githubusercontent.com/50055926/201994357-8275efd3-4474-4573-9acc-e1e8291a83e1.png) \
![Fill in form](https://user-images.githubusercontent.com/50055926/201995014-6e452348-f2a9-4012-b543-55c5590ae9a1.png) \
![Set confidental type](https://user-images.githubusercontent.com/50055926/201995435-21e13aee-37b3-4a35-95b2-8c438ed5f7dd.png)

Miután létrejött a kliens állítsuk be rajta a következőt:
![Set callback url](https://user-images.githubusercontent.com/50055926/201998439-d8e575d8-a2e8-422b-a21e-c0720869ff19.png)

A kliens secret-jét másoljuk ki a Credentials menüből és adjunk ezt az értéket a **KEYCLOAK_SECRET** változónak:
![Copy secret](https://user-images.githubusercontent.com/50055926/201996118-0937c9dd-74f5-4e70-9a84-7969a2a9f874.png)

## Jelszó követelemények beállítása

Biztonsági szempontból fontos még a jelszavak tartalmához formátumát . Ezt az alábbi módon tehetjük meg:
![image](https://user-images.githubusercontent.com/101016752/205478393-d6d6deb6-670c-4090-b395-829dbd9a893e.png)

## Admin felhasználó beállítása
A felületen hozzunk létre új role-t az adminoknak:
![image](https://user-images.githubusercontent.com/50055926/205484384-c019ffd2-4244-450f-8729-f0c413456cd9.png)

Fontos figyelni a role nevére
![image](https://user-images.githubusercontent.com/50055926/205484436-04b15ee6-9de8-46d2-99e1-56ee1530972e.png)

