# Fejlesztői környezet kialakítása

A fejlesztői környezet egy picit eltér az éles rendszertől, mivel a használlt technológiák nyújtanak fejlesztést segítő eszközöket(pl.: hot reload, ez mind frontend és backend, vagy részletes hibaüzenetek, amiket éles rendszerben nem íllik megjeleníteni) amiket használunk a gyorsabb, kényelmesebb fejleszési élmény érdekében.

## Backend indítása
Első lépésként repo gyökér mappajából ki kell adni a következő parancsot
```shell
docker compose up
```
Ezután a létrejött caff konténert töröljük. Majd utánna hozzuk létre újból: 
```shell
docker compose run -d --entrypoint /bin/sh -p 8000:80 caff
```
Ezzel azt értük el hogy a konténerben egy shell indul el, és nem a python backend code, vagyis a shell hozzáférésen
keresztül a feljesztők maguk indíthatják el, példáól kódváltoztatás után a következő paranccsal a konténer `/caff/backend` mappájából:
```shell
uvicorn main:app --reload --port 80 --host 0.0.0.0
```

## Frontend indítása
A repo `/frontend` mappájából kell kiadni a következő parancsot:
```shell
yarn dev
```

# Éles környezet indítása
Az éles környezet indítása hasonló a fejlesztőihez, itt a sebesség és stabilitás fontos. 

## Backend indítása
Első lépésként it is repo gyökér mappajából ki kell adni a következő parancsot:
```shell
docker compose up
```

## Frontend indítása
A repo `/frontend` mappájából kell kiadni a következő parancsot:
```shell
yarn start
```

# Admin felhasználói jogok kiosztása
A magasabb jogok kiosztása a Keycloak felületén történik.

A *Users* fülön válasszuk ki a felhasználót akinek a jogokat akarjuk adni:
![image](https://user-images.githubusercontent.com/50055926/205485463-6f3e5a6b-f169-45c4-9b50-c0c1d46a8e99.png)

A *Role* mapping fülön tudjuk hozzáadni role-t, amit a környezet létrehozása fejezetben csináltunk:
![image](https://user-images.githubusercontent.com/50055926/205485513-512d4d4a-2a3a-40f6-8693-0b082b94f762.png)
![image](https://user-images.githubusercontent.com/50055926/205485575-5e38c238-1f20-440b-a6ff-cd1dcf638338.png)

Ha a jogot el akarnánk venni akkor az *Unassign* gombal megtehetjük:
![image](https://user-images.githubusercontent.com/50055926/205485649-7808f1e5-e6ae-40b1-901c-6ab0d20d5467.png)

