- **Opisati standardnu arhitekturu racunara**.
Fon Nojmanova arhitektura. KONTROLNA JEDINICA komunicira sa memorijom i ALU tj upravlja njima. ALU je u komunikaciji sa CU i memorijom. U okviru ALU se nalazi akumulator koji spaja ALU sa ulazom i izlazom.

- **Navesti tipove memorija koje su u upotrebi pri radu racunara.**
RAM - random access memory, radna memorija.
ROM - read only memory, samo za citanje, za vazne podatke, nikada se ne brise.
Buffers - delovi ram memorije koje neki program alocira za svoje potrebe
Spoljna memorija: HDD, SDD, CD, Flopi,...


- **Opisati ciklus izvrsavanja instrukcija u procesoru.**
1.Preuzimanje instrukcije - cuva se u registru za instrukcije(IR). Na kraju procesor ukazuje na sledecu instrukciju koja ce biti preuzeta u sledecem ciklusu. 2.Dekodiranje 3.Citanje efektivne adrese - (ako je direktna memorijska instrukcija nista se ne desava, ako je indirektna efektivna adresa se cita iz memorije). 4. Izvrsavanje - CU i Alu ucitava podatak i izvrsava racunsku/logicku operaciju nad njim i upisuje rezultat nazad u registar. 

- **Sta se desava kada se na kucistu racunara pritisne "power" dugme?**
BOOT SEKVENCA: ukljucivanje napajanja, procesor trazi bios rom i pokrece bios boot brogram.
POST-power on self test - provera da li su svi delovi dostupni i ispravni (ako nisu nema podizanja sistema). Bios inicializuje graficku i ispisuje BIOS STARTUP SCREEN. Bios dalje testira hardver i ispisuje konfiguraciju sistema. Bios trazi boot slog gde se nalazi program koji zna na kojoj se lokaciji nalazi OS. Load modul se izvrsava i OS se sa HDD ucitava u RAM. Nakon ovoga se pojavljuje graficko radno okruzenje ili sistemski prompt(zavisno da li je graficki ili komandno orijentisan OS). 

- **Sta se desava kada se pritisne tipka na tastaturi?**

- **Sta je to virtuelna memorija?**
Prostor na HDD-u koji racunar pocinje da koristi kao ram memoriju.

- **Opisati razliku izmedju process-a i thread-a.**

- **Koja je razlika izmedju multiprocessing-a i multithreading-a?**

- **Sta je to spooling?**
Omogucava preklapanje CPU procesiranja i U/I operacija. Na primer procesor jako brzo obavi potrebne operacije a stampacu je potrebno vise vremena. Da bi se ovo resilo koristi se spooling. 

- **Opisati razliku izmedju TCP/IP i UDP protokola.**
TCP/IP je protokol gde dva racunara medjusobno komuniciraju u oba pravca (npr. upit, odgovor, drugi upit na osnovu odgovora, drugi odgovor itd.). Kod UDP protokola jedan racunar salje drugom racunaru pakete informacija i to je to (fazon ja pricam i ne slusam te). 

- **Koja je razlika izmedju IP4 i IP6 protokola?**
Internet protokoli. IP4 predstavlja adresu sa 32 bita i zapis je binarni. IP4 predstavlja adresu sa 128 bita heksadecimalnim zapisom.
