# Vstupy při vytváření nebo aktualizaci lodi

- Délka názvu lodi je od 0 do 50 znaků včetně.
- Délka názvu planety je od 0 do 50 znaků včetně.
- Loď je jednoho z následujících typů:
  + TRANSPORT,
  + MILITARY,
  + MERCHANT.
- Rok výroby lodi je nejpozději 2800. Nyní je rok 3019.
- Loď je buď použitá nebo nová.
- Rychlost lodi je od 0,01 do 0,99.
- Maximální velikost (počet lidí, které se loď vejde) od 1 do 9999.
- Cena je kladná.

![image](https://user-images.githubusercontent.com/87754681/169141786-1dcecf15-77b8-4d93-9da2-4252367f20a0.png)

## Kombinace testovacích dat technikou pairwise testing


_Řešení nástrojem ACTS._

![image](https://user-images.githubusercontent.com/87754681/169141839-de99520f-80b8-4279-945c-58ca6f648f1b.png)

---

# Vstupy při vytváření nebo aktualizaci objednávky

- Loď existuje v databázi a nejsou s ní žádné aktivní objednávky(state = false).
- Objednávka je buď aktivní nebo dokončená.
- Vzdálenost je kladné číslo.

![image](https://user-images.githubusercontent.com/87754681/169141925-43301379-b68c-487d-a527-d46f31a615d7.png)

## Kombinace testovacích dat technikou pairwise testing


_Řešení nástrojem ACTS._


![image](https://user-images.githubusercontent.com/87754681/169141960-cac26880-2903-48fa-97dc-aae8495f086e.png)