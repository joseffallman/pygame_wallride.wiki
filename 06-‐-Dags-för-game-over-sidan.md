Filen gameover.py påminner väldigt mycket om startpage.py
Vi skulle kunna böra med att kopiera allt ifrån startpage.py och sen ändra. Så här såg ju våran startpage.py ut:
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
Nu döpa om denna klass från startpage till GameOver så ändra raden `class StartPage(Page):` till `class GameOver(Page):`
Vi ska också lägga till en variabel i klassen som vi senare ska kunna uppdatera till hur många väggar vi lyckades ta oss igenom. Så i __init__ funktionen under raden `        super().__init__(all_pages, screen, font)`
lägger vi till
```
        self.walls_completed: int = 0
```

I render funktionen ska vi också ändra. Texten ska vara "Game Over" istället för "Press enter to start".
Men här vill vi ju även skriva ut hur många väggar det var som man klarade. Därför lägger vi till en andra textrad under 
```
        text = "Game over"
        text2 = f"You did {self.walls_completed} walls."
```
