# Web kliens

***

## **Regisztráció és bejelentkezés**

### Regisztráció

1. Ha nincs kitöltve minden mező, akkor egy felugró ablak szólít fel az összes mező kitöltésére.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/9f703e71-c51f-4b1c-98df-c89709b81c9b)

2. Ha a jelszó nem felel meg az elvárt formátumnak, akkor egy felugró ablak tájékoztatja a felhasználót a helyes formátum használatára.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/dad8bdbd-e9f9-4d5e-84e5-1e436967dd17)

3. Ha a megadott Api kulcs nem megfelelő formátumú, akkor erre egy felugró ablak figyelmeztet.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/2db7d152-52f3-4d5f-b92a-93818a963daa)

4. Ha a regisztrálandó felhasználó már létezik, akkor erre egy felugró ablak emlékezteti a felhasználót.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/e50e8cc9-3c2c-4e3f-9a20-84b4ab9caf82)

5. Ha a Backend szerver valamilyen oknál fogva nem küld választ, akkor erről egy felugró ablak tájékoztat egy áktalános hiba felirattal.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/859833be-087b-4520-b1dd-59b74ca9ceb4)

### Bejelentkezés

1. Ha nincs kitöltve minden mező, akkor egy felugró ablak szólít fel az összes mező kitöltésére.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/cb9ef334-693f-4726-b54a-1d1b3e382ff4)

2. Ha a bejelentkezési adatok bármelyike nem helyes, akkor arra egy felugró ablak szólít fel.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/1809d834-5f13-4d4c-8f26-d51f729cc546)

3. Ha a Backend szerver valamilyen oknál fogva nem küld választ, akkor erről egy felugró ablak tájékoztat egy áktalános hiba felirattal.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/f58b822e-8239-4640-b067-cb4c1cf9d0c2)

## **Beállítások**

### Webshop hozzáadás

1. Ha a webshop hozzáadásnál nem tölti ki az Api kulcs mezőt, akkor erre egy felugró ablak figyelmezteti a felhasználót.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/511b3d21-4625-4c5c-90eb-3a43c88f5d24)

2. Ha a megadott Api kulcs nem megfelelő formátumú, akkor erre egy felugró ablak figyelmeztet.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/66c49594-9544-4c62-9f9b-48f550b804a9)

### Jelszó változtatás

1. Ha nincs kitöltve minden mező, akkor egy felugró ablak szólít fel az összes mező kitöltésére.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/122e2f58-ca82-4c87-b282-151dc77330ee)

2. Ha az új jelszó nem felel meg az elvárt formátumnak, akkor erről egy felugró ablak tájékoztat.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/cace65fb-b7f1-41a6-ab8b-048b1af750cb)

3. Ha az új jelszó megegyezik a megadott régi jelszóval, akkor erre egy felugró ablak hívja fel a figyelmet.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/93a5a0aa-22bc-43ec-8540-d9a4b6a27b3c)

4. Ha a régi jelszó helytelen, akkor erre egy felugró ablak szólít fel.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/30f15311-f9e9-488e-b391-d330cea62a0f)

5. Ha a szerver nem válaszolna megfelelően, akkor erre egy felugró ablak jelenik meg.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/d05de8b1-f2e6-4f3c-8b2e-c3584361c981)

## **Termékek**

### Egyik termék

1. Ha a megadott érték kevesebb mint 0, akkor erre egy felugró ablak figyelmeztet.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/933095a4-d319-461a-bb83-61120798033b)

Mivel ez az input mező number típusú, ezért szöveges bevitel nem lehetséges. A termékek lehetnek folyadékok is akár, ezért elfogadunk nem egész számot is mennyiségnek.

# Android

***

## **Bejelentkezés**

### Bejelentkezés

Ha a szerver valamilyen okból nem küld állapot ellenőrzést, akkor egy Toast üzenet tájékoztat erről.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/def339f2-f7e0-441c-bf76-da8a8f059285)

### Egyszeri bejelentkezés

1. Ha nincs minden mező kitöltve, akkor erre egy Toast üzenet figyelmeztet.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/b4f210c1-db0c-4de8-a479-0eef003b950e)

2. Ha a felhasználónév vagy jelszó bármelyike nem helyes, akkor erre egy Toast üzenet figyelmeztet.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/2f58cd17-5bda-4548-8a65-36eb33040ebf)

3. Ha a Backend szerver valamilyen okból nem küldene választ, akkor egy általános Toast üzenet ugrik fel.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/c8693786-9b49-4392-93f7-8a38be03140c)

## **Beállítások**

### Webshop hozzáadás

1. Ha a webshop hozzáadásnál nem tölti ki az Api kulcs mezőt, akkor erre egy Toast üzenet figyelmezteti a felhasználót.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/e23d86ee-7750-4f6f-957a-a540520dce53)

2. Ha a megadott Api kulcs nem megfelelő formátumú, akkor erre egy Toast üzenet figyelmeztet.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/57f94c8e-9dad-40a9-a98a-83337a6a2934)

### Jelszó változtatás

1. Ha nincs kitöltve minden mező, akkor egy Toast üzenet szólít fel az összes mező kitöltésére.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/f5039f04-1efd-4cea-b450-e4a5e35f8768)

2. Ha az új jelszó nem felel meg az elvárt formátumnak, akkor erről egy felugró ablak tájékoztat.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/40167901-3930-4569-9305-fd1326421afb)

3. Ha az új jelszó megegyezik a megadott régi jelszóval, akkor erre egy felugró ablak hívja fel a figyelmet.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/14082697-1724-4116-a8cf-088534d1bacd)

4. Ha a régi jelszó helytelen, akkor erre egy felugró ablak szólít fel.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/917dbfc9-3a7c-44b9-9592-31eb1cf7b84f)

5. Ha a szerver nem válaszolna megfelelően, akkor erre egy Toast üzenet kerül megjelenítésre.

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/19adba34-2390-4434-9ccd-413f6c57ff62)

## **Termékek**

### Egyik termék

![image](https://github.com/AelinGalathyn/PoBa/assets/114151999/622b0931-340f-4b60-a0a7-7f50087b14c7)

Mivel ez az input mező number típusú, ezért szöveges bevitel nem lehetséges. A termékek lehetnek folyadékok is akár, ezért elfogadunk nem egész számot is mennyiségnek. Negatív számot nem enged bevitelnek, úgyhogy annak se kell külön teszt eset.
