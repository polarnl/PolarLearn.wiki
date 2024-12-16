# Study-go API: Lijsten
## de json krijgen
bij Study-go kan je alle lijsten bekijken zonder inlog, dus we hoeven geen authenticatie te doen.

Om de json van een lijst te bekijken hoef je aleen een basis get request te maken, de link is:

`https://api.wrts.nl/api/v3/public/lists/<lijst-id>`

Om de lijst id te krijgen hoef je alleen te kijken naar de url:

`https://studygo.com/nl/learn/lists/<lijst-id>/<lijst-titel>`

dus voor [deze](https://studygo.com/nl/learn/lists/178805126/grandes-lignes-e61-|-chapitre-1-|-voca-abef-|-2-vmbo-t-havo) lijst is de url:

`https://api.wrts.nl/api/v3/public/lists/178805126`

je kan hem gewoon openen in je browser 
door [hier](https://api.wrts.nl/api/v3/public/lists/178805126) de drukken.

## De json data lezen

er zijn verschillende secties van de json:

* [metadata](https://github.com/andr3i1010/PolarLearn/wiki/studygo-lijsten-api#metadata)

### Metadata

als eerste is de id weer
>{"id":178805126,

waarom is een heel erg goede vraag

hierna is de titel, om die lezen is het gewoon het eerste gedeelte na id:
> {"id":178805126,"title":"Grandes Lignes e6.1 | Chapitre 1 | Voca ABEF | 2 vmbo-t/havo",

hierna is de descriptie:
>"description":null,

in dit geval is het er gewoon niet dus is  het null






***
### extra stuff:

[backup van de voorbeeld json](https://github.com/user-attachments/files/18147620/178805126.json)