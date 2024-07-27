**playpage.py** påminner mycket om startpage.py och gameover.py men innehåller mer så låt oss skapa från början. Vi börjar med import
```
import pygame
from pygame.locals import K_UP, K_DOWN, K_RIGHT, K_LEFT
from page import Page, Pages
```

Sen behöver vi ladda ner lite bilder till våran spelmapp. Spara bilderna
![](https://github.com/joseffallman/pygame_wallride/blob/main/src/plan.png)
![](https://github.com/joseffallman/pygame_wallride/blob/main/src/plan_H.png)
![](https://github.com/joseffallman/pygame_wallride/blob/main/src/plan_V.png)

Sen laddar vi in bilderna i spelet
```
player = pygame.image.load("plan.png")
playerH = pygame.image.load("plan_H.png")
playerV = pygame.image.load("plan_V.png")
```

För att underlätta för oss så skapar vi några Konstanter. Detta hade varit snyggare i en enum, men detta duger
```
LEFT = 0
RIGHT = 1
UP = 2
DOWN = 3
```

## PlayPage-klassen
Precis som de två tidigare sidorna ska vi nu skapa en ny klass som ärver av Page klassen.
```
class PlayPage(Page):

    def __init__(self, all_pages, screen, font):
        super().__init__(all_pages, screen, font)
```

Men nu ska vi passa på att spara screen variabeln vi får när vi instantierar PlayPage. Den kommer nämligen behövas alldeles strax i en funktion som vi ska göra som nollställer och återställer värden i spelet, låt oss kala den funktionen för new(). Lägg till i __init__ funktionen, under det vi har
```
        # Spara skärmen i en variabel för att återanvända den senare.
        self.screen = screen
        self.new()
```
Så skapar vi funktionen new()
```
    def new(self):
        # Skapa en ny vägg med skärmens storlekar.
        self.screen_w, self.screen_h = self.screen.get_size()

        # Bestäm var spelaren ska vara i början
        self.player_x = self.screen_w//2
        self.player_y = self.screen_h//2
        
        # Skapa variabeln som håller åt vilket håll spelaren vill röra sig.
        self.keys = [False, False, False, False]
```
Vi bestämmer här att spelaren ska börja i mitten och att inga tangenter eller fingrar ska uppfattas som nedtryckta från början.

<br><br>
Då detta ska köras varje gång spelsidan återställs kan vi inte förlita oss enbart på bas-klassens återställnings-funktion utan vi kompletterar den med ett anrop till våran new()-funktion. Så här
```
    def restore(self):
        super().restore()
        self.new()
```


***
### handle_events() funktionen
Vi fortsätter med att skapa funktionen som ska hantera händelser, allts knapptryckningarna. handle_events() funktionen.
```
    def handle_events(self, events: list[pygame.event.Event], screen: pygame.Surface):
        # Hantera alla tangentryckningar och touch
        for event in events:
            if event.type == pygame.QUIT:
                pygame.quit() 
                exit(0) 
```
Den börjar lika enkelt som den gjort tidigare i startpage och gameover klasserna. Men nu ska vi känna av om några piltangenter tryckts ned på tangentbordet.
```
            if event.type == pygame.KEYDOWN:
                if event.key==K_UP:
                    self.keys[UP]=True
                elif event.key==K_LEFT:
                    self.keys[LEFT]=True
                elif event.key==K_DOWN:
                    self.keys[DOWN]=True
                elif event.key==K_RIGHT:
                    self.keys[RIGHT]=True
```
Om det är någon av dessa tangenter som är nedtryckta så kommer motsvarande plats i våran lista att bli "True", alltså sann. Men vi måste även känna av när tangenterna släpps upp
```
            if event.type == pygame.KEYUP:
                if event.key==K_UP:
                    self.keys[UP]=False
                elif event.key==K_LEFT:
                    self.keys[LEFT]=False
                elif event.key==K_DOWN:
                    self.keys[DOWN]=False
                elif event.key==K_RIGHT:
                    self.keys[RIGHT]=False
```
Och då återställer vi våran lista på motsvarande plats.
<br><br>
Lite klurigare blir det med touch skärmar och känna av fingertryckningar.
```
            # Om ett finger trycks ned på touchskärmen.
            if event.type == pygame.FINGERDOWN:
                # Kontrollera vart fingret trycks ned.
                finger_x = event.x * screen.get_width()
                finger_y = event.y * screen.get_height()

                # Om fingret är till vänster eller höger om spelaren.
                if finger_x < self.player_x:
                    self.keys[LEFT] = True
                else:
                    self.keys[RIGHT] = True

                # Om fingret är ovanför eller under spelaren.
                if finger_y < self.player_y:
                    self.keys[UP] = True
                else:
                    self.keys[DOWN] = True
```
Om fingret trycks ned måste vi kolla vart det trycks och jämföra med vart spelaren befinner sig och därefter uppdatera våran lista om spelaren ska åka till vänster eller höger, uppåt eller nedåt.
Lättare blir det när fingret släpps för då återställer vi listan
```
            # Om fingret lyfts upp från touchskärmen.
            if event.type == pygame.FINGERUP:
                self.keys[RIGHT] = False
                self.keys[LEFT] = False
                self.keys[UP] = False
                self.keys[DOWN] = False
```


***
### update() funktionen
Även om tryckningarna nu är hanterade måste vi uppdatera spelarens position på skärmen.
Nu ska vi skapa en update() funktion. Här uppdaterar vi spelarens rörelser.
```
    def update(self):
        # Uppdatera spelarens position
        if self.keys[UP]:
            if self.player_y > 0:
                self.player_y -= 10
        elif self.keys[DOWN]:
            if self.player_y < self.screen_h-64: 
                self.player_y += 10

        if self.keys[LEFT]: 
            if self.player_x > 0:
                self.player_x -= 10
        elif self.keys[RIGHT]:
            if self.player_x < self.screen_w-64:
                self.player_x += 10
```
Det är ju inte något konstigt. Räknar vi minus på spelarens position så åker vi uppåt eller åt vänster och räknar vi plus så åker vi ner eller till höger.


***
### render() funktionen
Det vi har kvar i PlayPage klassen är render() funktionen som ritar ut sakerna. Vi börjar med att skapa render() funktionen och fylla utan med vit bakgrund.
```
    def render(self, screen: pygame.Surface):
        # Rita ut en vit spelplan
        screen.fill((255,255,255))
```
Sen behöver vi veta vilken bild vi ska använda för spelaren. Alltså om den ska svänga vänster eller högra, annars flyger den ju rakt.
```
        # Bestäm vilken bild som ska synas för spelaren
        if self.keys[LEFT]:
            playerImage = playerV
        elif self.keys[RIGHT]:
            playerImage = playerH
        else:
            playerImage = player
```
Sen placerar vi ut denna bild på skärmytan på spelarens nya position.
```
        # Skapa spelarbilden på spelarens position.
        player_rect = screen.blit(playerImage, (self.player_x, self.player_y))
```

***
### Mot provkörning
Nu är det dags att för ytterligare en [provkörning](09-‐-Provkörning-2)


