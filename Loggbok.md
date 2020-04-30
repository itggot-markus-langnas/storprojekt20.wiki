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
Vad har hänt idag?
Idag lyckades jag fixa felet när man har registrerat sig. Felet jag hade gjort var att jag hade glömt ha en session som hämtade user_id:t vilket sabbade allt, men det är fixat nu och nu går det att chatta. Jag har dessutom under lektionens gång gjort några def-funktioner som jag skall implementera när jag känner mig hyfsat klar med sidan, dessa är till för att strukturera min kod (MVC)

Vad händer nästa gång?
Nästa gång är tanken att jag skall försöka mig på att fixa en cooldown ifall man försöker logga in flera gånger, lite osäker på hur man gör detta i nuläget men jag skall försöka mitt bästa.

19
Vad har hänt idag?
Idag kollade jag upp lite hur man kunde fixa en cooldown på lättast sätt och använde mig av Time.now då det verkade vara lättast. Dock fick jag det inte att fungera som jag ville. Så fort jag skrev in fel lösenord så kom jag tillbaka till login-sidan och hade inte fått någon cooldown, kom senare på att detta berodde på att jag helt hade glömt en "redirect('/error')", och efter det fungerade allt som jag ville.

Vad händer nästa gång?
Nästa gång är tanken att jag skall försöka fixa en admin-funktion.

26
Vad har hänt idag?
Idag började jag kolla på hur man lättast skulle kunna fixa en admin-funktion på min sida. Det jag gjorde var att jag la till ytterligare en kolumn i mitt table som hette "admin", därefter satte jag en "1" bredvid den personen jag ville skulle vara admin. Längre än så här kom jag inte då jag bollade idéer med några klasskompisar om vad en admin skulle kunna ha för funktioner på hemsidan. I nuläget lutar det åt att den antingen skall kunna läsa alla människors chattar eller kunna ta bort en användare helt från sidan.

Vad händer nästa gång? 
Tills nästa gång skall jag ha bestämt mig vad en admin skall kunna göra på min sida och därefter göra mitt bästa för att implementera det.

2
Vad har hänt idag?
Jag bestämde mig för att göra så att en admin hade makten att ta bort användare från min sida, jag var dock osäker på hur detta skulle gå till och hur det skulle se ut. Efter mycket tänkande kom jag fram till att det under "chattknappen" för en admin skulle läggas till en "Delete User-knapp" som endast admins kan se. Detta gjordes lätt i slim med ett if-statement som kollar att if admin == true
" form method="post" action="/#{item['id']}/delete"
button type="submit" Delete User"
Vilket gör att ifall en användare är admin så skapas det en knapp som därefter skall ta bort användare, hann dock inte fixa att den ser ifall man är admin eller inte.

Vad händer nästa gång?
Fortsätta med admin-funktionen

16
Vad har hänt idag?
Idag har jag lyckats bli helt klar med min admin-funktion. Så jag gjorde detta var att jag vid min post('/login') kollar ifall " if result.first["admin"].to_s == '1'" (alltså ifall det är en etta i kolumnen jag la till tidigare) och i så fall gör användaren till en admin. Ifall detta är sant tilldelas admin = true och annars false. Jag gjorde därefter att ifall man är admin så kan man trycka på knappen och ta bort en användare, detta gjorde jag genom en post('/delete') som "  db.execute('DELETE FROM users WHERE id=?', [id])" ifall man trycker på knappen.

Vad händer nästa gång?
Nästa gång är tanken att jag skall kolla hur man kan fixa en gruppchatt och dessutom fixa yardoc.

23
Vad har hänt idag?
Jag har installerat allt för yardoc, har dock inte lagt till någonting i den än, jag har dessutom börjat med en gruppchatt, har dock inte kommit särskilt långt. Har endast lagt till en knapp för gruppchatten och skapat två nya tabeller i min sqlite, en "connector" och en "group_chat"

Vad händer nästa gång? 
Fortsätta med gruppchatten

