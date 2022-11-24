# Lieferant Page


## Requests
Values for status: "1" or "aktiv" , "0" or "inaktiv"

Lieferant JSON Body:
```json
{
    "name": "Lieferando 2",
    "adresse": "Duesseldorf",
    "contact" : "01526367384",
    "products" :[
        {   
            "ean" : "1323123123",
            "name" : "Brot",
            "preis" : "3"
        },
        {   
            "ean" : "1323123124",
            "name" : "Kaese",
            "preis" : "3"
        },
        {   
            "ean" : "1323123125",
            "name" : "Schocko",
            "preis" : "3"
        }
        
    ],
    "status": "1"
}
```

Number | Method | URL | Description
--- | --- | --- | --- |
1 | GET | /lieferant/{id} | get a lieferant with id
2 | GET | /lieferant | get all Lieferanten
3 | POST | /lieferant | adds new Lieferant
4 | PUT | /lieferant/{id} | edit a lieferant

## Responses

* 1 Get:
1. 200 ok
2. 404 not found : Lieferant mit ID 1 existiert nicht
```json
{
    "reliable": true,
    "address": "Duesseldorf",
    "deliveryTime": "",
    "contact": "01526367384",
    "name": "Lieferando 2",
    "status": true,
    "products": [
        {
            "ean": "1323123123",
            "price": 3.0,
            "name": "Brot",
        },
        {
            "ean": "1323123124",
            "price": 3.0,
            "name": "Kaese",
        },
        {
            "ean": "1323123125",
            "price": 3.0,
            "name": "Schocko",
        }
    ]
}
```
* 2 Get:
200 ok
```json
[
    {
        "reliable": true,
        "address": "Duesseldorf",
        "deliveryTime": "",
        "contact": "01526367384",
        "name": "Lieferando 2",
        "status": true
    }, {...}
]
```

* 3 Post
1. 200 ok same as 1
2. 400 Bad request if there duplicates by EAN numbers, or if multiple ean inserted

* 4 Put
1. 200 ok same as 1
2. 404 not found if Lieferant does not exist
3. 400 bad request if a product ean exists by another Lieferant or if multiple ean inserted


 **All 200 ok Responses contain the requested/editied/created Body**

 **All not 200 ok Responses contain a message descriping the error, for example: Produkt Brot mit EAN  1323123123 existiert schon**


