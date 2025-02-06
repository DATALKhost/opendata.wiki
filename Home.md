# DATALK - LKOD
### Úvod
Liberecký kraj vnímá vzrůstající význam digitálního světa, a proto spustil pilotní ověření Informačního a datového portálu Libereckého kraje. Prostřednictvím tohoto portálu poskytuje informace o kraji formou interaktivních grafů a infografik. Data pocházejí z různých veřejných zdrojů, například z Českého statistického úřadu. Zároveň zde najdete data Krajského úřadu Libereckého kraje (KÚ LK) ve formě "otevřených dat" k volnému užití širokou veřejností. Data jsou pravidelně aktualizována a datové sady otevřených dat KÚ LK postupně doplňovány.
Prostřednictvím Královéhradeckého kraje, specificky Milana Šulce (f3l1x), byl získán program, jehož cílem je získat metadata OD uložená na platformě Arcgis Online v katalogu Datového portálu. Získaná metadata se poté upravují s DCAT-US 1.1. na DCAT-AP CZ a ukládajíc se na statické stránce provozované Vercelem, zde se nachází Lokální katalog otevřených dat Libereckého kraje.

***

## Arcgis
Platforma Arcgis provozována společností ESRI se soustřeďuje na vytváření GISových map, čímž souvisejí nástroje pro sběr externích a interních dat. Z důvodu už předem zakoupené licence je Datový portál provozován na Arcgis Hubu, což je tedy front-endový web pro zobrazaení grafických výstupů Arcgisu. Obsah stránek, je ale ukládán na Arcgis Online, vyjma grafů. Součástí prvků, který se ukládají do Arcgis Online jsou:
 * Feature Layer (= GISová mapka, ke které můžeme připojit datovou tabulku; využívá se pro vytvoření OD)
 * Stránky Arcgis Hubu
 * Map Story (=textový editor Arcgis Online, ve kterém se dají vytvářet textové dokumenty s externí grafikou; jedná tedy o Analýzy, měsíční shrnutí a články.)
 * Document Link (=jedná se o url odkazy na externí disk, skrz něj si můžou uživatelé stáhnout data daného grafu. Využíváme jej také jako předmět pomocí něhož můžu uživatelé vyhledávat ve vyhledávači
### Katalog
Na URL [www.datalk.cz/api/feed/dcat-us](https://www.datalk.cz/api/feed/dcat-us/1.1.json) pro DCAT-US, [www.datalk.cz/api/feed/dcat-ap](https://www.datalk.cz/api/feed/dcat-ap/2.0.1.json) pro DCAT-AP, se nachází statický katalog všech zveřejněných položek Datového portálu. Katalog je umístěný jako podstránka Arcgis Hubu. Položky katalogu jsou zveřejněný prvky z výše jmennovaného seznamu, které se nacházejí na Arcgisu Online. Formát metadat a co všechno se zapisuje se dá změnit v nastavení katalogu. 
Tam dostaneme zadání této adresy **NÁZEVSTRÁNKY.hub.arcgis.com/content/edit**. Kde NÁZEVSTRÁNKY je námy zadaný název. V tomto kontextu tím, že napíšeme **datalk-kulk.hub.arcgis.com/content/edit** se dostaneme na stránku níže:
![Snímek obrazovky 2024-11-13 153850](https://github.com/user-attachments/assets/36b45096-66e5-49e8-a508-9e822b7fbab1)
V **konfiguraci zdrojů** pak můžeme změnit strukturu metadat.
![obrazek](https://github.com/user-attachments/assets/260c6c36-b498-4d5d-b4dd-38bd404b77e2)
