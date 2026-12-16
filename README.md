# Sistem de Gestiune Casă de Bilete – Cinematograf (POO)

Aplicație consolă dezvoltată în C++ folosind principiile Programării Orientate pe Obiecte pentru administrarea emiterii și vânzării biletelor.

## Structura claselor și relațiile dintre ele

* **`Bilet` (Clasa de bază):** Definește atributele comune (`id`, `eveniment`, `pretBaza`, `rand`, `loc`) și membrul static `totalBileteCreate`. Implementează încapsularea prin setteri cu validare, constructori (implicit, cu parametri folosind `this->`, de copiere), destructor virtual cu mesaj, metode virtuale și metoda supraîncărcată `aplicaReducere`.
* **`BiletStandard` (Derivată din `Bilet` – moștenire publică):** Adaugă atributul `este3D` și redefinește (`override`) metoda `calculeazaPretFinal()` (+5 RON pentru proiecții 3D) și `afisare()`.
* **`BiletVIP` (Derivată din `Bilet` – moștenire publică):** Adaugă atributele `meniuInclus` și `zonaLounge`, redefinind calculul prețului (+50% tarif VIP + 20 RON dacă include meniu) și afișarea.
* **`CasaBilete` (Clasa de gestiune – compunere/agregare):** Conține un `std::vector<Bilet*>` și gestionează operațiile CRUD, citirea din `date.in`, exportul în `raport.out` și calculul statisticilor.

## Instrucțiuni de compilare și rulare

Compilare folosind `g++`:
```bash
g++ -std=c++17 -Wall main.cpp -o casa_bilete.exe
