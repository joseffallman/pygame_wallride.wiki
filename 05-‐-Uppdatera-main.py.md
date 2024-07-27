Nu har vi ju skapat ganska mycket kod men än så länge inte kunnat testa så mycket. Eller i alla fall så har det inte synts så mycket när vi testat. Det ska vi ändra på nu. Öppna upp main.py igen och lägg till under `import pygame`
```
from page import Page, Pages
from startpage import StartPage
```
Nu kan vi använda oss av våran bas-klass, stommen till hur varje sida ska se ut, alltså Page-klassen. Vi kan använda Pages där vi förenklat vilka sidor vi kommer att använda och vi kan använda StartPage som är våran första sida med innehåll.

Nu ska vi skapa en ordbok (dictionary) som innehåller de instanser av sidorna vi ska använda. Under raden `clock = pygame.time.Clock()` lägg till detta för att skapa en ny ordbok och sen lägga till en instans av startsidan på platsen ett i ordboken. 
```
all_pages = {}
all_pages[1] = StartPage(all_pages, screen, myfont)
```
För att lättare komma ihåg vad som finns vart i ordboken så ändrar vi `all_pages[1]` till att använda den enum vi skapade förut. Så det blir
```
all_pages[Pages.Start] = StartPage(all_pages, screen, myfont)
```

<br><br>
Vi vill nu veta vilken sida vi ska visa i vårat spel så därför skapar vi en variabel som innehåller nuvarande sida
```
current_page: Page = all_pages[Pages.Start]
```

***
Nu ska vi även uppdatera lite i våran spel loop. Överst i spel loopen hämtar vi alla event som har hänt sen sist. Här sparar pygame t.ex. knapptryckningar eller touch på pekskärmen.
Så loopen börjar såhär
```
while 1:
    event_list = pygame.event.get()
```
Att nu hantera händelser som knapptryckningar är nu väldigt enkelt, bara låta nuvarande sida ta hand om det, vi har ju funktionen handle_events()
Så lägg till
```
    # Hantera knapptryckningar.
    current_page.handle_events(event_list, screen)
```
Vi vill att sidan ska uppdateras och ritas ut och placeras på våran skärm.
```
    # Uppdatera vad som ska synas.
    current_page.update()

    # Rita upp allt igen.
    current_page.render(screen)

    # Placera den uppskalade ritytan på skärmen.
    display.blit(screen,(0,0))
```

Innan vi är färdiga med loopen så vill vi kunna byta sida. Det är också enkelt eftersom vi har definierat i våran Page-klass att vi ska ha en variabel som innehåller vilken nästa sida ska vara. Och om den sidan inte är samma som den sida vi är på så ska vi byta till nästa gång loopen körs. Detta gör vi med koden
```
    # Gå till nästa sida.
    if current_page is not current_page.next_page:
        new_page = current_page.next_page
        current_page.restore()
        current_page = new_page
```

Nu går det att testa att köra spelet. Tyvärr har vi ju inte skapat själva spel-sidan eller gameover sidan så inget roligt händer förutom att startsidans text visas på vit bakgrund.
Så vi behöver skapa fler sidor, låt oss börja med att skapa en ny fil som får heta [gameover.py](06-‐-Dags-för-game-over-sidan)