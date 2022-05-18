#### Popis entity Ship :rocket:
| Parametr | Typ | Popis | Rozsah hodnot |
|----------|-----|-------|---------------|
| id | Long | unikátní identifikátor lodi | id > 0 |
| name | String | název lodi | name.lenght < 50 |
| planet | String | název planety, na které se loď nachází | planet.lenght < 50 |
| shipType | enum | typ lodi | TRANSPORT or MILITARY or MERCHANT |
| prodDate | Date | data výroby lodi | 2800 <= prodDate.year <= 3019 |
| isUsed | Boolean | loď je již použitá nebo nová | TRUE or FALSE |
| speed | Double | maximální rychlost lodi zaokrouhlená na setiny | 0,01 <= speed <= 0,99 |
| crewSize | Integer | počet členů posádky lodi | 1 <= crewSize <= 9999 |
| rating | Double | hodnocení lodi zaokrouhlené na setin | rating > 0 |
| price | Double | cena za světelný rok | price > 0 |

Při přidávání nové nebo aktualizaci charakteristik existující lodě se hodnocení vypočítá podle následujícího vzorce

**𝑅 = (80·𝑣·𝑘)/(𝑦0−𝑦1+1)**

kde:

**v** je rychlost lodi

**k** je koeficient, který se rovná 1 pro novou loď a 0,5 pro použitý

**y0** je aktuální rok („nyní“ je 3019)

**y1** je rok výroby lodi

### Byly implementovány následující funkce:

1. **Vytvoření nové lodi**

