Projekat : Aplikacija za elektronsko glasanje na izborima

1. Koliko je korisnika sistema i ko su oni?
2. Postoje li administratori?
3. Kako se razlikuje interakcija tih korisnika?
4. Koje informacije može dobiti koji od korisnika (statistike izlaznosti, ...)?
5. Da li treba napraviti stranicu koja prije predaje omogućuje provjeru odabranih podataka?
6. Koje probleme (koji trenutno postoje) je potrebno ukloniti elektronskim izvođenjem izbora?
7. Postoje li neke mogućnosti koje bi voljeli da sistem posjeduje ili nešto što bi elektronskim načinom glasanja trebalo automatizirati?
8. Koje uslove korisnici moraju zadovoljiti da bi pristupili glasanju (u slučaju glasača) ?
9. Koje informacije se trebaju provjeravati u slučaju da administrator želi pristupiti sistemu?
10. Da li treba postojati posebna stranica sa pravilima na početku glasanja ili ispred svakog "pitanja" treba stajati pravilo?
11. Koji su koraci koje korisnik (od trenutka kada unese lične podatke do kraja) treba proći? (Koliko zasebnih stranica, kako trebaju biti organizovane, trebaju li dodatni pop-up prozori validirati odabrane podatke i koje, npr."Da li ste sigurni da želite završiti glasanje?").
12. Objasnite kako treba izgledati aplikacija (koji set boja, kako trebaju izgledati dugmad...)?
13. Kako treba izgledati administratorski interfejs? Koji korisnici mogu dodavati kandidate na spisak? Da li treba postaviti različite mogućnosti unosa za različit tip izbora (lokalni/opći)?
14. Koji korisnik posjeduje koja prava pristupa?
15. Kako treba odvojiti pristup za administratore od pristupa za glasače?(Npr. da zlonamjerni glasač isprobava nasumično podatke administratora i time pokuša mijenjati rezultate izbora?)

***
Odgovori na pitanja:
1. Od korisnika potrebno je imati glasača i administratora koji ima uvid u statistike i rezultate.
2. Da, potrebno je omogućiti postojanje administratora koji može pristupiti rezultatima glasanja te sveopćim statistikama, no ne može pristupiti pojedinačnim glasovima niti ih na bilo koji način urediti.
3. Obični korisnik (glasač) ima mogućnost da izvrši glasanje samo jedanput te da preda svoj glas nakon čega dobiva obavijest da je uspješno obavio glasanje. Administrator u svakom momentu može pristupiti trenutnim statistikama te krajnjem rezultatu glasanja.
4. Glasač može samo glasati i dobiti obavijest da je uspješno glasao dok administrator nema uvid u pojedinačne glasove te samo može vidjeti sveukupnu statistiku, izlaznost.
5. Poželjno bi bilo omogućiti pregled i izmjenu odabira prije predaje glasa.
6. Cilj elektronskog glasanja jeste automatizovanje pregleda i brojanja glasova.
7. Ništa izvan dogovorenog nije potrebno dodatno omogućavati.
8. Korisnik mora biti punoljetan, njihov glas ne smije biti već u bazi (znači da su već obavili glasanje), validan JMBG. 
9. Administrator pristupa posebno određenim e-mailom i šifrom.
10. Bitno je da glasač na svakom pitanju ima prikazana pravila.
11. Način na će se validirati podaci i koliko će biti prozora te koji su to prozori je ostavljeno vama na izbor.
12. Set boja, dugmad, forme te čitav izgled i uređenje je prepušten Vama na izbor.
13. Administratoru je omogućeno da postavi listu kandidata, tip izbora te dodatna ograničenja (ukoliko budu potrebna). Izgled administratorskog interfejsa je ostavljen Vama na izbor.
14. Prava pristupa su objašnjena kroz prethodne odgovore.
15. Šifru administratora potrebno je odrediti tako da mora imati minimalno jedno veliko slovo, jedan broj, jedan specijalni znak, te ukupno minimalno 8 karaktera. Formiranje što kompleksnije šifre trebalo bi pružiti dovoljnu zaštitu od zlonamjernih napada.