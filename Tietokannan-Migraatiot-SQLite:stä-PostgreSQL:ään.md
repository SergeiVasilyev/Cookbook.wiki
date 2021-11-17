Siirsimme jo olemassa olevan tietokantamme Djangon oletuksena käyttämästä SQLite:sta PostgreSQL:ään. mutta siirto ei tapahtunut ihan ongelmitta ja huomasimme, että `resepti_app_resepti_ingredients_id_seq` PostgreSQL:ssä `Current Value` oli 27 vaikka sen pitäisi olla tällä hetkellä 81.

![https://github.com/SergeiVasilyev/Cookbook/blob/main/documenti%20kuva/pgAdmin4_RYwICG06CU.png](https://github.com/SergeiVasilyev/Cookbook/blob/main/documenti%20kuva/pgAdmin4_RYwICG06CU.png)

Tässä sama komento koodinpätkänä...

```sql
SEQUENCE nimi RESTART WITH numero;
```