# Miten?

Loimme sivuston ulkoasun käyttäen HTML:ää, Bootstrappia sekä puhdasta CSS:ää jos Bootstrapillä ei pystynyt _(tai emme ainakaan löytäneet ratkaisua)_ jotain tekemään.

## Navbar

![Kokkikamu Navbar](https://github.com/SergeiVasilyev/Cookbook/blob/main/documenti%20kuva/Navbar.png)

Sivustolla on yksinkertainen navigointipalkki jonka tekemiseen käytimme Bootstrapiä - [Bootstrap Nav](https://getbootstrap.com/docs/5.1/components/navbar/#nav) --> Navbar löytyy `base.html` tiedostosta. Tässä valmis HTML tiedosto:

```HTML
 <div>
        <div class="container-fluid">
            <div class="row justify-content-md-center">
                <nav class="navbar navbar-expand-sm navbar-light sticky-top" style="background-color: #ffffef;">
                    <div class="container-fluid ps-5">
                        <a class="navbar-brand" href="{% url 'home' %}">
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
    width: 100%;
    height: 50px;
    /* border: 1px red solid; */
}

.navbar-nav{
    text-align: right;
}

.nav-item {
    font-weight: bold;
}
```