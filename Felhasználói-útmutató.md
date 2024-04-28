# Web kliens

***

## Regisztráció és bejelentkezés

Az első oldalon választhatunk bejelentkezés és regisztráció között.

![image](https://github.com/AelinGalathyn/PoBa/assets/70639095/2d260724-4741-4418-9b26-281163116c5a)

### Regisztráció

![image](https://github.com/AelinGalathyn/PoBa/assets/70639095/fb33d454-3d70-4fc4-b495-b8f948f2ae9b)

A regisztrációhoz szukségünk van egy felhasználónévre, jelszóra, és egy UNAS webshophoz tartozó API kulcsra.
Az UNAS API kulcs elkészítéséhez [itt](https://unas.hu/tudastar/admin/api-kapcsolat?search=api) találsz segítséget. **Kérjük készítéskor hagyj meg minden hozzáférést!**

Sikeres regisztráció után visszakerülünk a bejelentkezéshez.

### Bejelentkezés

Helyes bejelentkezési adatok megadása után átkerükünk a főoldalra.

***
## Főoldal

![image](https://github.com/AelinGalathyn/PoBa/assets/70639095/b9a31423-cd7e-4313-85cc-3046e13ff6a3)

### Rendelések

![image](https://github.com/AelinGalathyn/PoBa/assets/70639095/43bd464d-22c9-44fd-9b27-5f0637618fae)

A Rendelések komponensben időrendi sorrendben jelennek meg a legfrissebb beérkező rendelések. Itt láthatjuk a rendelések azonosítóját, a megrendelő nevét, a beérkezés dátumát és amennyiben a GLS, MPL vagy FoxPost szállítja ki, a cég logóját.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/156efe34-b78d-4fe2-834c-9abaf3f40c91)

Itt láthatjuk amint az egér rávezetésével aktívvá tesszük a Rendelések komponenst egy görgethető mehanizmus jelenik meg, mely lehetővé teszi a maximum 15 rendelés egyszerű kiíratását még ilyen kis felületen is.

### Termékek

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/ccc41d3f-b42c-466f-afb4-8f9837308b1d)

A Kifogyó termékek komponens ugyan úgy időrendi sorrendben jeleníti meg a legújabban 10 vagy az alatti darabszámú termékeket. A megjelenítés során láthatjuk a termék nevét, darabszámát és a darabszámhoz egy figyelmeztető ikont, amely sárga, ha még nem fogyott ki teljesen, majd piros, amint a termék teljesen kifogyott.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/c4548b46-f4d8-41b9-a4ae-c728ea222821)

Hasonlóan a Rendelések komponenshez itt is van beépített görgetéses mehanizmus amint az egér rávitelével aktívvá tesszük a felületet, ezzel ugyan csak elősegítve maximum 15 legfrissebben kifogyó termék megjelenítését.

### Statisztika

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/ef51ac9e-5371-439d-89ce-a151e0bc3b5d)

Alap állapotában 2 darab vonalas ábrát láthatunk a Statisztika alatt, melyek leírásában látszik, hogy heti lebontásban van ábrázolva a bevétel illetve az eladások száma. Közvetlen az ábrák alatt található 1-1 darab kapcsoló, mellyel az állapotot át lehet állítani fánk típusú ábrává.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/84ba2739-67c1-40fc-a203-62b6128dcd62)

Itt láthatjuk, amint mind a 2 ábra állapota át lett váltva a kapcsolók segítségével.

### Oldal sáv

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/c7b28b0b-674a-45c7-8156-319868f267a6)

Az oldal sávon található a weboldal navigációja, ahol van egy a képen is beaktivált kapcsoló, melyen megjelenítődik az összes a felhasználóhoz kapcsolt webshop, melyek között kattintással tudd váltogatni dinamikusan. Ezen felül dinamikusan van megjelenítve rajta az aktuális felhasználó neve, illetve a weboldal logója, mely rákattintással azonnal visszavisz a főoldalra.

## Rendelések oldal

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/5c3b8f7c-c3ac-4139-a8d3-0760e07442c9)

A Rendelések menüpontra rákattintva az oldalsávról a Rendelések fülön találjuk magunkat.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/d0bdf0d3-2a80-4cef-b1e1-2ec6ac403680)

Itt látható, ahogy az egér mozgatásával láthatjuk aktuálisan melyik rendelés felett vagyunk, amely egyben jelzi is a felhasználónak, hogy ez egy kattintható felület.

### Rendelés

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/7635d245-aea7-4438-9150-23bdd0f35b46)

A rendelésre való kattintás után az adott rendelésnek az oldalán találhatjuk magunkat, ahol olyan hasznos információkat tudhatunk meg a rendelésről, mint a megrendelő adatai, a rendelésben található termékek minimális adatai illetve egy vissza nyíl ikon szolgál arra, hogy a Rendelések fülre vissza tudjunk térni.
