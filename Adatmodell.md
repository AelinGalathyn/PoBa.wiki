![image](https://github.com/AelinGalathyn/PoBa/assets/70639095/d5a21b1c-1dc4-486c-bd6f-ade2e8328ddb)


***
# Users

A felhasználó adatait tárolja.

* userid - felhasználó azonosítója
* username - felhasználó neve
* password - hashelt jelszó


***
# Webshop

A webshopok adatait tárolja.

* webshopid - a webshop automatikusan generált azonosítója
* userid - a webshop felhasználójának azonosítója, referencia a Users táblára
* unas_api - a webshop UNAS api kulcsa
* gls_api - a webshop gls api kulcsa
* foxpost_api - a webshop api kulcsa
* unas_token - a webshop UNAS-tól kapott tokene, 3 órán keresztül használható
* token_date - a jelenlegi UNAS token lekérésének ideje
* name - a webshop neve

***
# Apicalls

A fejlesztéshez használt log az UNAS felé kimenő kérésekről.

* id - auto-generált azonosító
* webshopid - a webshop azonosítója
* url - a kimenő kérés URL
* counter - számláló