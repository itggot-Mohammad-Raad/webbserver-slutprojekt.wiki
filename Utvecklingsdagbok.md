## Vad har jag gjort?
### 2018-03-15
 - Jag har kommit på min idé (en webbshop)
 - Jag har skrivit ner alla komponenter som sidan ska innehålla (användare, kläder, osv.)
 - Jag har skissat 2/3 av mina sidors gränssnitt
 - Jag har kopplat projektet till Github (forkat och laddad ner)
### 2018-03-22
 - Jag har delvis gjort klart mina ER-diagram för databas och sekvensdiagram, men förbättringsmöjligheter kvarstår då jag inte greppade sekvensdiagram konceptet tillräckligt bra för att göra det snyggt.
 - Jag har gjort klart gränssnitten för samtliga sidor
 - Jag har set-up vagrant och gitignora m.h.a. handledare
 - Jag har skapat projektfilerna som behövs för projektet
### 2018-03-29
 - Sjuk
### 2018-04-04
 - Har gjort alla vyer
 - Har färdigställt mina diagram (ER och SEKVENS)
 - Har gjort projektbeskrivningen på Classroom
 - Jag har gjort klart databasen
### 2018-04-12
 - Har börjat skriva slim-kod i vyerna samt ruby-kod
 - Har ändrat och kodat i källkoden
 - Har skapat en ny tabell i databasen för flera till flera relationen
### 2018-04-19
 - Har skrivit ruby-kod för många till många relationer
 - Har gjort att man kan se favoriteserade produkter på sin profil
 - Jag har förbättrat vyerna
### 2018-04-26
 - Jag har förbättrat koden till en snyggare flera till flera relation samt gjort att man kan favoritesera flera produkter och radera dem utan problem (sidan krashade innan pga av att fel information skickades genom delete formuläret).
 - Jag har förbättrat vyerna till Google materialize, är inte klar än med det men har tagit bort de flesta sidornas ordinarie slimkod (html) och ersatt dem med materialize html indelning.
 - Jag har försökt förbättra koden då variabler hade felaktiga namn som var förvirrande för kodläsaren; det är löst nu dock.
### 2018-05-03
 - Jag har skapat en modulefil och fyllt app.rb med metoder från modulen istället för att app.rb ska omfatta databashantering

## Vad var svårt/ Vad hade jag problem med?
### 2018-03-15
 - Har inte stött på några specifika problem än förutom lite bekymmer att skissa gränssnitten, men det som jag har nu funkar för övrigt.
### 2018-03-22
 - Jag hade problem med att slutföra sekvensdiagram och även lite problem med ER-diagram (flera till flera osv). Jag har inte kommit tillräckligt långt in projektet för att stöta på riktiga problem. 
### 2018-03-29
 - Sjuk
### 2018-04-04
 - Sekvensdiagramen var kluriga att lösa, jag är lite orolig hur dem faktiskt ska vara strukturellt
 - Jag är lite osäker med vyerna jag fastställt och funderar på lite problem som kommer att uppstå (hur jag ska signalera att en produkt är sparad SAMT om jag ens ska göra att man kan spara sina "köp" på isn profil; Jag tror även att det kommer att uppstå problem med att visa användarnamnet på skärmen när man är utloggad).
### 2018-04-12
 - Mitt största problem just nu är hur jag ska rada upp alla produkter vid start, kunna göra så att funktionen SPARA PRODUKT blir funktionerlig (lol), och sedan återstår problemet att ha en dynamisk sida för att visa en produkt (minns inte alls hur det funkade)
### 2018-04-19
 - Jag hade problem med flera till flera relationerna då jag fick ut fel listor av databserna (jag fick tomma arrays osv), jag löste problemet genom att sätta villkor som gjorde att man någonting i vyerna inte visades (och skrev ut "du har inga favoriter", exempelvis.)
 - Jag hade även problem med att skriva ut saker i vyerna, detta löste jag genom indenteringar, lär mig fortfarande slim så därför var det problematiskt när inte jag fick ut något pga missplacering av kod.
### 2018-04-26
 - Jag hade problem med att lösa krasher av sinatra då jag hade fel variabel namn
 - Jag hade det svårt med materialize och omskrivning av hela koden från min ordinarie slimkod till en indelning av boxar för materialize css.
### 2018-05-03
 - Jag hade problem med att förstå module konceptet men efter en förklarning av min handledare kunde jag jobba självständigt och lösa allt.

## Vad ska jag göra nästa gång?
### 2018-03-15
 - Jag ska göra klart gränssnitten för samtliga sidor
 - Göra ER-diagram samt sekvens-diagram
 - Börja skriva lite med HTML, slim
### 2018-03-22
 - Jag ska skapa databaserna
 - Jag ska börja koda på sidorna
 - Jag ska förbättra mina ER-diagram och sekvensdiagram (måste implementera bland annat hacking-proof)
 - Jag ska börja skriva kod för app.rb och göra anslutningar med databsen, få fram grunderna för sidan helt enkelt (kommer inte att tänka på gränssnitt de kommande lektionerna)
### 2018-03-29
 - Sjuk
### 2018-04-04
 - Jag ska koda layout lite smått samt börja med sessions och skapa hela filstrukturen med alla mina sidor
### 2018-04-12
 - Ska fortsätta koda och måste sedan börja med säkerhetskodningen, sedan även fixa gränssnitt så att man kan se någonting.
### 2018-04-19
 - Nästa gång ska jag förbättra min kod så att jag kan spara flera objekt som sedan ska kunna skrivas ut på profilen; jag tror även jag ska göra om vyerna till ett snyggare och stilrenare format som är enklare att navigera igenom.
### 2018-04-26
 - Nästa gång ska jag fortsätta med css samt försöka göra min rubykod mer modulär (dela upp till olika funktioner som ska köras lite här och var; detta kommer hjälpa kod läsaren (mina handlerdare) samt utvecklaren (mig eller någon anna som vill fortsätta utveckla backend).
### 2018-05-03
 - Finito
