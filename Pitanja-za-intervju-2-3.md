 - Sta je to DNS?
Domain Name System. DNS server pretvara hostname u IP adresu. 

 - Sta se desava kada se u Web browser-u u address bar unese https://www.google.rs/search?q=example i pritisne ENTER?

 The construction of PLOS search queries deviates from the standard Solr query URL by using ‘search‘ instead of ‘select‘ when making request to the end point.

Example: http://api.plos.org/search?q=...


 - Sta je to ephemeral port?
To je kratkotrajni port na strani klijenta za IP komunikaciju koji se automatski dodeljuje od strane IP stack softvera. Kada se sesija zavrsi port se oslobadja. Naziva se jos i dinamicki port.

 - Sta je to HTTPS?
To je kombinacija HTTP sa SSL/TSL protokolom kako bi se obezbedila enkripcija i sigurna identifikacija servera i time komunikacija ucinila sigurnijom. Https koristi port 443 kao difoltni dok http koristi port 80.

 - Sta je to "kriptografija"?
Kriptografija se bavi metodama ocuvanja tajnosti informacija. Bazira se na enkripciji (sifrovanju i desifrovanju podataka).


 - Navesti osnovne elemente web security-ja.

Five key elements of effective network security.
Identity 
Accurate and positive identification of network users, hosts, applications, services, and resources is a must. Kerberos, password tools, and protocols such as RADIUS and TACACS+ enable identification.

Perimeter security 
This enables you to control access to network applications, data, and services so only authorised users and information can pass through the network.

Data privacy 
Data privacy is the providing of confidential data on command to authorised users while protecting that information from eavesdropping or tampering. Tunnelling, encryption technologies, and protocols like IPSec provide important protection when implementing Virtual Private Networks (VPNs).

Security monitoring 
You also should regularly test and monitor security preparations. By being proactive, you can identify areas of weakness and make adjustments. When a real security event occurs, you’ll be ready.

Policy management 
It’s likely your network will grow in size and complexity. You’ll need centralised policy-management tools that use directory services to grow with the network. These tools define, distribute, enforce, and audit the security policy through browser interfaces, plus they enhance the usability and effectiveness of your network’s security solutions.


 - Koji su glavni problemi networking-a?
 
 Performance Degradation

 Host Identification

 Security Issues


 - Sta je to Garbage Collector?
To je forma automatskog upravljanja memorijom gde se oslobadja memorija koja je zauzeta od strane objekata koji se vise ne koriste (npr. kada se izvrsi neka funkcija unutar koje su objekti)

 - Koja je razlika izmedju "Pass by Value" i "Pass by Reference"?
Pass by Reference - prosledjujemo funkciji neku varijablu kao parametar tako da ce prosledjena varijabla biti promenjena ukoliko funkcija promeni njenu vrednost.
Pass by Value podrazumeva da pozivanjem funkcije prosledjujemo neku vrednost koja je ista kao i vrednost neke varijable ali funkcija menjajuci tu vrednost ne menja vrednost varijable jer su to dve odvojene vrednosti(dve lokacije u memoriji).

 - Koja je razlika izmedju interpretera i kompajlera?
Kompajler prevodi kod napisan na nekom programskom jeziku (viseg nivoa apstrakcije) na masinski jezik. Dakle pravi izvrsni fajl na masinskom jeziku koji se onda moze izvrsiti. Interpreter radi tako sto prevodi i direktno izvrsava liniju po liniju koda bez kompajliranja.

