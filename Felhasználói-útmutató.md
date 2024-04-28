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

Az oldal sávon található a weboldal navigációja, ahol van egy a képen is beaktivált kapcsoló, melyen megjelenítődik az összes a felhasználóhoz kapcsolt webshop, melyek között kattintással tudd váltogatni dinamikusan. Ezen felül dinamikusan van megjelenítve rajta az aktuális felhasználó neve, illetve a weboldal logója, mely rákattintással azonnal visszavisz a főoldalra és egy piros négyzet ikon egy nyillal kijelentkezteti a felhasználót egy kattintással, majd a Bejeneltkezés oldalra navigálja.

## Rendelések oldal

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/5c3b8f7c-c3ac-4139-a8d3-0760e07442c9)

A Rendelések menüpontra rákattintva az oldalsávról a Rendelések fülön találjuk magunkat.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/d0bdf0d3-2a80-4cef-b1e1-2ec6ac403680)

Itt látható, ahogy az egér mozgatásával láthatjuk aktuálisan melyik rendelés felett vagyunk, amely egyben jelzi is a felhasználónak, hogy ez egy kattintható felület.

### Rendelés

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/7635d245-aea7-4438-9150-23bdd0f35b46)

A rendelésre való kattintás után az adott rendelésnek az oldalán találhatjuk magunkat, ahol olyan hasznos információkat tudhatunk meg a rendelésről, mint a megrendelő adatai, a rendelésben található termékek minimális adatai illetve egy vissza nyíl ikon szolgál arra, hogy a Rendelések fülre vissza tudjunk térni.

## Termékek oldal

A Termékek menüpontra rákattintva az oldalsávról a Termékek fülön találjuk magunkat.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/a9a8bd2e-668a-484c-8e57-ebd5ce33e282)

Itt látható, ahogy az egér mozgatásával láthatjuk aktuálisan melyik termék felett vagyunk, amely egyben jelzi is a felhasználónak, hogy ez egy kattintható felület.

### Termék

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/fb516788-3781-4431-963a-8e18f049fc32)

Az önálló rendelés kiválasztásával ellentétben itt nem nyílik új oldal a kiválasztott terméknek, helyette a listában egy lenyíló sorban jelennek meg a részletek a termékkel kapcsolatban. Itt található egy beviteli mező a termék mennyiségének a módosítására, mely a mentés gomb megnyomása után már élő időben frissíti az adatokat itt, a lenyíló sorban.

## Statisztika oldal

A Statisztika menüpontra rákattintva az oldalsávról a Statisztika fülön találjuk magunkat.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/a704e227-9ccb-4304-b4b8-579fdd62b6ec)

Az ábrákból pár példa van kirakva erre az oldalra hozzájuk rendelve egy kapcsolót, amely egy másik fajta ábrát hoz elő a felhasználónak. Ezen ábrákat tetszőlegesen és könnyen lehet bővíteni felhasználói igényre, ezért a fejlesztés szempontjából csak példának lett betéve pár darab.

### Beállítások oldal

A Beállítások menüpontra rákattintva az oldalsávról a Beállítások fülön találjuk magunkat.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/a5b6a160-d9fe-46d1-a773-2018f6dbbff9)

Alap helyzetben egy üres fehér oldalt találunk magunk előtt, melynek tartalma akkor változik, amikor a beállítások oldal saját oldalsávján belül navigálunk.

1. **Csatolt webshopok**

A Csatolt webshopok menüpontra rákattintva az oldalsávról a fehér vászon tartalma megváltozik.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/3159eda4-083c-4ec7-9d4d-62a1207761e7)

A piros kuka ikonokra kattintva szabadon lehet a felhasználói profilhoz hozzácsatolt weebshopokat törölni, illetve a beviteli mezőben megadott Api kulccsal könnyedén hozzá lehet adni egyet.

2. **Jelszó változtatás**

A Jelszó változtatás menüpontra rákattintva az oldalsávról a fehér vászon tartalma ismét megváltozik.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/bf16427b-0b0f-47ae-ae7e-27a4fc50494b)

Itt látható, ahogy a beviteli mezőkben megadott helyes adatokkal könnyedén meg lehet változtatni a fiókhoz tartozó jelszót.

3.. **Kijelentkezés**

A Kijelentkezés menüpontra rákattintva az oldalsávról a felhasználó ismét a Bejelentkezés oldalon találja magát.

# Android kliens

***

## Bejelentkezés

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/168fdbb9-4d3e-4acb-98a2-32cf46c72845)

Ez az oldal fogadja először a felhasználót amint elindítja az Appot.

## Egyszeri bejelentkezés

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/5ca5b6be-ec95-45aa-9a77-e17e79ec2d59)

