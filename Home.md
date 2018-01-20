# Welcome to the Dijkstra DSTG wiki!

# Zadatak

**Projekt optičke mreže**

Tvrtka Hrvatski Telekom je jedna od vodećih telekomunikacijskih tvrtki. Hrvatski Telekom je uvijek nastojao biti najbolji u svom području i preduhitriti konkurenciju. Također, ova tvrtka je uvijek nastojala uvoditi nove tehnologije u upotrebu. Rukovodeći kadar tvrtke odlučio je krenuti u projekt izgradnje optičke mreže. Optička mreža je budućnost telekomunikacija i interneta. Projekt je izuzetno zahtjevan i kompleksan. Projekt optičke mreže će zahtjevati puno radne snage, puno materijala i puno troškova.  Cilj cijele tvrtke je izgraditi projekt što efikasnije moguće, odnosno uz što manje troškove. Vi ste zaposlenici tvrtke Hrvatski Telekom. Vaš tim je tijekom godina zadobio povjerenje šefova, te ste dodjeljeni na projekt izgradnje optičke mreže.  Odlukom vašeg šefa dodijeljena vam je Međimurska županija. Šef je bio korektan te ste dobili kartu područja. Na karti vrhovi predstavljaju naselja, a bridovi predstavljaju ceste. Zadatak vašeg tima je osmisliti jedan način „dostave“ optičke mreže svim naseljima u toj županiji. Dakle, završetkom projekta sva naselja u županiji moraju imati pristup optičkoj mreži.

![zadatak](https://raw.githubusercontent.com/dinovos/Dijkstra_DSTG/master/img/zad1.PNG)


## Programsko rješenje

### 1. Glavni izbornik

Forma glavnog izbornika sadrži prikaz zadatka, matrice dobivene na osnovi grafa te dijela za izračun. 
Pritiskom na slike dobivaju se uvećani pregledi istih. U dijelu za izračun korisnik ima mogućnost odabira vrha iz kojeg želi pokrenuti pretraživanje. Odabirom vrha i pritiskom na gumb "Izračunaj "korisnik dobiva rezultat dobiven Dijkstrinim algoritmom za pronalaženje najkraćeg puta iz odabranog vrha.

<p align="center">
<img src="https://raw.githubusercontent.com/dinovos/Dijkstra_DSTG/master/img/sl1.png"></img>
</p>

### 2. Izgled rješenja

Nakon što korisnik odabere vrh koji će biti polazna točka i klika na gumb "Izračunaj" u textbox-u se ispisuju najkraće udaljenosti od odabranog vrha.

<p align="center">
<img src="https://raw.githubusercontent.com/dinovos/Dijkstra_DSTG/master/img/sl5.png"></img>
</p>

### 3. Prikaz optičke mreže

U prikazu optičke mreže vrhovima koji predstavljaju gradove pridružene su vrijednosti od 0 do 39. Gradovi u ovom slučaju predstavljaju vrhove grafa na kojem provodimo Dijkstrin algoritam. Bridovima su dodijeljene nenegativne vrijednosti koje predstavljaju udaljenosti između vrhova.

<p align="center">
<img src="https://raw.githubusercontent.com/dinovos/Dijkstra_DSTG/master/img/sl2.png"></img>
</p>


### 4. Prikaz matrice 

Matrica je dobivena iz grafa sa slike iznad. Matrica prikazuje koji su vrhovi međusobno povezani i kolika je težina te veze. U ovom slučaju kada imamo 40 vrhova, imamo 1600 vrijednosti unutar matrice, pošto je matrica kvadratna.

<p align="center">
<img src="https://raw.githubusercontent.com/dinovos/Dijkstra_DSTG/master/img/sl3.png"></img>
</p>




