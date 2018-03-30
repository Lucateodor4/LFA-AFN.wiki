Am creat o structura numita "State" (stare) care retine datele pentru fiecare stare a automatului, apoi am creat o structura numita "Edge" (muchie) care retine litera care se pune pe muchie, nodul de start si nodul de sfarsit.
Am format functia "NFA" (AFN) de tip bool care la sfarsit imi returneaza adevarat sau fals.
Am creat un fisier "datein.txt" in care am introdus datele pentru verificarea programului propriu-zis.
Functia main 
- Am deschis fisierul "datein.txt", dupa care am luat un sir de caractere "word" care imi retine cuvantul din fisier si o variabila "nStates" care imi retine numarul de stari. 
- Am introdus din fisier valorile pentru "word" si "nStates". 
- Mi-am declarat o variabila "States" pentru a retine fiecare stare in parte conform cu structura initiala, dupa care am initializat fiecare stare in parte. 
- Dupa ce am terminat cu initializarile am verificat pentru fiecare stare in parte daca este finala. 
- Am introdus numarul de muchii din fisier pentru fiecare stare in parte.
- Am introdus din fisier literele si am verificat in ce stare am ajuns cu fiecare din ele, dupa care am afisat starea.
- In final am afisat apartenenta la limbaj.
