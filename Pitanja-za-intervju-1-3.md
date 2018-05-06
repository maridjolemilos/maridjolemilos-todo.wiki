- **Opisati standardnu arhitekturu racunara**.
Arhitektura računara je unutrašnja struktura digitalnog računara koju sačinjava dizajn i raspored skupa instrukacija i registara za skladištenje podataka.

Von Neumannova arhitektura (VNA) dobila je naziv po matematičaru John von Neumannu koji je bio konzultant prilikom izgradnje računala prve generacije ENIAC. Von Neumann je dokumentirao organizaciju ENIAC-a i zbog tog se razloga sva računala koja imaju sličnu organizaciju ili arhitekturu nazivaju računala sa von Neumannovom arhitekturom. Odlike von Neumanove arhitekture su definirane s tri svojstva:

programi i podaci koriste jedinstvenu glavnu memoriju
glavnoj se memoriji pristupa kao jednodimenzionalnom nizu (tj. sekvencijalno)
značenje (semantika) ili način primjene podataka nije spremljeno s podacima

VNA računala imaju sljedeće gradivne elemente koji su prisutni i u ostalim arhitekturama:

Aritmetičko-logička jedinica (ALU) - obavlja aritmetičko-logičke operacije
Upravljačka jedinica - pretvara naredbe u signale unutar računala
Glavna memorija - za spremanje podataka i izvršnog koda
Ulazno/izlazne jedinice - pružaju sučelje između korisnika ili ostalih dijelovima računala, npr. sekundarnim memorijama(tvrdi disk, disketa)


Fon Nojmanova arhitektura. KONTROLNA JEDINICA komunicira sa memorijom i ALU tj upravlja njima. ALU je u komunikaciji sa CU i memorijom. U okviru ALU se nalazi akumulator koji spaja ALU sa ulazom i izlazom.

- **Navesti tipove memorija koje su u upotrebi pri radu racunara.**
Memorija računara može biti unutrašnja i spoljašnja. Unutrašnja memorija je namenjena privremenom pamćenju podataka i programa i procesor joj može direktno pristupiti. Spoljašnja memorija služi za dugotrajno čuvanje programa i podataka.

Najvažnije karakteristike memorije su:

Kapacitet- broj bajtova ili bitova koji se mogu zapamtiti u memoriji
Vreme pristupa-vremenski interval koji protekne od dovođenja signala za definisanje pristupa do završetka upisa ili čitanja
Brzina prenosa podataka- broj bitova, bajtova koje uređaj može preneti u jednoj sekundi
Cena bita memorije-odnos ukupne cene memorije prema kapacitetu memorije

Glavna (operativna ili radna) memorija, RAM (Random Access Memory-memorija sa slučajnim pristupom) služi da prihvati i čuva ulazne podatke, medjurezultate i krajnje rezultate obrade podataka, a takodje služi i za smeštanje korisnikovog programa.Obično se u glavnu memoriju smeštaju podaci koji se obradjuju i instrukcije korisnikovog programa koji se izvršava. Ostali programi i podaci koji se trenutno ne obradjuju nalaze se memorisani na nekoj spoljnoj memoriji. Sadržaj RAM-memorije se gubi po isključivanju računara. Karakteristike ove memorije bitno utiču na performanse računara posebno na brzinu.

Memorija samo za čitanje (ROM-Read Only Memory)  može samo da se čita, dok je upisivanje u nju nemoguće. Njen sadržaj  je upisan prilikom fabrikacije; on se stalno nalazi u ROM-memoriji, tj. ne gubi se ni prilikom gubitka napona napajanja. Zbog osobine da njihov sadržaj ostaje stalno memorisan, tj. trajno je zaštićen, ROM-memorije se koriste za smeštaj važnih informacija, podataka i instrukcija koji su neophodni pri radu računara.

Skrivena ili keš (Cache) memorija je jedna vrsta ultra-brze memorije manjeg kapaciteta i postoji kod računara sa glavnom memorijom velikog kapaciteta. Ona predstavlja lokalnu memoriju procesora. Smisao ove memorije je da se premosti veliki jaz izmedju brzine procesora i glavne memorije. Procesor se u toku rada u većini slučajeva obraća toj memoriji, pa se na taj način postiže veća brzina rada centralne jedinice jer se vreme pristupa glavnoj memoriji efektivno smanjuje oko pet puta. Njen kapacitet obično iznosi oko 5% kapaciteta glavne memorije.

