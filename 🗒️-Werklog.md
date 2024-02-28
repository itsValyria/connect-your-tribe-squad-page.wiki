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

# 📅 16-02-2023 | Kill your darlings (V2)

Vandaag moesten we met zijn allen een design kiezen om deze allemaal na te maken. We hebben het design van Wing gekozen. 

Onderstaand het nieuwe design. Dit moet ik de komende week dus gaan maken.

<img width="1205" alt="image" src="https://github.com/itsValyria/connect-your-tribe-squad-page/assets/76444716/3bf1840b-87b3-4ebf-a738-1cf1ef491bdc">

# 📅 19-02-2023 | Eindresultaat V2

Dit is het eindresultaat van bouwen V2:
<img width="1597" alt="image" src="https://github.com/itsValyria/connect-your-tribe-squad-page/assets/76444716/5cd0d325-b9fa-4c64-8c73-1b7cc0b9cd97">

# 📅 26-02-2023 | Interaction/Chatbox Design

Vandaag hebben we een opdracht gekregen om een interactie te maken met User Generated Content, in dit geval een soort form/chatbox. Dit is het plan wat we ervoor hebben gemaakt:

![MicrosoftTeams-image (1)](https://github.com/itsValyria/connect-your-tribe-squad-page/assets/76444716/7f8dbeae-4b46-4454-b0d9-66b9e5759f3c)

# 📅 28-02-2024 | Render.com

Vandaag heb ik mijn website live gezet met behulp van [render.com](https://render.com). 

De site is nu te bekijken via [deze](https://connect-your-tribe-squad-page-tsoz.onrender.com/) link! :)

<img width="1054" alt="image" src="https://github.com/itsValyria/connect-your-tribe-squad-page/assets/76444716/8dc8dba8-4be2-4fe8-b0c8-1052c84db993">

# 📅 28-02-2024 | Wrap-up 
Vandaag hebben we overlegd met ons groepje, en we hebben de site van Tom gekozen om live te zetten. 

# 📅 28-02-2024 | Detailpagina per persoon

Ik heb vandaag een detailpagina aangemaakt per persoon, dit heb ik gedaan met de volgende code:

```html
            <h3 class="main__card--subtitle">About me</h3>
            <a class="main__card--link" href="/person/<%= person.id %>">Click here!</a>
```

Op deze pagina komt hun foto, naam en biografie. Ook komt het gastenboek op deze pagina.

# 📅 28-02-2024 | Gastenboek en posting

Ik heb nu met behulp van Tom code toegevoegd om een formulier te maken wat als gastenboek dient. In dit formulier kan je een berichtje achterlaten voor iemand. Het is nog niet gekoppeld aan de API. Het formulier ziet er als volgst uit:

```html
		<form method="post" action="/person/<%= person.id %>">
		    <label>
		      Laat een berichtje achter!
		      <textarea required name="textbox"></textarea>
		    </label>
		  <button type="submit">Verstuur</button>
		</form>

		<section class="person__messages">
		  <h3>Berichtenbord</h3>
		  <ul>
		      <% messages.forEach(message => { %>
		      <li><%= message %></li> 
		    <% }) %>
		  </ul>
		</section>
```

# 📅 28-02-2024 | Styling detail pagina

Inmiddels heb ik de website helemaal af. Ik heb het niet voor elkaar kunnen krijgen om de data naar de API te spelen, maar dat is niet erg zei Koop. Dit is het eindresultaat.

![image](https://github.com/itsValyria/connect-your-tribe-squad-page/assets/76444716/a5972861-1679-448a-9fe0-4e630aea416e)
