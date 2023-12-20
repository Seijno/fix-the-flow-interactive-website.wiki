# Bouwen
hier is het proces te zien van de ontwikkeling van de site.

## HTML structuur
Bij dit project maak ik veel gebruik van vaste div namen zoals, "main", "nav" en "footer" hier een voorbeeld:

``` HTML
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Eventplaats</title>
    <link rel="stylesheet" href="./styles/styles.css">
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Gabarito&family=Roboto+Slab:wght@300&family=Roboto:wght@300&display=swap" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css2?family=Gabarito&family=Roboto+Slab:wght@300&family=Roboto:wght@300&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:opsz,wght,FILL,GRAD@20..48,100..700,0..1,-50..200" />
    <script src="./js.js" defer></script>
</head>
<body id="grid">
    <header>
        <div class="menu">
            <ul class="navmenu">
                <a href="index.html" class="menu-item">home</a>
                <a href="moreabt.html" class="menu-item">over ons</a>
                <a href="add.html" class="menu-item">toevoegen</a>
                <a href="contact.html" class="menu-item">contact</a>
            </ul>
        </div>
    </header>
    <main>
        <h1>over ons</h1>
        <p class="about-us">"Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque laudantium, totam rem aperiam, eaque ipsa quae ab illo inventore veritatis et quasi architecto beatae vitae dicta sunt explicabo. Nemo enim ipsam voluptatem quia voluptas sit aspernatur aut odit aut fugit, sed quia consequuntur magni dolores eos qui ratione voluptatem sequi nesciunt. Neque porro quisquam est, qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur? Quis autem vel eum iure reprehenderit qui in ea voluptate velit esse quam nihil molestiae consequatur, vel illum qui dolorem eum fugiat quo voluptas nulla pariatur?"</p>
    </main>
    <footer>
        <b>All rights deserved 2023</b>
        <p><a href="#">privacy</a> & <a href="#">policy</a></p>
    </footer>
    
</body>
</html>
```
## CSS structuur
Voor css maak ik veel gebruik van vaste componenten:
``` CSS
*{
  /* kleur tekst */
  --main-color: #000;
  --secondary-color: #fff;

  /* achtergrond kleuren */
  --footer-header-nav-color: #c2edce;
  --main-bg-color: #f6f6f2;
  --button-hover: #388087;

  /* linkjes */
  --decoratie-uit: none;
  --decoratie-line: underline;

  /* positions */
  --margin-centered: 0 auto;
  --text-center: center;
}
```
## JS Functies
Ik gebruik weinig js, enige waar ik het voor gebruik is voor het filter systeem en het like systeem:

### Filter systeem
``` JS
document.getElementById("openMenu").addEventListener("click", openMenu);
document.getElementById("closeMenu").addEventListener("click", closeMenu);

function openMenu() {
document.getElementById("sideMenu").style.width = "50vw";
}

function closeMenu() {
document.getElementById("sideMenu").style.width = "0";}
```
Dit zorgt ervoor dat de side-menu uitklapt zodra je op de filter knop drukt, ook vouwt het terug zodra je op de close button (kruisje) drukt.
Om deze functie te maken heb ik [W3 schools](https://www.w3schools.com/howto/howto_js_sidenav.asp) en algemene google forms bekeken om inspiratie te doen. Daarnaast heb ik feedback gekregen over de JS van de tweede jaars en had ik geen opmerkingen gekregen. (goede feedback dus)

### Like systeem

``` JS
//like systeem
const change = document.querySelector('#likebtn');
change.addEventListener('click', likeChange);
function likeChange() {
  change.classList.toggle('changeBtn');
}
```
Dit zorgt ervoor dat zodra je op de like knop drukt het de kleur gaat aanpassen van grijs (default) naar rood. Dit heb ik geleerd door de lessen op school te volgen en te oefenen.