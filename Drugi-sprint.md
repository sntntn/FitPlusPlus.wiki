## 10.12 - 23.12

# Planirano za ovaj sprint:

**Vukašin Markovic, 1051/2024**
* Kreirati ChatSession (model, API, kolekcija, MongoDB) - individualni čet izmedju trenera i klijenta


**Natalija Filipović, 1013/2024**


***
**Milan Mitreski, 1073/2024**
* Povezati IdentityService sa implementiranim API Gateway-om i Service Discovery-jem
* Premestiti konfiguraciju za Ocelot i Consul u `docker-compose.override.yml`
* Započeti implementaciju NotificationService-a
* Istražiti koje biblioteke su pogodne za push odnosno email notifikacije.


***
**Milenković Stefan 1076/2024**

**Labović Aleksandra 1025/2024**

***

# Uradjeno u ovom sprintu:

**Vukašin Markovic, 1051/2024**
* Kreiran ChatSession model: Implementiran model za individualni čet između trenera i klijenta, uključujući polja za poruke i status sesije (otključana/zatvorena)
* Razvijene i testirane HTTP metode:
**         Implementirane osnovne CRUD operacije za rad sa sesijama.
**         Sve metode uspešno upisuju i čitaju podatke iz baze podataka (MongoDB).
**         Integracija sa Dockerom: MongoDB baza i aplikacija pokrenuti i povezani koristeći Docker kontejnere, omogućavajući lako i prenosivo razvojno okruženje.
Testirano i potvrđeno ispravno ponašanje: Svi endpointi su testirani za rad sa podacima u MongoDB bazi u Docker okruženju.

**Natalija Filipović, 1013/2024**


***
**Milan Mitreski, 1073/2024**


***
**Milenković Stefan 1076/2024**

**Labović Aleksandra 1025/2024**

***