Baferi (buffers) su djelovi RAM memorije koje neki programi alociraju za svoje potrebe. Jedna od čestih primena je prilikom ulaza i izlaza podataka. Na primjer, ako računar ne može dovoljno brzo da obrađuje podatke koji mu se dostavljaju, oni se privremeno deponuju u bafer dok ne stignu na obradu, da se ne bi prekidao proces unošenja. Slično, pri štampanju, ako štampač ne može dovoljno brzo da odštampa podatke, oni se šalju u bafer (spooler), gdje čekaju u redu za štampu.

Jedinice spoljne memorije se prema pristupu dele na:

–        Jedinice spoljne memorije sa direktnim pristupom (disketa i hard disk)

–        Jedinice spoljne memorije sa sekvencijalnim pristupom (magnetna traka)

–

S obzirom na to da se sadržaj unutrašnje memorije kopira, bajt po bajt na spoljnu memoriju, to se kapacitet spoljne memorije  izražava u istim jedinicama kao kapacitet unutrašnje memorije, tj. Brojem bajtova koji može da se uskladišti na spoljnu memoriju.

Jedinice spoljne memorije su realizovane na četiri načina:

Tvrdi disk (hard disk)
Disketa (floppy disk)
Kompakt disk (CD,DVD)
Fleš (flash) disk ili SSD (Solid State Disk)
Hard disk

Hard disk se sastoji od više ploča premazanih magnetnim materijalom postavljenih na istoj osovini.
Brži je i znatno većeg kapaciteta nego disketa.
Staze sa istim poluprečnikom sa gornje i donje strane svih ploča čine cilindar.
Značajni parametri za izbor diska su:
–        Srednje vreme pristupa podatcima

–        Brzina prenosa podataka

–        Kapacitet diska

Kompakt diskovi   CD i DVD

Zasnovani su na istom principu kao disk i disketa, ali je razlika u tehnologiji realizacije i kapacitetu.
Kod ovih diskova se umesto namagnetisanja magnetnog materijala nanetog na kružnu ploču, na samoj magnetnoj ploči nanose zapisi korišćenjem laserskog zraka. Pošto se ovim postupkom površina diska trajno oštećuje, jednom upisani podaci ne mogu se više menjati, već samo očitavati.

Fleš disk ili SSD

Fleš disk se sastiji od memorijskih modula (flash memorija) čiji se sadržaj ne briše kada ostanu bez napajanja strujom.
On nema mehaničkih ploča i upisno-čitajuće glave, ali naziv “disk” je ostao jer je imitirana struktura podataka na disku, tako da se sa stanovišta računara, podatcima na njemu pristupa na isti način kao kad bi bili na disku.
Ovaj disk se često GREŠKOM naziva i USB disk pošto se priključuje na USB priključak na računaru.
 S obzirom na to da nemaju mehaničkih delova, podatcima se mnogo brže pristupa nego kod klasičnog diska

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

Here's what happens, in general terms, when you press the "M" button: The keyboard sends an electrical signal, called a scan code, to the computer saying that a button was pressed. ... An interrupt tells the processor that some part of the computer has information for it to process and wants its attention.

The keyboard sends an electrical signal, called a scan code, to the computer saying that a button was pressed.
The keyboard controller interprets the scan code and determines that the letter pressed was an "M". It stores this "M" in a special memory location until the processor is ready to deal with it.
The controller sends a signal to the processor, called an interrupt. An interrupt tells the processor that some part of the computer has information for it to process and wants its attention. In this case, the keyboard controller wants the processor to look at the key you just pressed.
The processor is almost always doing many things, sharing its time among many tasks. As a result, most every event must wait its turn. The processor services interrupts based on their priority. When it is time to deal with the keypress, the processor routes it to the program for the operating system that you are using.
Assuming you are using a multi-tasking operating system like Windows, the operating system software decides which window you pressed the key in and sends a message to that window telling it a key was pressed.
The window decides what to do with the keypress. Since in this case it's your word processor window, and the key you pressed was an ordinary letter, the word processor will add that letter to its working area for the file you have open. The letter will take one byte of your computer's memory (RAM). Other keys could be handled differently (for example, if you pressed the key to tell the word processor to exit).
The window will then call the operating system to display the letter on the screen.
The operating system will display the letter on the screen by adding it to your video card's video memory.
The next time the video card refreshes your monitor (re-displays what is in its video memory) the letter will appear on the screen. Most video cards refresh the monitor between 60 and 100 times per second.

