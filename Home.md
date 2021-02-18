# Cross-platform fejlesztés C# / Xamarin alapokon - Esküvőtervező alkalmazás   
![](https://github.com/tothpalcsilla/WeddingPlanner_Wiki/blob/main/images/title.PNG)  
| Organizer role | Guest role | Supplier role |
| :---------  | :------------------- | :------------------- |
| ![](https://github.com/tothpalcsilla/WeddingPlanner_Wiki/blob/main/images/bride.gif) | ![](https://github.com/tothpalcsilla/WeddingPlanner_Wiki/blob/main/images/guest.gif) | ![](https://github.com/tothpalcsilla/WeddingPlanner_Wiki/blob/main/images/supplier.gif)   |  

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

## Új esküvő létrehozása
Ha egy bejelentkezett felhasználó egy új esküvői tervet kíván létrehozni, akkor erre a felületre navigál az Esküvő választó felületről. 
Itt lehetőség van kiválasztani a terv fényképét (az esküvő választó felületen, és a főképernyőn is ez a kép jelenik majd meg az esküvő-felhasználóknak). Ezt a saját szerep kiválasztása követi. A jelenlegi működés szerint, ha valaki egy esküvői tervet hoz létre, az vagy a menyasszony, vagy a vőlegény. Mivel a bejelentkezett felhasználó email címét ismerjük, így csak a pár másik tagjának email-jét kérjük el a felhasználótól. 
A szereptől függetlenül, mindkét nevet bekérjük, hátha a regisztrációkor megadott keresztnévtől különböző névvel szeretne a meghívón szerepelni a létrehozó (például valamilyen becenéven).  
![](https://github.com/tothpalcsilla/WeddingPlanner_Wiki/blob/main/images/4_main.PNG)  
Fontos megjegyezni, hogy a pár másik tagjának nem kötelező beregisztrált felhasználónak lennie, ám ha a későbbiekben úgy dönt, hogy beregisztrál az alkalmazásba, akkor az email segítségével össze tudja kapcsolni a rendszer az alkalmazás-felhasználót az esküvő-felhasználóval, így a bejelentkezés után látni fogja az esküvők között a saját esküvői tervét is, amibe bejelentkezve ő is szervezői szerepköri jogokat kap. A létrehozás előtt még az esküvő dátumát kell kiválasztani, majd a Létrehozás gomb segítségével létrejön az esküvői terv, és a felhasználót rögtön be is jelentkezteti a rendszer ebbe a tervbe.  
![](https://github.com/tothpalcsilla/WeddingPlanner_Wiki/blob/main/images/4_NewWedding_fill.png)  

# Szervezői szerepkör   
![](https://github.com/tothpalcsilla/WeddingPlanner_Wiki/blob/main/images/bride.gif)  

Az esküvők között akkor jelenik meg olyan elem, amelyben a szerepünk menyasszony, vagy vőlegény, ha egy szervező (a párunk) felvett minket, mint menyasszony/vőlegény a saját esküvő tervünkbe, vagy pedig mi magunk hoztuk létre ezt a tervet.
## Főoldal és főmenü  
![](https://github.com/tothpalcsilla/WeddingPlanner_Wiki/blob/main/images/organizer/5_Organizer_Main.png)  
Egy esküvői tervbe szervezői szerepkörrel belépve a Főoldalra érkezünk. Itt a terv létrehozásakor beállított fénykép, a pár tagjainak neve, és egy visszaszámláló kapott helyet. A visszaszámláló másodpercre pontosan mutatja, mennyi idő van vissza a kitűzött nap első pillanatáig.
A Főoldalról Android platformon mobilon a hamburger ikonnal hozhatjuk elő a főmenüt, UWP-n és tableten pedig alapból megjelenik a képernyőn.
A menüben megjelenik a profilkép (ezt applikáció-felhasználóként tároljuk, így nem kell minden esküvői tervben külön beállítani a képet, elég egyszer, és akármelyik esküvőbe megváltoztatva azt, az összes tervben érvénybe lép a változás). Ezen kívül a keresztnév, amit a szervező beállított, illetve a szerepünk, azaz, hogy Menyasszony, vagy hogy Vőlegény.
![](https://github.com/tothpalcsilla/WeddingPlanner_Wiki/blob/main/images/organizer/5_Organizer_Main_Profile.png)  
A menüpontok ennél a szerepkörnél a következők:
* Ajándéklista
* Vendéglista
* Feladatlista
* Költségvetés
* Fényképalbum

## Ajándéklista
![](https://github.com/tothpalcsilla/WeddingPlanner_Wiki/blob/main/images/organizer/O1_GiftList_a.png)  
Az ajándéklista felületen találhatók a szervezők által felvett ajándékok. A vendégek ennek segítségével követhetik nyomon, hogy eddig mely kívánt ajándékokat vásárolta már meg valaki, de ezeket a státuszokat csak a vendégek látják. A szervezők elől rejtve marad, mely ajándékokat szerezték már be a vendégek, hogy számukra is legyen valami meglepetés. 
A szervezők számára egy listaelem csak az ajándék képét, nevét és leírását jeleníti meg. Egy listaelemet kiválasztva az Ajándék felültre jutunk, ahol további információk szerepelnek az ajándéktárgyról.
![](https://github.com/tothpalcsilla/WeddingPlanner_Wiki/blob/main/images/organizer/O1_GiftList.png)  
A lista alján lévő gombra kattintva új ajándékot vehetnek fel a szervezők, illetve egy listaelemre kattintva szerkeszthetik annak adatait. A listából ajándékok törlésére is van lehetőség. Az elemen hosszan kattintva érhető el ez a lehetőség.
Mivel az ajándéklistát minden meghívott vendég láthatja, így a szervezőknek érdemes a lista véglegesítése után kezdeni a meghívók küldését, hogy ne legyen probléma egy olyan ajándék adatainak szerkesztéséből, melyet valaki már megvásárolt.

## Ajándék
![](https://github.com/tothpalcsilla/WeddingPlanner_Wiki/blob/main/images/organizer/7_gift.PNG)  
Új ajándék felvételekor a tárgyról képet csatolhatunk, megnevezést adhatunk neki, kitölthetjük melyik boltban árulják, mi a pontos cikkszáma, és egy hosszabb szöveges leírást is adhatunk róla. A mentés gombbal felvesszük az ajándéklistába, ahonnan ezek után kiválasztva még szerkeszthetjük és frissíthetjük az adatait.  
![](https://github.com/tothpalcsilla/WeddingPlanner_Wiki/blob/main/images/organizer/O1_Gift3.png)  

## Vendéglista
Az esküvőre meghívottak listájában a vendégek képpel és keresztnévvel felsorolva szerepelnek. Ezen kívül megjelenítjük a meghívás állapotát és a plusz embereik számát is.
A listaelem pontos felépítése:
* A vendég fényképe, amit ő maga töltött fel a főmenüjében
* A vendég keresztneve, melyet a szervező adott meg a meghívásakor
* A meghívás állapota, mely lehet
> * Még nem kiküldött meghívó: ha a listában nem szerepel ikon ezen a helyen, akkor a vendéget még csak felvették a listába, de nem küldték el neki a meghívót
> * Kiküldött meghívó: A szervező elküldte a meghívást. Ekkor a vendég bejelentkezés után látni fogja a listában ezt az esküvőt is.
> * Válaszra vár: A vendég már belépett az esküvői tervbe, de még nem küldött választ a Részvétel oldalon keresztül.
> * Részt vesz: A vendég a Részvétel oldal segítségével visszaigazolta, hogy részt vesz az eseményen, és megadta a plusz fők számát is.
> * Nem vesz részt: A vendég a Részvétel oldalon azt jelezte vissza, hogy nem vesz részt az eseményen.
* A plusz fők száma   
![](https://github.com/tothpalcsilla/WeddingPlanner_Wiki/blob/main/images/organizer/8_guestlist.PNG)  
A listaelemekre kattintva a Vendég részletes megjelenítése felületre navigálhatunk, illetve a plusz gomb segítségével újabb vendégeket adhatunk hozzá a listához.

## Vendég
Új vendég hozzáadásakor először az email címet célszerű megadni.  
![](https://github.com/tothpalcsilla/WeddingPlanner_Wiki/blob/main/images/organizer/9_guest.PNG)  
Ha ezzel az emaillel van beregisztrált felhasználó a rendszerben, akkor az ő adataival kitöltődnek a név és a kép mezők. Ezen kívül még az ültetésben elfoglalt helyét lehet megadni egy vendégnek, illetve, hogy a menyasszony, vagy a vőlegény vendége.  
![](https://github.com/tothpalcsilla/WeddingPlanner_Wiki/blob/main/images/organizer/10_guest_details.PNG)  
A mentés gombbal a vendég bekerül a vendéglistába, és a meghívót bármikor elküldhetjük neki a Meghívó küldése gombbal.
Amennyiben a meghívót elküldtük a vendégnek, a gomb helyére egy visszaigazolási státuszt jelző ikon kerül, ami megegyezik a vendéglistánál is használt ikonokkal:  
![](https://github.com/tothpalcsilla/WeddingPlanner_Wiki/blob/main/images/organizer/O2_Guest_New3.png)  
![](https://github.com/tothpalcsilla/WeddingPlanner_Wiki/blob/main/images/organizer/11_newguest.PNG)  

## Feladatlista
A feladatlistában egyszerű és összetett feladatok is találhatóak. Az összetett feladat egy összefogó cím, mely alá felvehetjük az adott témakörbe tartozó egyszerű feladatokat.
A feladatok elején egy pipával jelezzük, ha az elkészült, és ilyenkor áthúzzuk a feladat címének szövegét is. A listaelem a pipán kívül a feladat címét és annak típusát szemlélteti.  
![](https://github.com/tothpalcsilla/WeddingPlanner_Wiki/blob/main/images/organizer/12_checklist.PNG)  
A típusok a következők lehetnek:
* Meg kell venni.
* Találkozó megbeszélt időpontban
* Telefonos megbeszélés
* Email egyeztetés  
![](https://github.com/tothpalcsilla/WeddingPlanner_Wiki/blob/main/images/organizer/O3_Checklist.png)

