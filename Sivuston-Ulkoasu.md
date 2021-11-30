# Miten?

Loimme sivuston ulkoasun käyttäen HTML:ää, Bootstrappia sekä puhdasta CSS:ää jos Bootstrapillä ei pystynyt _(tai emme ainakaan löytäneet ratkaisua)_ jotain tekemään.

***

## 1. Sivuston Taustakuva, Fontti, Jne.

```CSS
body {
    font-family: "Poppins", sans-serif; /* Projektissa käytettävä fontti */
    font-weight: 300; /* Fontin lihavuus bodyn sisällä */
    min-width: 360px; /* Ruudun minimi leveys ruudun koota muuttaessa. BODY AINA VÄHINTÄÄN 360px */
    background: linear-gradient(0deg, rgba(255, 255, 239, 0.9), rgba(255, 255, 239, 0.90)), url('pics/patterni-konfeti.png'); /* Taustakuva sekä sen taustaväri */
}
```
***

## 2. Navbar Tietokoneella

![Kokkikamu Navbar](https://github.com/SergeiVasilyev/Cookbook/blob/main/documenti%20kuva/Navbar.png)

## 3. Navbar Mobiililaitteella

Navbar Avattuna  |  Ja Suljettuna
:-------------------------:|:-------------------------:
![navbar mobiililaitteella](https://github.com/SergeiVasilyev/Cookbook/blob/main/documenti%20kuva/hampurilainen%20icon%20ja%20menu.png)  |  ![navbar mobiililaitteella](https://github.com/SergeiVasilyev/Cookbook/blob/main/documenti%20kuva/hampurilainen%20icon.png)

Sivustolla on yksinkertainen navigointipalkki jonka tekemiseen käytimme Bootstrapiä - [Bootstrap Nav](https://getbootstrap.com/docs/5.1/components/navbar/#nav) --> Navbar löytyy `base.html` tiedostosta. Tässä valmis HTML tiedosto:

```HTML
 <div>
        <div class="container-fluid">
            <div class="row justify-content-md-center">
                <nav class="navbar navbar-expand-sm navbar-light sticky-top" style="background-color: #ffffef;">
                    <div class="container-fluid ps-5">
                        <a class="navbar-brand" href="{% url 'home' %}"> <!-- Logoa klikkaamalla pääsee etusivulle -->
                            <img src="{% static 'resepti_app/logo/rsz_1logo_transparent.png' %}" alt="logo">
                        </a>
                        <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarText" aria-controls="navbarText" aria-expanded="false" aria-label="Toggle navigation">
                            <span class="navbar-toggler-icon"></span>
                        </button>
                        <div class="collapse navbar-collapse" id="navbarText">
                            <ul class="navbar-nav me-auto">
                                <li class="nav-item active">
                                    <a class="nav-link" href="{% url 'home' %}">Etusivu<span class="sr-only"></span></a>
                                </li>
                                <li class="nav-item">
                                    <a class="nav-link" href="{% url 'add_resepti' %}">Lisää resepti</a>
                                </li>
                            </ul>
                            <span class="navbar-text"></span>
                        </div>
                    </div>
                </nav>
                {% block content %}
                {% endblock %}
            </div>
```

Sekä tarvittavat muokkaukset tehtiin CSS:llä jotka löytyvät `main.css` tiedoston alta.

```CSS
.navbar-brand img{
    width: 100%; /* Projektiin ladatun logon leveys on 100% */
    height: 50px; /* Logon korkeus on 50 pikseliä */
}

.navbar-nav{
    text-align: right;
}

.nav-item {
    font-weight: bold;
}
```

***

## 4. Search Kenttä

![Search kenttä](https://github.com/SergeiVasilyev/Cookbook/blob/main/documenti%20kuva/Search%20kentt%C3%A4.png?raw=true)

Search kentän HTML / Bootstrap löytyy tiedostosta `search.html`.

```HTML
<div class="container">
    <div class="row height d-flex justify-content-center align-items-center">
        <div class="col">
            <div class="search">
                <form action="{% url 'search' %}" method="get">
                <input name="search_form" type="text" class="form-control" placeholder="Etsi reseptejä..."> 
                <!-- <a href="{% url 'search' %}"> -->
                    <button class="btn btn-primary">
                        <i class="bi bi-search"></i>
                    </button>
                </form>
                
            </div>
        </div>
    </div>
</div>
```
Sekä tarvittavat muokkaukset tehtiin CSS:llä jotka löytyvät `search.css` tiedoston alta.

```CSS
.col{
    max-width: 1000px;
}

.height {
    height: 20vw; /* vw = viewport width. Jos laitteen ruudun näkymä on 1000px leveä, asetuksella 20vw = elementti vie ruudusta tilaa leveyssuunnassa 200px.*/
    background-repeat: repeat-y;
    background: linear-gradient(0deg, rgba(255, 255, 255, 0.3), rgba(255, 255, 255, 0)), url('pics/food.jpg');
    background-position: center;
    background-size: cover;
}

.search {
    position: relative;
}

.search input {
    height: 60px;
    text-indent: 25px;
    border: 1.5px solid #0F1217
}

.search input:focus {
    box-shadow: none;
    border: 1.5px solid #DDDEE0
}

.search .fa-search {
    position: absolute;
    top: 20px;
    left: 16px;
}

.search button {
    position: absolute;
    top: 5px;
    right: 5px;
    height: 50px;
    width: 110px;
    background: #0D0E13;
    border-color: #41414D;
}

.search button:hover {
    background-color: #E78932;
    border-color: #D98851;
}
```
***

## 5. Reseptikorttien Listaus

Reseptien listauksessa käytimme [Bootstrapin Cards](https://getbootstrap.com/docs/5.0/components/card/#example) ominaisuutta, jonka avulla reseptit voidaan listata etusivulla sekä hakutuloksissa vierekkäisiin ja allekkaisiin kortteihin.

![Reseptit kortteina](https://github.com/SergeiVasilyev/Cookbook/blob/main/documenti%20kuva/Cards.png?raw=true)

Korttien HTML / Bootstrap löytyy tiedostosta `index.html`.

```HTML
<div class="content_warp_recipe">
    <div class="card_warp row mt-4 mb-4">
        {% if recipes %}
        {% for el in recipes %}
            <div class="card mx-2 my-2">
                <img src="{{el.image.url}}" class="card-img-top pt-2" alt="{{el.image}}">
                <div class="card-body">
                    <h5 class="card-title">{{el.headline}}</h5>
                    <p class="card-text">{{el.body_text|truncatechars:63|striptags|safe}}</p> <!--slice:":80"-->
                    <a href="{% url 'resepti' el.id %}" class="btn btn-primary">Lue lisää</a>
                </div>
            </div>
        {% endfor %}
        {% else %}
        <div class="mt-5" style="text-align: center;">
            <p style="font-size: 2em">Hakusi ei tuottanut tuloksia &#128546;</p>
        </div>
        {% endif %}
    </div>
```

Tarvittavat muokkaukset tehtiin CSS:llä jotka löytyvät `main.css` tiedoston alta.

```CSS
.content_warp_recipe{
    max-width: 1190px;
}
    .card-text{
        font-size: 1em;
        word-break: break-all;
    }
    .card img{
        width: 100%;
        height: 200px;
        object-fit: cover;
        object-position: 0% 20%;
    }

    .card_warp{
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(18em, 1fr));
        grid-template-rows: auto;
        column-gap: 10px;
        justify-items: center;
    }

    .card{
        display: grid;
        max-width: 18em;
    }
```
***

## 6. Yksittäinen Reseptisivu

Yksittäinen reseptisivu näyttää tältä...

Näkymää loitonnettu, jotta kaikki saatiin yhteen kuvaan.

_Kuvassa ei näy sivuston navigointipalkkia eikä footeria!_

![reseptisivu](https://github.com/SergeiVasilyev/Cookbook/blob/main/documenti%20kuva/resepti%20sivu.png)

Reseptisivun HTML / Bootstrap löytyy tiedostosta `resepti.html`.

```HTML
<div class="content_warp_recipe">
    <div class="row mb-5 px-5" style="background-color: white;">
            <div class="d-inline-block d-flex justify-content-between mt-5 mb-2">
                <div>
                    <h1>{{recipe.headline}}</h1>
                    <a class="cat_link" href="{% url 'search_category' recipe.categoryFK_id %}"><p>{{recipe.categoryFK}}</p></a>
                </div>
                <div>
                    <a href="{% url 'poista_resepti' recipe.id %}" class="btn btn-danger px-4 my-2 mx-3" style="border: 0;">
                        Poista
                    </a>
                    <a href="{% url 'edit_resepti' recipe.id %}" class="btn btn-success px-4 my-2 btn_bgcolor">
                        Muokkaa
                    </a>
                </div>
            </div>
        <img src="{{recipe.image.url}}" alt="kuva" class="pb-3 img_crop">
        <div class="my-5">
        {% for ing_amount in recipe_ingredients %}
            <div class="row">
                <div class="col" style="text-align: right; font-weight: 600;">
                    {{ ing_amount.ingredient }}
                </div>
                <div class="col">
                    {{ ing_amount.amount }}
                </div>
            </div>
        {% endfor %}
        </div>
        <div class="mb-5">
            <h2>Ohjeet</h2>
            <span>
                {{recipe.body_text|safe}}
            </span>
        </div>
    </div>
</div>
```

Tarvittavat muokkaukset tehtiin CSS:llä jotka löytyvät `main.css` tiedoston alta.

```CSS
.img_crop{
    width: 100%;
    height: 500px;
    object-fit: cover;
    object-position: 0% 20%;
}

.content_warp_recipe{
    max-width: 1190px;
}
```

## 7. Sivuston Footer

Sivuston footer osio sisältää "copyright" huomautuksen ja linkit Kokkikamun sosiaalisen median kanaviin... jos ne siis olisi olemassa.

![kokkikamu footer](https://github.com/SergeiVasilyev/Cookbook/blob/main/documenti%20kuva/footer.png)

Footer osion HTML / Bootstrap löytyy tiedostosta `base.html`.

```HTML
<footer>
        <div class="container mt-3 mb-3" style="text-align: center;">
            <ul class="list-inline mb-3" style="font-size: 2em; color: darkred;">
                <li class="list-inline-item"><a class="link social-link rounded-circle" href="#">
                    <i class="bi bi-facebook" style="color:firebrick;"></i></a>
                </li>
                <li class="list-inline-item"><a class="link social-link rounded-circle" href="#">
                    <i class="bi bi-twitter" style="color:firebrick;"></i></a>
                </li>
                <li class="list-inline-item"><a class="link social-link rounded-circle" href="#">
                    <i class="bi bi-github" style="color:firebrick;"></i></a>
                </li>
            </ul>
            <p class="text-muted mb-0 small">Copyright  © Kokkikamu 2021</p>
        </div>
    </footer>
```