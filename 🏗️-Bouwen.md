# 📅 13-02-2024 | Bouwen en filteren API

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

# 📅 19-02-2024 | Eindresultaat V2

Voor V2 heb ik gebruik gemaakt van de techniek herboven, enkel heb ik een border toegevoegd waardoor het lijkt op een polaroid.

Dit is het eindresultaat van bouwen V2:
<img width="1597" alt="image" src="https://github.com/itsValyria/connect-your-tribe-squad-page/assets/76444716/5cd0d325-b9fa-4c64-8c73-1b7cc0b9cd97">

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