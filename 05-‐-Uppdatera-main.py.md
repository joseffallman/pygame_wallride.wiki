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
Nu ska vi även uppdatera lite i våran spel loop.
