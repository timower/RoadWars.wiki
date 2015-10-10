de server is geschreven in python 3.

# Server
de server luisterd op poort 4444 voor JSON packeten.

### request:

een request ziet er zo uit:

`{'req': '<request type>', ....}`

request type kan zijn:
* login
* maak account aan
* get user info
* ...

### response:

een response ziet er zo uit:

`{'res': '<response code>', ...}`

een response code kan zijn:
* OK
* ERR
* ...