- **Sta je to virtuelna memorija?**
Prostor na HDD-u koji racunar pocinje da koristi kao ram memoriju.

2. Virtualna memorija

Virtualna memorija je rezerviran dio na tvrdom disku gdje se kopiraju podaci iz fizičke memorije (RAM). To se radi sa ciljem oslobađanja prostora u fizičkoj memoriji koja nikad ne smije biti popunjena do kraja jer bi se tada računar jednostavno zamrznuo. Znači kad pokrenete neki program on se nalazi u fizičkoj memoriji i tamo obavlja sve potrebne radnje, ali kada pokrenete još jedan program, a da prije toga niste izašli iz onog prethodnog, ovaj prvi se automatski kopira u virtualnu memoriju tako da bi oslobodio prostor za novi program koji ste pokrenuli.
Ako računaru nedostaje memorije s izravnim pristupom (RAM) potrebne za pokretanje programa ili rad s programom, sistem Windows to nadomješta pomoću virtualne memorije.
Virtualna memorija kombinira RAM računara s privremenim mjestom na tvrdom disku. Kad računaru nedostaje RAM-a, virtualna memorija premješta podatke s RAM-a na prostor nazvan stranična datoteka. Premještanjem podataka na straničnu datoteku s nje oslobađa se RAM da bi se mogao završiti rad.
Što računar ima više RAM-a, to programi brže rade. Ako nedostatak RAM-a usporava računar, povećanjem virtualne memorije to se može nadomjestiti. No računar puno brže čita podatke s RAM-a nego s tvrdog diska, stoga je bolje rješenje dodati još RAM-a.
Iako je sama ideja nastala mnogo ranije, prva virtualna memorija izrađena je 1959. godine. U današnje vrijeme ne obraćamo preveliku pažnju na taj dio sistema za pohranu podataka, no razvoj virtualne memorije je jedno od većih postignuća. Virtualna se memorija opisuje nestvarnim memorijskim prostorom jer se sastoji od stvarne postojeće primarne memorije i od zamišljenog dijela u sekundarnoj memoriji. Podržavaju je neki operativni sistemi. Microsoft DOS, na primjer, za razliku od Windowsa, ne podržava virtualnu memoriju.
Ako prelazite iz programa u program oni se automatski kopiraju iz virtualne memorije u fizičku i obrnuto. Drugim riječima, samo aktivan program se nalazi u fizičkoj memoriji dok ostali čekaju u virtualnoj.

- **Opisati razliku izmedju process-a i thread-a.**
The typical difference is that threads (of the same process) run in a shared memory space, while processes run in separate memory spaces.

Process:

An executing instance of a program is called a process.
Some operating systems use the term ‘task‘ to refer to a program that is being executed.
A process is always stored in the main memory also termed as the primary memory or random access memory.
Therefore, a process is termed as an active entity. It disappears if the machine is rebooted.
Several process may be associated with a same program.
On a multiprocessor system, multiple processes can be executed in parallel.
On a uni-processor system, though true parallelism is not achieved, a process scheduling algorithm is applied and the processor is scheduled to execute each process one at a time yielding an illusion of concurrency.
Example: Executing multiple instances of the ‘Calculator’ program. Each of the instances are termed as a process.


Thread:

A thread is a subset of the process.
It is termed as a ‘lightweight process’, since it is similar to a real process but executes within the context of a process and shares the same resources allotted to the process by the kernel.
Usually, a process has only one thread of control – one set of machine instructions executing at a time.
A process may also be made up of multiple threads of execution that execute instructions concurrently.
Multiple threads of control can exploit the true parallelism possible on multiprocessor systems.
On a uni-processor system, a thread scheduling algorithm is applied and the processor is scheduled to run each thread one at a time.
All the threads running within a process share the same address space, file descriptors, stack and other process related attributes.
Since the threads of a process share the same memory, synchronizing the access to the shared data withing the process gains unprecedented importance.

