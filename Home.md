# Cross-platform fejlesztés C# / Xamarin alapokon - Esküvőtervező alkalmazás   
![](https://github.com/tothpalcsilla/WeddingPlanner_Wiki/blob/main/images/title.PNG)  

## Az alkalmazás elindítása

A WeddingPlanner alkalmazás elindítása az alkalmazás ikonjára kattintással történik. Az indítás után egy üdvözlő képernyő köszönti a felhasználót:  
![](https://github.com/tothpalcsilla/WeddingPlanner_Wiki/blob/main/images/0_Splash.png)  
Android platformon ez egy animált splash képernyő:  
![](https://github.com/tothpalcsilla/WeddingPlanner_Wiki/blob/main/images/0_splash_a.PNG)
![](https://github.com/tothpalcsilla/WeddingPlanner_Wiki/blob/main/images/SplashMobilExtra.gif)  

## Bejelentkezés
A splash képernyő után a felhasználók a bejelentkező felületre érkeznek. A felhasználó a regisztrációkor megadott email címmel és jelszóval léphet be a rendszerbe. Amennyiben még nem rendelkezik felhasználói fiókkal, az oldal alján lévő link segítségével navigálhat át a regisztráció felületre.  
![](https://github.com/tothpalcsilla/WeddingPlanner_Wiki/blob/main/images/1_signin.PNG)

## Regisztráció
A regisztrációhoz a regisztrációs felületen meg kell adnia a keresztnevet, a vezetéknevet és az email címet (később ezzel lehet bejelentkezni), illetve egy megfelelő erősségű jelszót és annak megerősítését. Amennyiben ezzel az email címmel még nem regisztráltak felhasználót, és minden szükséges adatot megadott a user, a rendszer beregisztrálja, majd automatikusan be is lépteti.  
![](https://github.com/tothpalcsilla/WeddingPlanner_Wiki/blob/main/images/2_signup.PNG)  

## Esküvő választó felület
Az alkalmazásban két lépcsős bejelentkezés történik. Egy beregisztrált felhasználó több esküvőhöz is hozzá lehet rendelve szervezői, vendég, vagy akár szolgáltatói szerepkörben, így bejelentkezés után nem egyértelmű, melyik esküvőbe kíván belépni. Az esküvő választó felület lehetővé teszi, hogy a korábbi, illetve jövőbeli esküvők közül eldöntse a felhasználó, melyik esküvő adatlapjára szeretne átnavigálni. Ilyenkor azt választja ki, hogy az alkalmazás-felhasználójához tartozó esküvő-felhasználók közül melyikkel jelentkezik be végül. Ezen a felületen egy lista keretében láthatja azokat az esküvőket, melyhez valamilyen formában kapcsolódik (ha egy szervező meghívást küldött vendég, szervező vagy szolgáltató szerepkörre, vagy saját magunk hoztunk létre egy esküvői tervet).
Egy-egy listaelem megjeleníti az esküvőnek beállított képet, a pár nevét, az esküvő időpontját, illetve zárójelben a felhasználó adott esküvőhöz kapcsolódó szerepkörét. Adott listaelem kiválasztásával a felhasználó belép a meghívásban szereplő szerepkörrel az adott esküvői tervbe.
![](https://github.com/tothpalcsilla/WeddingPlanner_Wiki/blob/main/images/3_signin_wedding.PNG)  
A felület alján található gombbal új esküvői tervet lehet létrehozni. Ha valaki létrehoz egy új tervet, akkor annak szervezőjévé válik. Erről részletesebb leírás az Új esküvő létrehozása menüpontban olvasható.

Új esküvő létrehozása
Ha egy bejelentkezett felhasználó egy új esküvői tervet kíván létrehozni, akkor erre a felületre navigál az Esküvő választó felületről. 
Itt lehetőség van kiválasztani a terv fényképét (az esküvő választó felületen, és a főképernyőn is ez a kép jelenik majd meg az esküvő-felhasználóknak). Ezt a saját szerep kiválasztása követi. A jelenlegi működés szerint, ha valaki egy esküvői tervet hoz létre, az vagy a menyasszony, vagy a vőlegény. Mivel a bejelentkezett felhasználó email címét ismerjük, így csak a pár másik tagjának email-jét kérjük el a felhasználótól. 
A szereptől függetlenül, mindkét nevet bekérjük, hátha a regisztrációkor megadott keresztnévtől különböző névvel szeretne a meghívón szerepelni a létrehozó (például valamilyen becenéven).  
![](https://github.com/tothpalcsilla/WeddingPlanner_Wiki/blob/main/images/4_main.PNG)  
Fontos megjegyezni, hogy a pár másik tagjának nem kötelező beregisztrált felhasználónak lennie, ám ha a későbbiekben úgy dönt, hogy beregisztrál az alkalmazásba, akkor az email segítségével össze tudja kapcsolni a rendszer az alkalmazás-felhasználót az esküvő-felhasználóval, így a bejelentkezés után látni fogja az esküvők között a saját esküvői tervét is, amibe bejelentkezve ő is szervezői szerepköri jogokat kap. A létrehozás előtt még az esküvő dátumát kell kiválasztani, majd a Létrehozás gomb segítségével létrejön az esküvői terv, és a felhasználót rögtön be is jelentkezteti a rendszer ebbe a tervbe.

