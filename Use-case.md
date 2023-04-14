# Diagram
![Use case diagram](https://user-images.githubusercontent.com/116634682/231988315-9347aa46-9aa3-4a46-aba2-dcf32d1499d5.png)

# Beskrivelser

**Søg fag**  
_aktør: Bruger_  
_includes: Returner resultat_  
* Bruger trykker "1" på startmenuen.
* Brugeren bliver vist en liste af fagene.
* Brugeren indtaster et fag.

**Søg lærer**  
_aktør: Bruger_  
_includes: Returner resultat_  
* Bruger trykker "2" på startmenuen.
* Brugeren bliver vist en liste af lærerne.
* Brugeren indtaster navnet på en lærer.

**Søg elev**  
_aktør: Bruger_  
_includes: Returner resultat_  
* Bruger trykker "3" på startmenuen.
* Brugeren indtaster navnet på en elev.

**Forkert indtastning**  
_aktør: Bruger_  
* Brugeren trykker en anden tast på startmenuen.
* Intet sker/Siden bliver refreshet.

**Returner resultat**
* Søger efter brugerens indtastning.
* Udskriver resultatet på skærmen.
* Går tilbage til startmenuen.

**Ikke fundet**  
_extends: Returner resultat_  
* Hvis brugerens indtastning ikke blev fundet, bliver en fejlbesked udskrevet.
* Går tilbage til startmenuen.