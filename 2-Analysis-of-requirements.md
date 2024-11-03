# Functional requirements

| Request ID | Description                                                                                         | Priority | Source                     | Acceptance criteria                                                                                        |
|-------------|-----------------------------------------------------------------------------------------------|-----------|---------------------------|---------------------------------------------------------------------------------------------------------------|
| F-001       | The system allows user to register using the appropriate form.                    | High     | Stakeholder request        | If the user is registered, he logs in using his personal data. Otherwise, during the registration, he uses e-mail and password.                 |
| F-002       | The system enables the creation of an institution using the appropriate form.                                        | High  |   Stakeholder request         | The user has to be the institution leader to be enable for doing this request. |
| F-003       | The system makes it possible to send a request for access to a specific institution.                          |High   |    Stakeholder request         |It is necessary that the user has the role of a researcher to perform this action.     |
| F-004       | Each researcher in the institution is enabled to submit their project idea to the institution leader.       |High     | Stakeholder request       | The institution manager approves only one proposal per specific field. |
| F-005       | The system enables to the team leader forming the team sending the appropriate forms to the researches.                      | High    | Stakehoulder request| The team should consist of a minimum of seven members.   |  
| F-006      | The system enables communication between the team leader and other members.                     | High     | Stakeholder request        |                Team leader must have consistent communicationwith his team.|
| F-002       | The system enables the creation of an institution using the appropriate form.                                        | High  |   Stakeholder request         | The user has to be the institution leader to be enable for doing this request. |
| F-003       | The system makes it possible to send a request for access to a specific institution.                          |High   |    Stakeholder request         |It is necessary that the user has the role of a researcher to perform this action.     |
| F-004       | Each researcher in the institution is enabled to submit their project idea to the institution leader.       |High     | Stakeholder request       | The institution manager approves only one proposal per specific field. |
| F-005       | The system enables to the team leader forming the team sending the appropriate forms to the researches.                      | High    | Stakehoulder request| The team should consist of a minimum of seven members.   |              

# Ostali zahtjevi

Nefunkcionalni zahtjevi i zahtjevi domene primjene dopunjuju funkcionalne zahtjeve.
Oni opisuju kako se sustav treba ponašati i koja ograničenja treba poštivati
(performanse, korisničko iskustvo, pouzdanost, standardi kvalitete, sigurnost...). Primjeri
takvih zahtjeva u Vašem projektu mogu biti: podržani jezici korisničkog sučelja,
vrijeme odziva, najveći mogući podržani broj korisnika, podržane web/mobilne platforme,
razina zaštite (protokoli komunikacije, kriptiranje...) ... Svaki takav zahtjev potrebno
je navesti u jednoj ili dvije rečenice.

Zahtjeve možete grupirati odgovarajućim numeriranjem npr:
## Zahtjevi za održavanje1

| ID zahtjeva | Opis                                                                                                                                            | Prioritet |
|-------------|-------------------------------------------------------------------------------------------------------------------------------------------------|-----------|
| NF-3.1      | Sustav treba biti oblikovan tako da omogućuje jednostavno održavanje.                                                                           | Visok     |
| NF-3.1.7    | Sustav treba imati dovoljnu dokumentaciju.                                                                                                     | Visok     |
| NF-3.1.7.1  | Kôd sustava treba biti dokumentiran prema "Code Conventions for the Java Programming Language" dostupnim na [Oracle](https://www.oracle.com/java/technologies/cc-java-programming-language.html). | Visok     |
| NF-3.1.7.2  | Sustav treba biti opisan putem dokumenta oblikovanja /SRS/.                                                                                  | Visok     |
| NF-3.1.7.3  | Sustav treba biti popraćen "Priručnikom za rad" koji opisuje pravilnu upotrebu sustava.                                                        | Visok     |
| NF-3.1.7.4  | Sustav treba imati "Plan implementacije" za pravilno postavljanje sustava.                                                                      | Visok     |



# Dionici
Navesti dionike koji imaju interes u ovom sustavu ili su nositelji odgovornosti. To su prije svega korisnici, ali i administratori sustava, naručitelji, razvojni tim. Navesti aktore koji izravno koriste ili komuniciraju sa sustavom. Oni mogu imati inicijatorsku ulogu, tj. započinju određene procese u sustavu ili samo sudioničku ulogu, tj. obavljaju određeni posao. Za svakog aktora navesti funkcionalne zahtjeve koji se na njega odnose.

Dionik 1
Dionik 2
...
Aktori i njihovi funkcionalni zahtjevi:

A-1 Aktor 1 (inicijator) može:
funkcionalnost 1 funkcionalnost 2 F-022; F-007.3

podfunkcionalnost 1 podfunkcionalnost 2 funkcionalnost 3

A-2 Aktor 2 (sudionik) može:
funkcionalnost 1 funkcionalnost 2

> * numerirane zahtjeve upotrijebiti pri razradi obrazaca uporabe i ispitivanju 