Ez az oldal jelenik meg minden első felhasználónak, aki elindítja az Appot, utána viszont az applikáció megjegyzi a beléptetési adatokat automatikusan a könnyebb használatért és az első oldalon lévő bejelentkezés gomb után egyből a Főoldalra dobja a felhasználót.

## Főoldal

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/2ed8503c-bc5e-492b-810e-4673958013e3)

Sikeres bejelentkezés után a Főoldalon találjuk magunkat, mely az egyértelmű Termékek és Rendelések gombokon kívül egy felhasználó ikont is tartalmaz, ami egy oldalsó menüt hoz fel a képernyőre.

### Oldalsó menü

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/f2edff2b-c7db-4ff6-9fbe-20aaf18f2a6f)

Ezen az oldalsó menün találhatóak olyan dinamikus és fontos információk, mint a felhasználónév, illetve egy legördülő menüben a felhasználói webshopok, melyekre kattintva könnyedén lehet köztük váltogatni. Emellett különböző menüpontok segítenek a navigációban, illetve egy utolsó menüpont a Kijelentkezésre, mely visszadob a Bejelentkezés oldalra.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/9d86d069-9058-4218-ad91-676de7f42019)

## Rendelések

Vagy a Főoldal oldalsó menüjéből, vagy a Főoldalon található Rendelések gombon keresztül, de erre a Rendelések oldalra lehet navigálni.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/9e1cba0a-7dfd-422b-a768-3f6c2e289e9a)

Az oldalon található kártyákból álló rendelések lista mellett egy nyíl ikon is található, amely vissza tudja navigálni a felhasználót a Főoldalra.
Ezen kívül ha hozzáér az egyik rendeléshez a felhasználó, akkor megnyílik ahhoz a Rendeléshez kapcsolódó Rendelés oldal.

### Rendelés

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/2ec6f9b5-be76-48a8-9f4e-989725a05c15)

Az ilyen rendelés oldalon rengeteg hasznos információ található a Rendelésről, de koránt sem annyi, mint a fő funkcionalitást élvező webes felületen.

## Termékek

Vagy a Főoldal oldalsó menüjéből, vagy a Főoldalon található Termékek gombon keresztül, de erre a Termékek oldalra lehet navigálni.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/5717927a-d68c-4cf8-b2f0-45a554e384a4)

Az oldalon található kártyákból álló termékek lista mellett egy nyíl ikon is található, amely vissza tudja navigálni a felhasználót a Főoldalra.
Ezen kívül ha hozzáér az egyik termékhez a felhasználó, akkor megnyílik ahhoz a Termékhez kapcsolódó Rendelés oldal.

### Termék

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/e4429f1e-ef3a-4c69-b83e-564cb0dc61b0)

Az ilyen termék oldalon rengeteg hasznos információ található a Termékről, de koránt sem annyi, mint a fő funkcionalitást élvező webes felületen, ahol ugyanügy, mint ezen az oldalon található egy beviteli mező a termékek mennyiségének módosítására.

## Beállítások

Ha a Főoldalon lévő oldalsó menüsávból kiválasztjuk a Beállítások menüpontot, akkor ezen az oldalon találjuk magunkat.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/1ade80bf-45cb-4d6c-8b38-70bcfb76463a)

Itt 2 lehetőség közül választhatunk, melyek mindegyike egy másik oldalra fog navigálni minket.

### Jelszó változtatás

A jelszó megváltoztatása gombra kattintva ezen az oldalon találjuk magunkat.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/a75414a6-586e-4118-892d-0453fcf0de4e)

A könnyebb kitöltés érdekében a régi jelszó beviteli mezője nem titkosított. Itt is található egy vissza nyíl ikon, amely visszanavigál minket a Beállítások oldalra.

### Webshopok kezelése

A visszanavigálás után ha a webshopok szerkesztése gombra nyomunk, akkor ez az oldal tárul elénk.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/6d1b761c-e3ee-4277-8959-40c2267de987)

A szokásos visszanavigáló nyíl mellett egy lista is található a kijelzőn egy plusz gombbal a végén. A listában lévő piros kuka ikonok segítségével egyszerűen eltávolítható bármelyik webshop. A plusz gombra kattintva viszont egy új ablak tárul elénk.

**Webshop hozzáadás**

A plusz gombra kattintva a webshopok listájáról ez az ablak tárul elénk.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/7ab34845-c098-4117-adaf-d6097c270488)

A kötelező webshopok listájára visszanavigáló nyíl ikonon kívül egy beviteli mező áll készen egy Api kulcson keresztül az új webshop hozzáadásához.

# **Köszönjük szépen, hogy végig olvastad ezt a wikit! Reméljük minimálisan legalább minden úgy működik Nálad is mint ami itt le van írva.**

_Laukó Szandra Szabina és Pál Csenge_