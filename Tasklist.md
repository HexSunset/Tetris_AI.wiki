# Mänguga suhtlemine
* Eraldi class, mis kontrollib kukkuvaid juppe
* Saab mängult kukkuva jupi koordinaadid, jupi tüübi ja laual olemasolevad jupid 
* Saab AI-lt koha, kuhu ta kukkuva jupi liigutama peab
* Liigutab kukkuva jupi soovitud kohta


# AI
* Saab gameHandler-ilt mängu seisu
* Leiab iga võimaliku seisu, mida hetkel langeva jupi _hard-drop_-ides on võimalik saavutada
* Hindab igat võimalikku seisu skoorimuutuse, kõige kõrgema tulba kõrguse ja seisus olevate aukude arvu alusel
* Valib seisu, millele andis hindeks kõige parema skoori ja saadab gameHandlerile langeva jupi x-koordinaadi ja pöörde