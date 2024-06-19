# Dizajn baze podataka
![Baza](https://github.com/Marko2073/AspProjekat2024.API/assets/95702488/e8ea6f7f-2880-4917-9e63-e8a1ed5e29f9)

## O bazi podataka
Ova baza podataka je dizajnirana da podrži sve funkcionalnosti koje su implementirane u projektu. Struktura baze je prilagođena specifičnim potrebama prodavnice laptopova.

Laptopovi: Svaki laptop u bazi ima pridružen brend i model. Jedan model laptopa može imati više verzija, koje se razlikuju po specifikacijama, slikama i cenama. Ovo omogućava fleksibilno upravljanje različitim varijantama proizvoda.

Korpa: Korisnici mogu dodavati laptopove u svoju korpu i kasnije ih poručivati. Ova funkcionalnost je ključna za proces online kupovine i omogućava korisnicima jednostavno upravljanje njihovim izborom proizvoda.

Korisnici: Svaki korisnik ima definisan skup funkcionalnosti koje može da izvršava. Ove funkcionalnosti su definisane u tabeli UserUseCases, koja omogućava precizno upravljanje pravima i dozvolama korisnika u sistemu.

Baza podataka je dizajnirana tako da bude efikasna i laka za proširenje, omogućavajući buduće nadogradnje i dodavanje novih funkcionalnosti bez potrebe za značajnim promenama u postojećoj strukturi.

Takođe, u API projektu u folderu database postoji skripta popunjene baze, koja olakšava inicijalizaciju baze sa podacima potrebnim za testiranje i razvoj.