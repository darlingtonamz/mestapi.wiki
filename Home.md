This is a project to help me better understand the RESTful API. Learning to build APIs with good HTTP responses and convention.

Owner has_many Cribs
Crib has_many Tenants | belongs_to # Owner
Tenant belongs_to Crib, 

## Getting the collection or Cribs in the DB
`GET http://YOUR_URL/cribs/` returns JSON
> {

    "cribs": 

[

{

    "data": 

{

    "name": "Rempel Inc",
    "length": ​30,
    "bredth": ​53,
    "location": "Nikolaus Trace"

},
"rels": 
{

    "owner": 

{

    "id": ​1,
    "name": "Gussie Homenick",
    "email": "ciara_dibbert@wilkinsonkling.info"

},
"tenants": 
[

{

    "id": ​1,
    "name": "Presley Connelly",
    "age": ​24,
    "email": "emmanuelle.nitzsche@heathcote.com"

},

            {
                "id": ​13,
                "name": "Lue Pollich",
                "age": ​29,
                "email": "daisha@raynorhills.info"
            }
        ]
    }

},
{

    "data": 

{

    "name": "Bergnaum-Stehr",
    "length": ​96,
    "bredth": ​50,
    "location": "Mallory Lake"

},
"rels": 
{

    "owner": 

{

    "id": ​1,
    "name": "Gussie Homenick",
    "email": "ciara_dibbert@wilkinsonkling.info"

},
"tenants": 
[

{

    "id": ​3,
    "name": "Arch Mante",
    "age": ​23,
    "email": "norval.morar@bartolettihilpert.io"

},
{

    "id": ​6,
    "name": "Joanne Fritsch",
    "age": ​24,
    "email": "lilly_boyle@swift.org"

},
{

    "id": ​7,
    "name": "Jenifer Howell",
    "age": ​19,
    "email": "jules@tromp.org"

},
{

    "id": ​9,
    "name": "Laurence Gottlieb",
    "age": ​22,
    "email": "abner.parisian@dachschiller.co"

},

            {
                "id": ​12,
                "name": "Claire Deckow III",
                "age": ​19,
                "email": "nikolas.cremin@johnson.co"
            }
        ]
    }

},
{

    "data": 

{

    "name": "Torphy-Legros",
    "length": ​79,
    "bredth": ​79,
    "location": "Rocio Motorway"

},
"rels": 
{

    "owner": 

{

    "id": ​1,
    "name": "Gussie Homenick",
    "email": "ciara_dibbert@wilkinsonkling.info"

},
"tenants": 
[

{

    "id": ​2,
    "name": "Madison Quigley",
    "age": ​28,
    "email": "tania_hauck@heathcote.name"

},
{

    "id": ​4,
    "name": "Deshawn Koelpin",
    "age": ​24,
    "email": "mike_oreilly@smitham.com"

},
{

    "id": ​5,
    "name": "Margarett Torphy",
    "age": ​27,
    "email": "norval@stoltenberg.co"

},
{

    "id": ​10,
    "name": "Mr. Tara Johnson",
    "age": ​24,
    "email": "brian@damorekoepp.name"

},

            {
                "id": ​14,
                "name": "Kacey McCullough",
                "age": ​22,
                "email": "rashad@pacocha.net"
            }
        ]
    }

},
{

    "data": 

{

    "name": "Roob-Crist",
    "length": ​98,
    "bredth": ​90,
    "location": "Susie Union"

},
"rels": 
{

    "owner": 

{

    "id": ​1,
    "name": "Gussie Homenick",
    "email": "ciara_dibbert@wilkinsonkling.info"

},
"tenants": 
[

            {
                "id": ​15,
                "name": "Valentin Quigley",
                "age": ​20,
                "email": "hershel_weimann@thompson.com"
            }
        ]
    }

},
{

    "data": 

{

    "name": "Jones and Sons",
    "length": ​69,
    "bredth": ​72,
    "location": "Wilkinson Corner"

},
"rels": 
{

    "owner": 

{

    "id": ​1,
    "name": "Gussie Homenick",
    "email": "ciara_dibbert@wilkinsonkling.info"

},
"tenants": 
[

{

    "id": ​8,
    "name": "Helene Lueilwitz",
    "age": ​22,
    "email": "quinten@quitzon.net"

},

            {
                "id": ​11,
                "name": "Estevan Littel",
                "age": ​28,
                "email": "markus.tillman@kunzeweinat.io"
            }
        ]
    }

},
{

    "data": 

{

    "name": "Walker-Weber",
    "length": ​76,
    "bredth": ​74,
    "location": "Crist Locks"

},
"rels": 
{

    "owner": 

        {
            "id": ​1,
            "name": "Gussie Homenick",
            "email": "ciara_dibbert@wilkinsonkling.info"
        },
        "tenants": [ ]
    }

},
{

    "data": 

{

    "name": "Ward and Sons",
    "length": ​73,
    "bredth": ​94,
    "location": "Shields Light"

},
"rels": 
{

    "owner": 

                {
                    "id": ​1,
                    "name": "Gussie Homenick",
                    "email": "ciara_dibbert@wilkinsonkling.info"
                },
                "tenants": [ ]
            }
        }
    ]

}


## Getting the details of a Crib:
`GET http://YOUR_URL/cribs/:id` returns JSON


