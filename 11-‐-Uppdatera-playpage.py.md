I **playpage.py** ska vi nu uppdatera lite för att kunna använda våran vägg. Vi börjar med att importera den
```
from wall import Wall
```

### new() funktionen
I new() funktionen ska vi skapa ett vägg instans och spara den. Lägg till följande rad
```
        self.wall = Wall(self.screen_w, self.screen_h)
```

### update() funktionen
Längst upp i update-funktionen ska vi även uppdatera väggen. Så efter `def update(self):` lägg till
```
        # Uppdatera väggen.
        self.wall.update()
```

### render() funktionen
Våran render() funktion ska vi nu förlänga med att rita ut väggen på skärmen, så längst ner i render() funktionen lägg till
```
        # Lägg till väggen på skärmen.
        self.wall.render(screen)
```
Det är även här vi kollar om väggen krockar med spelaren då vi enkelt har tillgång till spelarens rektangel.
```
        # Kontrollera om väggen krockar med spelaren.
        if self.wall.collide(player_rect):
            # Gå till GameOver sidan och spara antal avklarade väggar.
            self.next_page = self.all_pages[Pages.GameOver]
            self.next_page.walls_completed = self.wall.walls_completed
```
Och om vi krockar ska vi ju byta sida i spelet och gå till game over skärmen och den passar vi på att uppdatera med hur många väggar det var som vi klarade av.
<br><br>
Vill vi så kan vi även lägga till en text eller siffra på spelskärmen som säger hur många väggar vi har klarat.
```
        # Skriv ut antal avklarade väggar.
        textsurface = self.myfont.render(str(self.wall.walls_completed), False, (0, 0, 0))
        screen.blit(textsurface,(10, 0))
```



***
## Färdig
Spelet är nu [klart.](12-‐-Allt-klart...)