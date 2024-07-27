# Hej
Att skapa ett spel som fungerar både på datorn och på mobilen är inte så svårt som det först kan verka. Allt går förhållandevis smidigt med python och det färdiga biblioteket pygame. Följ denna guide så skapar vi ett enkelt flyga spel där man ska flyga genom "väggar" som ramlar ner uppifrån.
För att hänga med i datorn behöver du ha python installerat och något att skriva textfiler med, tex Notepad eller [Notepad++](https://notepad-plus-plus.org/), även om jag rekommenderar ett IDE, tex [Visual Studio Code](https://code.visualstudio.com/).
I telefonen går det att använda [Pydroid 3](https://play.google.com/store/apps/details?id=ru.iiec.pydroid3&pcampaignid=web_share)

##  main.py
Innan vi kastar oss över koden så börja med att skapa en ny map till projektet och i den mappen ska vi skapa filen main.py
Filen main.py är den filen som är själva spelet, det är denna fil vi ska starta när vi vill köra och testa spelet.

Börja med att lägga till:
```
import pygame
```
Denna rad importerar pygame biblioteket som behövs. (Om inte pygame är installerat kan det behöva göras med `pip install pygame`)

Sen behöver vi köra igång pygame och även pygame.font då vi ska använda oss av olika texter i spelet.
```
pygame.init()
pygame.font.init()
myfont = pygame.font.SysFont('Comic Sans MS', 60)
```

Vi behöver vidare räkna ut skärmens storlek och hur många pixlar vi vill använda och skala upp pixelstorleken så hela skärmen täcks.
```
# Räkna ut skärmens storlek.
info = pygame.display.Info()
windoWidth, windowHeight = info.current_w,info.current_h
display = pygame.display.set_mode(size=(windoWidth, windowHeight))

# Skapa en ny rityta i önskad storlek som skalas upp till att passa skärmen.
width, height = 64*10, 64*8
screen = pygame.transform.scale(pygame.Surface((width, height)), (windoWidth, windowHeight))
```

Vi behöver bestämma hur snabbt spelet ska uppdatera skärmen, dvs hur många FPS (Frames per second) eller bilder i sekunden det ska vara.
```
# Bestäm hur snabbt skärmen ska uppdateras, hur många "bilder i sekunden" ska visas på skärmen.
frame = 50
clock = pygame.time.Clock()
```


Nu är grunden förbered och vi kan starta vårat spel med en spel loop.
```
while 1:
    # Uppdatera skärmen.
    pygame.display.flip()

    # Vänta tills det är dags att uppdatera skärmen igen så vi håller önskad antal "bilder i sekunden".
    clock.tick(frame)
```

Även om spelet nu fungerar så händer det ju inget roligt, INGET SYNS! Men det ska vi strax börja skapa. Först behöver vi veta att spelet ska ha tre olika sidor, en start sida, en sida där man spelar och en sida som säger att spelet är slut och hur många väggar man klarade flyga igenom.
Därför behöver vi skapa en ny fil som heter page.py
