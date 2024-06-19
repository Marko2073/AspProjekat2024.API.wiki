# Implementirane funkcionalnosti
Projekat je izrađen u skladu sa svim principima dobre prakse u softverskom inženjeringu, što osigurava visoku kvalitetu, održivost i skalabilnost sistema. Sledeće funkcionalnosti su implementirane:

## Autentifikacija i autorizacija
### Kredencijali za logovanje su (Email:markomarkovicx2073@gmail.com, Password:Password123).
Login (prijava) korisnika: Omogućava korisnicima sigurno prijavljivanje na sistem.
Registracija korisnika: Proces registracije novih korisnika sa potvrdom putem emaila.
Autorizacija pomoću JWT tokena: Osigurava bezbedan pristup zaštićenim delovima aplikacije korišćenjem JSON Web Tokena.
## CRUD operacije
CRUD (kreiranje, čitanje, ažuriranje, brisanje) za sve tabele: Omogućava kompletno upravljanje podacima u bazi, obezbeđujući fleksibilnost i kontrolu nad informacijama.
## Dohvatanje podataka
Dohvatanje podataka iz svih tabela sa pretragom po ključnim rečima: Omogućava korisnicima brzo i efikasno pretraživanje podataka.
Dohvatanje podataka iz svih tabela po ID-u: Precizno dohvatanje specifičnih zapisa iz baze podataka.
## Korpa
Dodavanje proizvoda u korpu: Korisnici mogu lako dodavati proizvode u svoju korpu za kupovinu.
Povećavanje i smanjivanje količine proizvoda u korpi: Fleksibilno upravljanje količinom proizvoda u korpi.
Poručivanje proizvoda: Finalizacija kupovine sa opcijom pregleda i potvrde porudžbine.
## Pregled porudžbina
Pregled prethodnih porudžbina korisnika: Omogućava korisnicima uvid u njihove prethodne porudžbine, čime se povećava transparentnost i kontrola.
## Filtriranje i paginacija
Filtriranje proizvoda: Napredne opcije filtriranja kako bi korisnici lako pronašli proizvode koji im odgovaraju.
Paginacija rezultata pretrage: Podela rezultata pretrage na strane za lakše pregledanje.
## Baza podataka
Baza je kreirana pristupom "code first": Ovaj pristup omogućava brzu i efikasnu izradu baze podataka direktno iz koda aplikacije.
## Logovanje
Logovanje svih use case-ova omogućava detaljno praćenje svih operacija koje se izvršavaju u sistemu radi lakšeg praćenja i dijagnostike, uz dodatnu mogućnost prikaza svih logova sa filtriranjem po različitim kriterijumima i paginacijom.Logovanje grešaka: Beleženje svih grešaka koje se javljaju, omogućavajući bržu identifikaciju i rešavanje problema.
## Globalni middleware
Globalni middleware za hvatanje svih mogućih grešaka: Centralizovano upravljanje greškama koje poboljšava stabilnost sistema.
## Granulacija prava pristupa
Granulacija use case-ova na nivou korisnika: Detaljno definisanje prava i mogućnosti svakog korisnika, omogućavajući preciznu kontrolu pristupa.
## Slanje mejlova
Slanje mejla pri registraciji korisnika: Automatsko slanje mejlova za potvrdu registracije, čime se poboljšava sigurnost i komunikacija sa korisnicima.
## Upload slika
Upload slika za proizvode: Omogućava dodavanje i ažuriranje slika proizvoda, čineći prezentaciju proizvoda vizuelno privlačnijom.
## Update use case-ova
Update use case-ova za korisnika: Mogućnost ažuriranja specifičnih operacija i funkcionalnosti za svakog korisnika.
## Komande i upiti
Svi use case-ovi su podeljeni na komande i query: Jasna separacija odgovornosti unutar sistema, poboljšavajući čitljivost i održivost koda.
## Dodatne funkcionalnosti
I mnoge druge dodatne funkcionalnosti koje čine sistem robusnim i fleksibilnim, spremnim za buduće nadogradnje i proširenja.

## Svi Use Case-ovi 

1. Search Brands
2. Create Brand
3. Create Model
4. Search Models
5. Register User
6. Modify User Access
7. Adding new specification
8. Model Create
9. Add specification to Model
10. Upload picture
11. Add Price
12. Create User Cart
13. Add Product To Cart
14. Confirm purchase
15. Get Products
16. Update Brand
17. Update Model
18. Get Model Versions
19. Update Model Version
20. Get Model Version Specification
21. Update Model Version Specifications
22. Get Pictures
23. Update Picture
24. Get Prices
25. Update Price
26. Get Specifications
27. Update Specification
28. Delete Brand
29. Delete Model
30. Delete Model Version
31. Delete Model Version Specification
32. Delete Picture
33. Delete Price
34. Delete Specification
35. Delete User
36. All Orders
37. Get One Brand
38. Get One Model
39. Get one Model Version
40. Delete Item From Cart
41. Insert Product
42. Get Users
43. Get One User
44. Get One Specification
45. Get Logs