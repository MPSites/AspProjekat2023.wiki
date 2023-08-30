### **Kratak opis**
Api aplikacija zamišljena u vidu nekakavog bloga za Mercedesova vozila, na kojem korisnici mogu da pročitaju novosti o svim novim modelima i prototipima kompanije Mercedes, da kače nove modele vozila, kometarišu, vrše izmene, lajkuju, dislajkuju kako produkte tako i komentare i saznaju karakteristike o vozilima.

### **Funkcionalnosti**
Aplikacija ima CRUD funkcionalnost, zaštitu endpointa od ne autorizovanog korišćenja, dostupne funkcionalonsti podeljene su po rolama korisnika.
Autorizacija putem **JWT Tokena**, validacija unesenih podataka putem **FluentValidationa**.
Obrada grešaka i vraćanje odgovarajućih statusnih kodova, kao i logovanje aktivnosti.
Mogućnost uploada slike produkta.

Ulogovani korisnik (korisnik role) može vršiti:

-	Like (produkta, komentara)
-	Komentarisanje
-	Update profila

Ulogovanik korisnik (admin role) može vršiti:

-	Sve kao i regularni korisnik
-	Kreiranje novih produkta (adding content)
-	Update produkata
-	Brisanje produkata (deleting content)
-	Promenu statusa aktivnosti (korisnik, product, itd..)
-	Korišćenje admin panela
Moguća je pretraga:
-	Dohvatanje svih korisnika, produkata, komentara
-	Dohvatanje jednog produkta, korisnika, komentara
-	Dohvatanje proizvoljni broj najaktuelnijih “Top” komentara vezanih npr. za specifičan produkt ili produkata

Aktivnosti se beleže u konzoli

Kada korisnik lajkuje prosleđuje product ili kometar id, ista stvar kod komentarisanja, dislajk kao delete funkcionalnost.

### **Napomena:**
Podaci za bazu se generišu pomoću fakera pokretanjem data seeder-a (sem rola, premission, tipova vozila, i po jednog admin i korisničkog naloga koji je ručno dodan kao način provere funkcionalnosti admin naloga) – ali svakako šaljem i jedu SQL Skriptu.

Admin: 

- admin@mercedes.com
- admin12345

Korisnik:

- korisnik@mercedes.com
- korisnik12345

Sintaksa se razlikuje od one radjene od ove godine, projekat je rađen u **Visual Studio 2019**, korišćeni su delovi projekta iz prošlih godina (projekti koje sam radio) i njihova modifikacija nadam se da to nije problem :)
