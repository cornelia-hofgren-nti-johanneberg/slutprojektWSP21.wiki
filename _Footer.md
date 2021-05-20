2021-03-11 
Idag har jag försökt lösa ett problem med att sidan inte uppdateras när jag uppdaterar koden. Jag har även lagt in förberedande kod till att lägga in bilder som kommer behövas till inläggen och kod till users inlogg mm. 

2021-03-18
Idag har jag gjort tillägg till banken där de olika recepten man ska gilla ligger. Jag har också fixat databasen och strukrerat där man ska kunna hämta recepten. Sen har jag även löst problemet med inkognitofönster så jag slipper använda det. Jag har jobbat både i koden och cssen. 

2021-03-25
Idag har jag fixat med db och lagt till så recpet kommer funka i flödet kopplat till databasen. 

2021-04-01
Idag har jag gjort så scroller funktionen fungerar och att man kan lägga till många recept för att använda till sina favoritrecept. Hade lite problem med att koden inte uppdaterades på sidan men det löste sig när jag startade om databasen. 

2021-04-08
Idag har jag gjort så man kan lägga till och ta bort recept genom att välja ett recept i receptbank genom att klicka på heart-knappen, jag har valt att inte lägga så mycket tid och fokus på css i detta projekt utan mer fokus på kodningen därför har jag inte styleat till exempel like-knappen. 

2021-04-15
Idag har jag gjort så det syns på recepten att man har likeat dem så man kan se hur många användare som har gillat, det vill säga hur många som har lagt till receptet på sin favoritsida.

2021-04-20
Idag har jag gjort inlogg så det fungerar att logga in och logga ut som användare och även sett till att det sparas när man uppdaterar sidan med hjälp av sessions. Jag har också lagt till en adminfunktion som gör att man kan lägga till recept från sidan och slipper göra det i databasen mauellt.

2021-05-20
Jag har gjort så man kan updatera och ta bort recept om man är admin. Skapat update och delete funktioner i model. Har även gjort post i app.rb och även där man kan få felmeddelande om man inteär inloggad och försöker ta sig till admin-funktionen. jag stötte på problem för någre veckor sen med att det inte gick att lägga till recept, de la sig bara i db. men det löste dig, berodde på count likes som låg i den långa strängen som lägger till recepten behövde ha en outer left join. 
