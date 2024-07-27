### startpage.py
Vi kan nu testa spelet igen och se hur det fungerar, men först måste vi ändra i **startpage.py**

Längst ner i filen säger vi ju att man ska komma till nästa sida, men vi har angett `[Pages.GameOver]` och den raden ska vi nu ändra till
```
                self.next_page = self.all_pages[Pages.Play]
```

***
### main.py
Och vi måste även ändra  i **main.py**
Mellan raderna import StartPage och import Gameover ska vi lägga till
```
from playpage import PlayPage
```
Och mellan raderna `all_pages[Pages.Start]` och `all_pages[Pages.GameOver]` lägger vi till
```
all_pages[Pages.Play] = PlayPage(all_pages, screen, myfont)
```

***
### Kör spelet!
När vi nu provkör så kommer vi först till startsidan, kan klicka oss vidare till spelsidan och flyga runt med vårat flygplan. Men vi kan aldrig dö, och vi kommer därför aldrig till GameOver sidan. Låt oss fixa genom att skapa väggen som ska ramla ner, skapa en ny fil som heter [wall.py](10-‐-Väggarna-som-ramlar)