![image](https://user-images.githubusercontent.com/87754681/169139193-42ded332-cad1-4a9f-b0fc-af1afe0a49d4.png)

- URL

  _/ships_
- Metoda

  _POST_
- Data Params

  ```plaintext
  {
     “name”:[String],
     “planet”:[String],
     “shipType”:[ShipType],
     “prodDate”:[Long],
     “isUsed”:[Boolean], --optional, default=false
     “speed”:[Double],
     “crewSize”:[Integer],
     “price”:[Double]
  }
  ```
- Success Response

  _Code: 200 OK_

  ```plaintext
  Content: {
     “id”:[Long],
     “name”:[String],
     “planet”:[String],
     “shipType”:[ShipType],
     “prodDate”:[Long],
     “isUsed”:[Boolean],
     “speed”:[Double],
     “crewSize”:[Integer],
     “rating”:[Double],
     “price”:[Double]
  }
  ```
- Poznámky

  Loď nelze vytvořit, pokud:
  + nejsou specifikovány všechny parametry z Data Params (kromě isUsed)
  + délka hodnoty parametru „name“ nebo „planet“ přesahuje velikost odpovídajícího pole v databázi (50 znaků)
  + hodnota parametru „name“ nebo „planet“ je prázdný řetězec
  + rychlost nebo velikost týmu je mimo stanovené limity
  + “prodDate” < 0;
  + rok výroby je mimo dané limity

    V případě všeho výše uvedeného bude kód chyby 400.

2. **Získání lodi podle ID**
   - URL

     _/ships/{id}_
   - Metoda

     _GET_
   - URL Params

     _id_
   - Success Response

     _Code: 200 OK_
   - Poznámky

     Pokud loď není v databázi nalezena nebo hodnota id není platná, dojde k chybě s kódem 400.
3. **Změna vlastností existující lodi**

   
   ![image](https://user-images.githubusercontent.com/87754681/169139380-86ae18c4-0fb8-4fe8-84a3-dd9c100d5cdf.png)
   
   - URL

     _/ships/{id}_
   - Metoda

     _POST_
   - Data Params

     ```plaintext
     {
        “name”:[String], --optional
        “planet”:[String], --optional
        “shipType”:[ShipType], --optional
        “prodDate”:[Long], --optional
        “isUsed”:[Boolean], --optional
        “speed”:[Double], --optional
        “crewSize”:[Integer] --optional
        “price”:[Double] --optional
     }
     ```
   - Success Response

     _Code: 200 OK_

     ```plaintext
     Content: [
        {
           “id”:[Long],
           “name”:[String],
           “planet”:[String],
           “shipType”:[ShipType],
           “prodDate”:[Long],
           “isUsed”:[Boolean],
           “speed”:[Double],
           “crewSize”:[Integer],
           “rating”:[Double],
           “price”:[Double]
        },
        …
     ]
     ```
   - Poznámky
     + Aktualizována budou pouze pole, která nejsou null.
     + Pokud loď není nalezena v BD nebo pokud hodnota id není platná, pak bude chyba s kódem 400.
4. **Odstranění lodi**

![image](https://user-images.githubusercontent.com/87754681/169139644-6672da26-f8f5-4d52-943e-b93ff82201ec.png)

- URL

  _/ships/{id}_
- Metoda

  _DELETE_
- URL Params

  _id_
- Success Response

  _Code: 200 OK_
- Poznámky
  + Pokud loď není nalezena v BD nebo pokud hodnota id není platná, pak bude chyba s kódem 400.

5. **Získání seznamu všech existujících lodí s možností nastavení filtrů** ![image](uploads/cf5a535f6c071509a75c38d34ae481c7/image.png)

- URL

  _/ships_
- Metoda

  _GET_
- Success Response

  _Code: 200 OK_

  ```plaintext
  Content: [
     {
        “id”:[Long],
        “name”:[String],
        “planet”:[String],
        “shipType”:[ShipType],
        “prodDate”:[Long],
        “isUsed”:[Boolean],
        “speed”:[Double],
        “crewSize”:[Integer],
        “rating”:[Double],
        “price”:[Double]
     },
     …
  ]
  ```
- Poznámky
  + Vyhledávání v polích jména a planety je založeno na částečné shodě. Pokud například databáze obsahuje loď s názvem „Leviathan“ a parametr name je nastaven na „ia“ – taková loď by se měla zobrazit ve výsledcích.
  + pageNumber - parametr, který je zodpovědný za číslo zobrazené stránky při použití stránkování. Číslování začíná od nuly
  + pageSize - parametr, který je zodpovědný za počet výsledků na jedné stránce při stránkování

6. **Získání počtu lodí odpovídajících filtrům**
   - URL

     _/ships/count_
   - Metoda

     _GET_
   - URL Params

     _Code: 200 OK_
   - Success Response

     _Code: 200 OK_

     ```plaintext
     Content: {
        “count”:[Integer],
     }
     ```

---

#### Popis entity Order :clipboard:
| Parametr | Typ | Popis | Rozsah hodnot |
|----------|-----|-------|---------------|
| id | Long | unikátní identifikátor | id > 0 |
| ship | Ship | objednaná loď | ship != null |
| state | Boolean | objednávka je aktivní nebo dokončená | TRUE or FALSE |
| distance | Integer | počet světelných let | distance > 0 |
| price | Double | cena objednávky | price > 0 |

Při přidávání nové nebo aktualizaci charakteristik existující objednávky se náklady vypočítávají pomocí následujícího vzorce:

**С = p·d**

kde:

**p** je cena lodi za světelný rok

**d** je počet světelných let

1. **Vytvoření nové objednávky**

![image](https://user-images.githubusercontent.com/87754681/169139714-f93099fb-e94a-4167-b29c-64fe6276146b.png)

- URL

  _/orders_
- Metoda

  _POST_
- Data Params

  ```plaintext
  {"ship": {
     “name”:[String],
     “planet”:[String],
     “shipType”:[ShipType],
     “prodDate”:[Long],
     “isUsed”:[Boolean],
     “speed”:[Double],
     “crewSize”:[Integer],
     “price”:[Double]
   },
   “state”:[Boolean],  --optional, default=true
   “distance”:[Integer],
   “price”:[Double]
  }
  ```
- Success Response

  _Code: 200 OK_

```plaintext
Content: [
  "ship":
  { “id”:[Long],
      “name”:[String],
      “planet”:[String],
      “shipType”:[ShipType],
      “prodDate”:[Long],
      “isUsed”:[Boolean],
      “speed”:[Double],
      “crewSize”:[Integer],
      “rating”:[Double],
      “price”:[Double]
  },
   “speed”:[Double],
   “crewSize”:[Integer],
   “price”:[Double]
]
```

- Poznámky

  Objednávku nelze vytvořit, pokud:
  + nejsou specifikovány všechny parametry z Data Params (kromě state)
  + “distance” < 0;
  + pro tuto loď již byla vytvořena objednávka a její stav je Active (True)

    V případě všeho výše uvedeného bude kód chyby 400.

2. **Získání objednávky podle ID**

* URL

  _/orders/{id}_

* Metoda

  _GET_

* URL Params

  _id_

* Success Response

  _Code: 200 OK_

* Poznámky

  Pokud objednávka není v databázi nalezena nebo hodnota id není platná, dojde k chybě s kódem 400.

3. **Změna vlastností existující objednávky**

![image](https://user-images.githubusercontent.com/87754681/169139902-eef55bbb-f3e3-4fc5-a890-637f1c12fd9f.png)

* URL

  _/orders/{id}/_

* Metoda

  _POST_

* Data Params

  <div>

  ```plaintext
  {
     “state”:[Boolean], --optional
     “distance”:[Integer], --optional
     “price”:[Double] --optional
  }
  ```

  </div>
* Success Response

  _Code: 200 OK_

  <div>

  ```plaintext
  Content: [
    "ship":
    { “id”:[Long],
        “name”:[String],
        “planet”:[String],
        “shipType”:[ShipType],
        “prodDate”:[Long],
        “isUsed”:[Boolean],
        “speed”:[Double],
        “crewSize”:[Integer],
        “rating”:[Double],
        “price”:[Double]
    },
     “speed”:[Double],
     “crewSize”:[Integer],
     “price”:[Double]
  },…]
  ```

  </div>
* Poznámky
  * Aktualizována budou pouze pole, která nejsou null.
  * Pokud objednávka není nalezena v BD nebo pokud hodnota id není platná, pak bude chyba s kódem 400.

2. **Odstranění objednávky**
  
*  URL

 _ /orders/{id}/_

* Metoda

  _DELETE_

* URL Params

  _id_

* Success Response

  _Code: 200 OK_

* Poznámky
  * Pokud objednávka není nalezena v BD nebo pokud hodnota id není platná, pak bude chyba s kódem 400.

5. **Získání seznamu všech existujících objednávek**

* URL

  _/orders/{id}/_

* Metoda

  _GET_

* Success Response

  _Code: 200 OK_

  <div>

  ```plaintext
  Content: [
     "ship":
     { “id”:[Long],
        “name”:[String],
        “planet”:[String],
        “shipType”:[ShipType],
        “prodDate”:[Long],
        “isUsed”:[Boolean],
        “speed”:[Double],
        “crewSize”:[Integer],
        “rating”:[Double],
        “price”:[Double]
     },
      “speed”:[Double],
      “crewSize”:[Integer],
      “price”:[Double]
   },
   …
  ]
  ```

  </div>

## Technologie

<details>
<summary>Použité technologie</summary>

+ Maven
+ Tomcat 9
+ Spring
+ Spring Data JPA
+ MySQL
+ Bootstrap
+ JSP

</details>