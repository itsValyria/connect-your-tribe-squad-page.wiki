# 📅 12-02-2023 | Team Canvas

Vandaag zijn we ingedeeld in groepjes. Ik zit in een groepje met Jasper, Tom en Wing. We hebben samen een team canvas ingevuld. Jasper was afwezig, dus zijn dingen hebben we niet kunnen invullen. 

![IMG_1024](https://github.com/itsValyria/connect-your-tribe-squad-page/assets/76444716/f6692b35-cd10-4c45-8b44-3c6e06309561)

# 📅 12-02-2023 | Schetsen

In de les gingen we schetsen, ik heb 6 ideeën geschetst en weet nog niet echt welke ik uit ga werken.

![IMG_3695](https://github.com/itsValyria/connect-your-tribe-squad-page/assets/76444716/740b4423-7e91-4ab4-aa01-817b49974705)

# 📅 13-02-2023 | Bouwen en filteren API

Inmiddels heb ik besloten om dezelfde flip cards voor iedereen te maken die ik ook voor mijn [visitekaartje](https://eefhaller.com/) heb gebruikt. Ik heb ook besloten om alleen mensen van mijn klas, dus mensen met squad ID ```3``` te laten zien op mijn squadpage. Dat heb ik gedaan door de volgende if statement toe te voegen:

### Hoe deze code werkt, is eigenlijk dat hij zegt:
* Van elke persons maken we één person, en for each person BUT only if person squad id is 3 >> Voer code erna uit.

```html
    <% persons.forEach(person => {
      if(person.squad_id == 3) {%>
```

Ik heb verder tot nu toe de voornaam, tussenvoegsel en achternaam geïmporteerd, as well as de nickname van iedereen. Dat maakt de voorkant van de flip card. Op de achtergrond staat hun avatar.

Omdat sommige mensen een ongeldige avatar hadden, heb ik een ```onerror``` toegevoegd met een placeholder image. Ook voor mensen die geen image hebben heb ik een placeholder toegevoegd.

### Hoe deze code werkt, is eigenlijk dat hij zegt:
* If person avatar is empty, replace with assets/placeholder.jpg
* If person avatar gives error, replace with assets/placehoder.jpg

```html
            <img class="main__card--background" src="<%= (person.avatar == '') ? 'assets/placeholder.jpg' : person.avatar %>" onerror="this.src='assets/placeholder.jpg'">
            <h1 class="main__card--name"><%= person.name %> <%= person.prefix %> <%= person.surname %></h1>
            <h2 class="main__card--nickname"><%= person.nickname %></h2>
```