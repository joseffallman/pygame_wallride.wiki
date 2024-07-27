Filen gameover.py påminner väldigt mycket om startpage.py
Vi skulle kunna börja med att kopiera allt ifrån startpage.py och sen ändra. Så här såg ju våran startpage.py ut:
```
import pygame
from pygame.locals import K_RETURN
from page import Page, Pages


class StartPage(Page):
    def __init__(self, all_pages, screen, font):
        super().__init__(all_pages, screen, font)

    def render(self, screen: pygame.Surface):
        # Rita ut en vit spelplan
        screen.fill((255,255,255))

        # Hämta storleken på skärmen för att senare räkna ut mitten
        screen_w, screen_h = screen.get_size()

        # Bestäm vilken text som ska skrivas.
        text = "Press enter to start"

        # Räkna ut hur stor texten kommer bli
        text_w, text_h = self.myfont.size(text)

        # Skapa en bild med texten
        textsurface = self.myfont.render(text, False, (0, 0, 0))

        # Placera text-bilden på sidan
        screen.blit(textsurface,(screen_w//2-text_w/2, screen_h//2))

    def handle_events(self, events: list[pygame.event.Event], screen: pygame.Surface):
        # Hantera alla tangentryckningar och touch
        for event in events:
            if event.type == pygame.QUIT: 
                pygame.quit()
                exit(0)

```

***
Kopiera in detta i gameover.py och döp om denna klass från startpage till GameOver så ändra raden `class StartPage(Page):` till `class GameOver(Page):`
Vi ska också lägga till en variabel i klassen som vi senare ska kunna uppdatera till hur många väggar vi lyckades ta oss igenom.<br>
Så i __init__ metoden under raden `        super().__init__(all_pages, screen, font)`
lägger vi till
```
        self.walls_completed: int = 0
```

### render() metoden
I render() metoden ska vi också ändra. Texten ska vara "Game Over" istället för "Press enter to start".
Men här vill vi ju även skriva ut hur många väggar det var som man klarade. Därför lägger vi till en andra textrad under 
```
        text = "Game over"
        text2 = f"You completed {self.walls_completed} walls."
```

Denna andra textrad, text2, behöver vi räkna hur många pixlar den ska vara, och sen skapa en bild av texten och sedan placera texten på skärmen
```
        text2_w, text2_h = self.myfont.size(text2)
        textsurface2 = self.myfont.render(text2, False, (0,0,0))
        screen.blit(textsurface2, (screen_w//2-text2_w/2, screen_h//2+text_h))
```
Uträkningen för vart på skärmen vi ska placera texten kanske ser lite invecklad ut men är ganska enkel. Vi delar skärmens bredd på två för att få mitten och tar halva textens bredd. Sen räknar vi ut mitten av höjden, men eftersom där redan står "Game Over" så plussar vi på höjden från första texten för att komma ner under den.
> _Skärmens koordinater räknas från övre vänstra hörnet, och ökar neråt och åt höger._


***
### handle_events() metoden
I handle_events() metoden ska vi nu lägga till så man kommer tillbaka till Startskärmen om enter knappen trycks ned eller om fingret lyfts upp efter att ha tryckt på skärmen.
Allra sist i gameover.py lägger vi till
```
            # Om tangen trycks ner och den tangenten är 'retur' eller om fingret lyfts upp från skärmen.
            if (event.type == pygame.KEYDOWN and event.key == K_RETURN) or event.type == pygame.FINGERUP:
                # Gå tillbaka till startskärmen
                self.next_page = self.all_pages[Pages.Start]
```

Låt oss nu göra lite små ändringar för att kunna [testa.](07-‐-Provkörning)