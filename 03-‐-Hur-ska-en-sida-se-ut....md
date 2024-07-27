# page.py
Här bestämmer vi hur spelets olika sidor ska fungera. Detta kommer bli grunden för varje sida.

Men först ska vi importera de bibliotek som vi ska använda.
```
from abc import ABC, abstractmethod
import pygame
from enum import Enum
```
<br><br>
Sen för att det ska bli enklare och tydligare i våran kod, så att vi slipper komma ihåg olika siffror, så skapar vi en enum.
```
# Bara för att förenkla vilka olika sidor vi vill använda
class Pages(Enum):
    Start = 1
    Play = 2
    GameOver = 3
```
Varje siffra motsvarar ett ord och vi kan senare använda orden i koden för att enklare veta vad som menas.
<br><br>
## Objektorienterad Programmering
Vi kommer nu använda objektorienterad programmering. Dvs att vi skapar klasser eller objekt som innehåller attribut och metoder (funktioner) som hör ihop. Olika klasser kan sen ärva attribut och metoder från sina föräldrar. I vårat spel kommer en sida att vara en klass och vi kommer börja med att göra  en överklass, lite som en förälder till de sidor vi senare ska skapa. Denna överklass eller förälder bestämmer vilka metoder och attribut som måste finnas och hjälper oss med sån kod som ska kunna köras på alla sidor.
Vill man läsa mer går det att läsa på [wikipedia](https://sv.wikipedia.org/wiki/Objektorienterad_programmering)

## Page()
Låt oss nu skapa våran klass som bestämmer vad en sida ska göra och kunna göra.
```
# Definiera vad en sida ska innehålla för funktioner.
class Page(ABC):
    """Abstract class to define a page."""

    def __init__(self, all_pages: dict, screen: pygame.Surface, font: pygame.font.Font):
        self.next_page: Page = self
        self.all_pages = all_pages
        self.myfont = font

    def restore(self):
        self.next_page = self

    def update(self):
        """Update or make changes to the screen. """

    @abstractmethod
    def render(self, screen: pygame.Surface):
        """Render the layout of the screen."""
        raise NotImplementedError

    @abstractmethod
    def handle_events(self, events: list[pygame.event.Event], screen: pygame.Surface):
        """Handle all events on this screen."""
        raise NotImplementedError
```

Som du ser så är metoderna render och hangle_events abstrakta och innehåller ingen egen kod. Detta är för att vi bara ser stommen här. Själva sidan kommer vi skapa nu, i en ny fil som heter [startpage.py](04-‐-Våran-första-riktiga-sida!)


