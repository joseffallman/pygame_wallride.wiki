# startpage.py
I startpage.py importerar vi som vanligt de bibliotek vi ska använda.

```
import pygame
from pygame.locals import K_RETURN
from page import Page, Pages
```
Lägg märke till att vi nu, bland annat, importerar klassen "Page" som vi precis har skapat i page.py

<br><br>
Och sen skapar vi en ny sida genom att skapa en ny klass som "ärver" egenskaper och funktioner ifrån våran Page klass.
```
class StartPage(Page):

    def __init__(self, all_pages, screen, font):
        super().__init__(all_pages, screen, font)
```
Nu har vi en ny klass som ärver ifrån Page och när vi initierar så hänvisar vi vidare till __init__ funktionen i Page klassen.

<br><br>
Eftersom vi i Page-klassen satte funktionerna render() och hangle_events() som abstrakta så måste vi skapa de funktionerna här med riktigt innehåll.
```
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

Vi kan nu uppdatera [main.py](05-‐-Uppdatera-main.py) för att använda våran sida.