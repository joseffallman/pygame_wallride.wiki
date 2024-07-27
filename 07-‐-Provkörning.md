Innan vi kan prova något måste vi ändra i **startpage.py**

Allra längst ner i filen lägger vi till
```
            # Om tangen trycks ner och den tangenten är 'retur' eller om fingret lyfts upp från skärmen.
            if (event.type == pygame.KEYDOWN and event.key==K_RETURN) or event.type == pygame.FINGERUP:
                # Starta spelet
                self.next_page = self.all_pages[Pages.GameOver]
```

Detta för att om vi trycker på retur eller lyfter upp fingret från skärmen ska komma vidare till nästa skärm.

***
Och vi behöver även ändra i **main.py**

Under raden, `from startpage import StartPage` lägger vi till
```
from gameover import GameOver
```
och så skapar vi en ny instans av den som vi sparar i våran ordlista, dictionary. Under raden `all_pages[Pages.Start] = StartPage(all_pages, screen, myfont)` lägger vi till
```
all_pages[Pages.GameOver] = GameOver(all_pages, screen, myfont)
```

***
Spara allt och testa nu att köra main.py filen. Du borde nu kunna växla mellan två olika sidor genom att trycka enter eller trycka på skärmen. Kanske inte det bästa spel som finns, än så länge, men roligt att ha gjort något skälv. **NU** skapar vi spelsidan och skapar själva spelet. Som du säkert listat ut så är det dags att skapa en ny fil som heter [playpage.py](08-‐-Nu-börjar-spelandet...)