- **Koja je razlika izmedju multiprocessing-a i multithreading-a?**

Definition of Multiprocessing

A multiprocessing system is one which has more than two processors. The CPUs are added to the system to increase the computing speed of the system. Each CPU has its own set of registers and main memory. Just because CPUs are separate, it may happen that one CPU must not have anything to process and may sit idle and the other may be overloaded with the processes. In such cases, the processes and the resources are shared dynamically among the processors.

Multiprocessing can be classified as symmetric multiprocessing and asymmetric multiprocessing. In symmetric multiprocessing, all processors are free to run any process in a system. In Asymmetric multiprocessing, there is a master-slave relationship among the processors. The master processor is responsible for allotting the process to slave processors.

If the processor has integrated memory controller then adding processor would increase the amount of addressable memory in the system. Multiprocessing can change the memory access model from uniform memory access to nonuniform memory access. The uniform memory access amounts the same time for accessing any RAM from any Processor. On the other hands, non-uniform memory access amounts longer time to access some part of memory than the other parts.

Definition of Multithreading
Multithreading is the execution of multiple threads of a single process concurrently within the context of that process. Now let us first discuss what is a thread? A thread of a process means a code segment of a process, which has its own thread ID, program counter, registers and stack and can execute independently. But threads belonging to the same process has to share the belongings of that process like code, data, and system resources. Creating separate processes for each service request consumes time and exhaust system resources. Instead of incurring this overhead, it is more efficient to create threads of a process.

To understand the multithreading concept let us take an example of a word processor. A word processor, displays graphic, responds to keystrokes, and at the same time, it continues spelling and grammar checking. You do not have to open different word processors to do this concurrently. It does get happen in a single word processor with the help of multiple threads.

Now let us take into consideration the benefits of multithreading. Multithreading increases the responsiveness as if one thread of a process is blocked or performing the lengthy operation, the process still continues. The second benefit of multithreading is resource sharing as several threads of a process share same code and data within the same address space.

Creating a thread is economical as it shares the code and data of the process to which they belong. So the system does not have to allocate resources separately for each thread. Multithreading can be increased on multiprocessing operating system. As multithreading on multiple CPUs increases parallelism.


Key Differences Between Multiprocessing and Multithreading

The key difference between multiprocessing and multithreading is that multiprocessing allows a system to have more than two CPUs added to the system whereas multithreading lets a process generate multiple threads to increase the computing speed of a system.

Multiprocessing system executes multiple processes simultaneously whereas, the multithreading system let execute multiple threads of a process simultaneously.

Creating a process can consume time and even exhaust the system resources. However creating threads is economical as threads belonging to the same process share the belongings of that process.

Multiprocessing can be classified into symmetric multiprocessing and asymmetric multiprocessing whereas, multithreading is not classified further.



- **Sta je to spooling?**
Omogucava preklapanje CPU procesiranja i U/I operacija. Na primer procesor jako brzo obavi potrebne operacije a stampacu je potrebno vise vremena. Da bi se ovo resilo koristi se spooling. 

- **Opisati razliku izmedju TCP/IP i UDP protokola.**
TCP/IP je protokol gde dva racunara medjusobno komuniciraju u oba pravca (npr. upit, odgovor, drugi upit na osnovu odgovora, drugi odgovor itd.). Kod UDP protokola jedan racunar salje drugom racunaru pakete informacija i to je to (fazon ja pricam i ne slusam te). 

https://support.holmsecurity.com/hc/en-us/articles/212963869-What-is-the-difference-between-TPC-and-UDP-

 
If you are the recipient and you miss some UDP packets, too bad — you can not ask for those packets again. There is no guarantee you are getting all the packets and there is no way to ask for a packet again if you miss it, but losing all this overhead means the computers can communicate more quickly.
UDP is used when speed is desirable and error correction is not necessary. For example, UDP is frequently used for live broadcasts and online games.

- **Koja je razlika izmedju IP4 i IP6 protokola?**
Internet protokoli. IP4 predstavlja adresu sa 32 bita i zapis je binarni. IP4 predstavlja adresu sa 128 bita heksadecimalnim zapisom.

https://www.webopedia.com/DidYouKnow/Internet/ipv6_ipv4_difference.html