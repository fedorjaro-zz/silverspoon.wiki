###Vývojová stránka projektu Silverspoon:

### XML Schema

Kontroluje formát vstupného XML textu. Táto schéma sa zameriava na formát, ktorý je potrebne dodržať pre správne vykreslenie Camel route v aplikácii.

### ListMaker class

Konštruktor ListMakeru prevezme 2 argumenty: 
 - naparsovaný a validovaný dokument
 - identifikátor dosky

Z dokumentu sa vyselektujú potrebné informácie, ktoré sa uložia do LinkedListu v tomto poradí:
 1. prvok - identifikátor dosky
 2. prvok - identifikátor portu                                            
 Zvyšné prvky - Camel route uzly

Prostredníctvom metódy getList majú zvyšné triedy možnosť prevziať si vytvorený LinkedList pomocou ktorého SVGbuilder vykreslí Camel route konfiguráciu.

[Záverečná práca](https://github.com/fedorjaro/silverspoon/blob/master/TomasPecuchZaverecnaPraca.xml)