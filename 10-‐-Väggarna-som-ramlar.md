### wall.py
I wall.py behöver vi bara importera två saker, pygame och randint från random biblioteket
```
import pygame
from random import randint
```

Precis som i playpage.py kommer vi använda lite bilder, så spara ned ![](https://github.com/joseffallman/pygame_wallride/blob/main/src/wall.png)
Och ladda in bilden i spelet.
```
wall = pygame.image.load("wall.png")
```

## Wall() klassen
Skapa klassen som ska hantera väggen och hålla reda på
*  Hur den ska röra sig, 
*  Vart den är,
*  Vilken hastighet den har,
*  Hur många väggar som är avklarade,
*  Vart hålet ska ritas upp
```
class Wall():
    def __init__(self, display_w: int, display_h: int):
```
I init() funktionen behöver vi spara skärmens bredd och höjd, vi bestämmer också hur stort hål det ska vara.
```
        self.display_w = display_w
        self.display_h = display_h
        self.gap_width = 2  # Gånger bildens bredd

        self.clear()
```
Vi anropar även funktionen clear() så låt oss skapa den.
### clear() funktionen
```
    def clear(self):
        """Nollställer position och hastighet och antal klarade."""
        self.img_width, img_height = wall.get_size()
        self.y_start = -img_height - 1
        self.y = self.y_start
        self.speed = 2
        self.walls_completed = 0
        self.random_gap()
```
Här sparar vi hur bred våran vägg bild är, och att den ska börja med ett negativt värde av bildens höjd minus ett för att hamna helt ovanför skärmen. Vi sätter att nuvarande position, self.y, är samma som start och att hastigheten, self.speed, är 2pixlar per uppdatering. Vi nollställer antal avklarade väggar och anropar ytterligare en ny funktion, random_gap() så låt oss skapa den.

### random_gap() funktionen
Random_gap ska bara bestämma vart hålet ska börja, dvs hur många vägg-bilder ska vi rita ut innan det ska komma ett hål.
```
    def random_gap(self):
        """Uppdaterar vart hålet i väggen ska vara."""
        self.gap = randint(0, self.display_w // self.img_width - self.gap_width)
```

### update() funktionen
Update klassen ska köras för varje uppdatering av skärmen. Här Flyttar vi väggens y-position lika många steg som hastigheten är nu, self.speed. Och om vi hamnar utanför bilden så anser vi att det är en avklarad vägg och återställer y-positionen samt ökar hastigheten.
```
    def update(self):
        """Uppdaterar positionen på väggen."""
        self.y += self.speed
        if self.y > self.display_h:
            self.y = self.y_start
            self.random_gap()
            self.speed += 1
            self.walls_completed += 1
```

### render() funktionen

Funktionen render() ritar ut antal vägg bilder så att hela skärmens bredd täcks av dem, men gör ett uppehåll där hålet ska vara. Alla väggbilder sparas i self.walls listan för att senare kunna använda pygames funktion att upptäcka om rektanglar krockar.
```
    def render(self, screen: pygame.Surface):
        """Rita ut väggbilden om dess position är lägre eller högre än hålet."""
        self.walls = []
        for i in range(0, self.display_w//self.img_width+1):
            if i < self.gap or i >= self.gap + self.gap_width:
                self.walls.append(screen.blit(wall, (i*self.img_width, self.y)))
```

### collide() funktionen
Denna funktion kontrollerar bara om några rektanglar krockar vid varandra och jämför spelarens bild-rektangel med dem som vi sparat för väggen.
```
    def collide(self, player_rect: pygame.Rect):
        """Kontrollera om spelaren krockar med väggen."""
        if player_rect.collidelist(self.walls) >= 0:
            return True
        return False
```
Och returnerar sant om de krockar eller falskt om de är tillräckligt långt ifrån varandra.


***

### Uppdatera spel sidan
Nu är det dags att [uppdatera spelsidan](11-‐-Uppdatera-playpage.py) så vi kan dra nytta av våran vägg klass.