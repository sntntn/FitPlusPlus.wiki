## 26.11 - 9.12

# Planirano za ovaj sprint:

**Vukašin Markovic, 1051/2024**
* Postaviti osnovni skelet chat servisa.
* Definisati modele za chat poruke.
* Kreirati osnovnu strukturu baze podataka za čuvanje poruka.
* Implementirati osnovni API za slanje i primanje poruka.

**Natalija Filipović, 1013/2024**


***
**Milan Mitreski, 1073/2024**
* Istraživanje i izbor biblioteka pogodnih za API Gateway i Service Discovery.
* Početak implementacije Gateway servisa.
* Omogućavanje registracije mikroservisa na Service Discovery server.

**Čitlučanin Iva, 1033/2024**
* Istraživanje i analiza: Pregled postojećih tehnologija i tehnologija prethodno implementiranih mikroservisa radi usaglašavanja i doslednosti u budućoj implementaciji.

***
**Milenković Stefan 1076/2024**

**Labović Aleksandra 1025/2024**

***

# Uradjeno u ovom sprintu:

**Vukašin Markovic, 1051/2024**
* Resavanje [pada operativnog sistema prilikom pokretanja aplikacije na Linux operativnom sistemu](https://github.com/users/sntntn/projects/7?pane=issue&itemId=88693874&issue=sntntn%7CFitPlusPlus%7C4).
* Implementiran osnovni skelet chat servisa.
* Definisani modeli za chat poruke.
* Kreirana osnovna strukturu baze podataka za poruke (MongoDB).
* Implementiran API za slanje i primanje poruka (**CR**UD).



**Natalija Filipović, 1013/2024**
* Resavanje [pada operativnog sistema prilikom pokretanja aplikacije na Linux operativnom sistemu](https://github.com/users/sntntn/projects/7?pane=issue&itemId=88693874&issue=sntntn%7CFitPlusPlus%7C4).


***
**Milan Mitreski, 1073/2024**
* Izabran alat Consul (za Service Discovery) i biblioteka Ocelot (za API Gateway). Bitno je koristiti verziju 23.0.0 Ocelot-a (pretpostavka je da verzija 23.4.0 nije stabilna u smislu integracije sa Consul alatom).
* Početna, stabilna verzija Gateway servisa implementirana, uz korišćenje Service Discovery-a.
* Postojeći mikroservisi unapređeni tako da se registruju na Consul server, pri čemu postaju dostupni preko API Gateway-a.


**Čitlučanin Iva, 1033/2024**
* Istraženi prethodno implementirani mikroservisi
* Održan sastanak sa timom radi uskladjivanja tehnologija
* Predloženo refaktorisanje prethodno implementiranih mikroservisa i prebacivanje njihove zaduženosti u rezervacioni mikroservis

***
**Milenković Stefan 1076/2024**

**Labović Aleksandra 1025/2024**

***


