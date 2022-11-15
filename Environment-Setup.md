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

`/backend/.env`

```env  
# MySQL variables 
MYSQL_ROOT_PASSWORD="<Generált jelszó>"  
MYSQL_DATABASE="caffshop"  
MYSQL_USER="caffshop"  
MYSQL_PASSWORD="<Generált jelszó>"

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

...