# Server
de server is geschreven in python 3.
de server luisterd op poort 4444 voor JSON packeten.

### request:

een request ziet er zo uit:

`{'req': '<request type>', 'key'='<key>'}`

request type kan zijn:
* login
* maak account aan
* get user info
* ...

de key is een sleutel die de server returnd bij het inloggen

### response:

een response ziet er zo uit:

`{'res': '<response code>', ...}`

een response code kan zijn:
* OK
* ERR
* ...

