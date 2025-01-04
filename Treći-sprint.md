## 24.12 - 6.1

# Planirano za ovaj sprint:

**Vukašin Marković, 1051/2024**
* Front za ChatService
* Interakcija ChatService sa PaymentService i NotificationService
* Dodatne funkcionalnosti

**Natalija Filipović, 1013/2024**


***
**Milan Mitreski, 1073/2024**


***
**Milenković Stefan 1076/2024**

**Labović Aleksandra 1025/2024**

***

# Uradjeno u ovom sprintu:

**Vukašin Marković, 1051/2024**

Dodato ogranicenje trajanja sesije na 30 dana:

  - Implementirano automatsko otkljucavanje novih cet sesija sa podrazumevanim trajanjem od 30 dana.
  - Modifikovana metoda CreateChatSessionAsync tako da postavlja polje IsUnlocked na true i automatski dodaje datum isteka pri kreiranju sesije.
  - Refaktorisan kod za pouzdano rukovanje logikom isteka i otkljucavanja sesija.

Ispravljena greska u trajanju sesije:

  - Identifikovan i otklonjen problem koji je uzrokovao nepravilno izracunavanje trajanja sesije.
  - Testirano i potvrdjeno da se sesije pravilno otkljucavaju i da dobijaju tacan datum isteka.

**Natalija Filipović, 1013/2024**


***
**Milan Mitreski, 1073/2024**


***
**Milenković Stefan 1076/2024**

**Labović Aleksandra 1025/2024**

***


