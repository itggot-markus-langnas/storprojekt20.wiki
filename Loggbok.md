17
Vad har hänt idag?
Idag var första dagen vi fick med vårt slutprojekt, under lektionens gång satt jag och diskuterade med några klasskamrater och försökte komma på ett tema och ämne på hemsidan jag skall göra.

Vad händer nästa gång?
Nästa gång är målet att komma på vad min hemsida skall handla om då jag inte kom på något.
23
Vad har hänt idag?
Kommit på en idé till min sida (chattsida)
Brainstormat idéer om hur sidan skall se ut

Vad händer nästa gång?
Fortsätta brainstorma och börja koda

30
Vad har hänt idag?
Kommit fram hur jag vill att sidan skall vara
Börjat att dela upp min kod

Vad händer nästa gång?
Mer fokus på kodandet

6
Vad har hänt idag? 
Börjat med ett inloggningssystem till min sida
Börjat att göra tabeller i SQLite

Vad händer nästa gång?
Fortsätta med inloggningssidan och förhoppningsvis bli klar med den.
13
Vad har hänt idag?
Blivit klar med allt i SQLite
Blev dessutom helt klar med min inloggningssida

Vad händer nästa gång?
Nästa gång är tanken att jag ska försöka göra så att man kan se alla användare på sidan, hittills kan man bara registrera sig och logga in men man kan inte se vilka användare som finns, vilket inte är så bra för då vet man inte vem eller vilka man kan chatta med




20
Vad har hänt idag?
Idag har jag gjort så att när man loggar in så kommer alla användare upp på startsidan
Jag vill även att man ska kunna söka på användare så man slipper scrolla igenom alla namn som finns för att hitta rätt person. Jag lyckades googla upp att för att kunna göra det ska man använda sig av “LIKE” i db.execute, dock lyckades jag inte få det att fungera

Vad händer nästa gång?
Nästa gång vill jag ta en djupare titt i “LIKE” och se ifall jag kan få det att fungera

27
Vad har hänt idag?
Idag lyckades jag äntligen få det att fungera, felet var att jag från början hade skrivit: 
“db.execute("SELECT * FROM users WHERE username LIKE %(?)%”).to_s, för att få det att fungera var jag istället tvungen att skriva: “db.execute("SELECT * FROM users WHERE username LIKE ?", '%'+search.to_s+'%')”
Vad händer nästa gång?
Nästa gång är tanken att jag ska försöka göra så man kan chatta med varandra. 



5
Vad har hänt idag?
Idag har jag gjort så man kan chatta med varandra, dock blir det ett fel och fungerar inte ifall man precis har registrerat sig och försöker chatta med någon. Vet dock inte varför den beter sig på det sättet.

Vad händet nästa gång?
Nästa gång ska jag göra mitt bästa att fixa problemet så man kan chatta med varandra. Just nu fungerar det bara att chatta ifall man loggar in på sidan med en användare som redan finns, jag ska kolla varför det inte går att chatta när man precis registrerat sig.

12

