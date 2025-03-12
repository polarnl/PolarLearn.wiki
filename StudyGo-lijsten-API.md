# StudyGo API: Lijsten

## De JSON krijgen
bij StudyGo kan je openbare lijsten bekijken zonder authenticatie, dus we hoeven niet in te logen.

Om de JSON van een lijst te bekijken, hoef je aleen een GET request te maken, de link is:

`https://api.wrts.nl/api/v3/public/lists/<lijst-id>`

Om de lijst ID te krijgen hoef je alleen te kijken naar de url:

`https://studygo.com/nl/learn/lists/<lijst-id>/<lijst-titel>`

dus voor [deze lijst](https://studygo.com/nl/learn/lists/178805126/grandes-lignes-e61-|-chapitre-1-|-voca-abef-|-2-vmbo-t-havo) lijst is de url:

`https://api.wrts.nl/api/v3/public/lists/178805126`

je kan hem gewoon openen in je browser 
door [hier](https://api.wrts.nl/api/v3/public/lists/178805126) de drukken.

## De JSON data lezen

* [metadata](https://github.com/andr3i1010/PolarLearn/wiki/studygo-lijsten-api#metadata)

### Metadata

als eerste is de id weer

`{"id":178805126,`

waarom is een heel erg goede vraag

hierna is de titel.

`{"id":178805126,"title":"Grandes Lignes e6.1 | Chapitre 1 | Voca ABEF | 2 vmbo-t/havo",`

dan is de beachrijving:

`"description":null,`

in dit geval is het er gewoon niet dus is het null

hierna is er allemaal data over de maker van de lijst:

`"creator":{"profile_image_url":"https://wrts-production.s3.eu-west-2.amazonaws.com/user/1700553113-b0ea76fb-ccc3-4e28-9b1d-d6244eac27f0.png ","public_profile_name":"andrei1010network","public_profile_url":"/andrei1010network","package_name":null,"name":"andrei1010","profile_image":{"image_url":"https://wrts-production.s3.eu-west-2.amazonaws.com/user/1700553113-b0ea76fb-ccc3-4e28-9b1d-d6244eac27f0.png ","profile_color":"#29B966","profile_letter":"A"}}`

voor dit importeren is veel van deze data (of alle als je niet geeft over credit) nutteloos.

Je kan van de element namen het wel weten. package_name is welke pakket de gebruiker heeft (pro, plus, premium). `null` betekent dat de gebruiket niet betaalt. 

Hierna komt info over hoe vaak je de lijst hebt geoefend, aangezien we geen auth data hebben toegevoegd aan onze request is het gewoon 0

`"times_practiced":0`
Shared en Deleted worden ook aleen relevant met authenticatie

`performance_section_order`
ik heb geen idee wat dit voor is


***
### Extra stuff

[backup van de voorbeeld json](https://github.com/user-attachments/files/18147620/178805126.json)