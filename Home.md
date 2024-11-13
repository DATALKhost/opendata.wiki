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
 * Document Link (=jedná se o url odkazy na externí disk, čímž skrz něj si můžou uživatelé stáhnout data daného grafu. Využíváme jej také jako předmět pomocí něhož můžu uživatelé vyhledávat ve vyhledávači
### Katalog
Na URL [www.datalk.cz/api/feed/dcat-us](https://www.datalk.cz/api/feed/dcat-us/1.1.json) pro DCAT-US, [www.datalk.cz/api/feed/dcat-ap](https://www.datalk.cz/api/feed/dcat-ap/2.0.1.json) pro DCAT-AP, se nachází statický katalog všech zveřejněných položek Datového portálu. Položky v tomto případě jsou výše jmenovanné v seznamu. Formát metadat a co všechno si zapisují se dá změnit, či podívat na...

