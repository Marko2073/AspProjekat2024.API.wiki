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
Logovanje svih use case-ova: Detaljno praćenje svih operacija koje se izvršavaju u sistemu radi lakšeg praćenja i dijagnostike.
Logovanje grešaka: Beleženje svih grešaka koje se javljaju, omogućavajući bržu identifikaciju i rešavanje problema.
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