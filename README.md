# Općenito
---

Projekt se temelji na obradi skupa podataka koji sadrži informacije o vozačima Formule 1.  
Analizom tih podataka nastoje se prikazati:
- Podaci određenog vozača  
- Trendovi performansi kroz karijeru  
- Utjecaj različitih unutarnjih i vanjskih faktora na krajnji rezultat  

Podaci korišteni u projektu dolaze iz datoteke **`F1Drivers_Dataset.csv`**, koja sadrži informacije o vozačima Formule 1 u razdoblju od **1950. do 2022. godine**.

---

##  Prikazi i vizualizacije
Za analizu i vizualizaciju podataka predloženi su sljedeći prikazi:

- **Linijski dijagram** – prikaz općih statistika (npr. broj utrka po desetljeću)  
- **Kružni dijagram** – prikaz statistika pojedinog vozača  
- **Tablični prikaz** – prikaz općenitih podataka o odabranom vozaču  

---

##  Ključne funkcionalnosti
- Prikaz karte svijeta i bojanje država prema aktivnim vozačima  
- Prikaz popisa F1 vozača na temelju odabranih filtera  
- Prikaz detaljnih statistika odabranog vozača  
- Prikaz grafova  

---

##  Osnovno ponašanje aplikacije
- Promjenom godine ažurira se karta i popis vozača  
- Odabirom države ažurira se popis vozača  
- Odabirom checkboxova ažurira se popis vozača  
- Odabirom vozača prikazuju se njegove statistike  
- Iz padajućeg izbornika moguće je odabrati prikaz linijskog grafa  

---

##  Elementi interakcije
- **Klizač** za odabir godine  
- **Karta svijeta** za odabir države  
- **Gumb** za brisanje svih odabranih filtera  
- **Checkbox** filteri  
- **Tražilica (search bar)** za pronalazak vozača  

---

##  Korištene tehnologije
1. HTML5  
2. CSS3  
3. JavaScript  
4. D3.js  
5. TopoJSON  
6. CSV (kao baza podataka)  

---

##  Upute za korištenje
1. **Karta svijeta:** Klikom na državu filtriraju se vozači prema nacionalnosti.  
2. **Klizač za godinu:** Povlačenjem klizača mijenja se prikaz aktivnih vozača za odabranu godinu.  
3. **Checkbox filteri:**
   - *Aktivan vozač* – prikazuje samo trenutno aktivne vozače  
   - *Svjetski prvak* – prikazuje samo vozače koji su osvojili naslov  
4. **Pretraživanje:** Unesi dio imena u tražilicu kako bi pronašao određenog vozača.  
5. **Statistike vozača:** Klikom na vozača prikazuju se njegovi podaci i grafički prikaz učinka.  
6. **Dropdown izbornik:** Odaberi statistiku koju želiš prikazati po desetljećima.  
7. **Gumb "Očisti filtere":** Resetira sve filtere i vraća prikaz na početno stanje.  

---

<img width="1886" height="879" alt="a" src="https://github.com/user-attachments/assets/bdb3f92d-160d-48d9-ad4f-0b50b101927f" />

---

