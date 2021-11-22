## Reseptien Etsiminen "Search" Kentän Avulla

Teimme Djangon / Pythonin avulla sovellukseemme toiminnon jolla käyttäjä pystyy etsimään reseptejä hakusanoilla.

![Search kenttä Kokkikamu sovelluksessa.](https://github.com/SergeiVasilyev/Cookbook/blob/main/documenti%20kuva/Search%20kentt%C3%A4.png)

Alla oleva funktio jonka avulla reseptejä etsitään löytyy projektin `views.py` tiedostosta.

```python
def search(request):  
    if request.method == 'GET':
        print('search_form: ', request.GET.get('search_form'))
        request_form = request.GET.get('search_form')
        items = Ingredient.objects.filter(ing_name__icontains=request_form) # KOODI 1
        body_text_items = Recipe.objects.filter(body_text__icontains=request_form) # KOODI 2
        headline_items = Recipe.objects.filter(headline__icontains=request_form) # KOODI 3
        if not items.exists() and not body_text_items.exists() and not headline_items.exists():
            recipes = None
            print('recipes ', None)
        else:
            recipes = Recipe.objects.filter(Q(ingredients__in=items) | Q(body_text__icontains=request_form) | Q(headline__icontains=request_form)).distinct()
            print('recipes ', recipes)
    context = {
        'recipes': recipes,
    }
    return render(request, 'resepti_app/index.html', context)
```

## Reseptien Etsiminen... MITEN?

| Järjestys | Koodi | Mitä Se Tekee? |
|-----|------|----------|
| 1 | `items = Ingredient.objects.filter(ing_name__icontains=request_form)` | Etsii reseptejä raaka-aineiden perusteella |
| 2 | `body_text_items = Recipe.objects.filter(body_text__icontains=request_form)` | Etsii reseptejä joiden leipätekstissä hakusana ilmaantuu |
| 3 | `headline_items = Recipe.objects.filter(headline__icontains=request_form)` | Etsii reseptejä joiden otsikossa hakusana ilmaantuu |

### distinct()

Jottei hakutuloksissa olisi reseptien kaksoiskappaleita, käytimme Djangon `distinct()` toimintoa rajataksemme kyselyn tuloksia jottei sama resepti näkyisi hakutuloksissa useammin kuin kerran. Esim. hakusana - "kana", voi ilmaantua reseptin raaka-aineena, reseptin otsikossa, kuin myös leipätekstissä.

![kanan etsiminen](https://github.com/SergeiVasilyev/Cookbook/blob/main/documenti%20kuva/searching_for_kana.png)

### icontains

Käytimme myös Djangon `icontains` filtteriä `contains` filtterin sijaan ja tämän ansiosta käyttäjä voi etsiä esim ilmaisulla "kan" ja ohjelma osaa etsiä vaikkeivat sanat olisi kokonaisia.

![Etsiä "kan"](https://github.com/SergeiVasilyev/Cookbook/blob/main/documenti%20kuva/searching_for_kan.png)

```python
recipes = Recipe.objects.filter(Q(ingredients__in=items) | Q(body_text__icontains=request_form) | Q(headline__icontains=request_form)).distinct()
            print('recipes ', recipes)
```

### "Q" ja "|"

Iso "Q" koodissa on Djangon ominaisuus jonka avulla voimme tehdä monimutkaisia kyselyitä vähemmällä ja yksinkertaisella koodilla. Lisätietoa kyseisestä methodista löytyy tältä sivulta - [https://micropyramid.com/blog/querying-with-django-q-objects/](https://micropyramid.com/blog/querying-with-django-q-objects/)

Pystyviiva "|" on Python koodia joka on vastine sanalle OR.

## Jos Tuloksia Ei Lötynyt...

![hakusi ei tuottanut tuloksia](https://github.com/SergeiVasilyev/Cookbook/blob/main/documenti%20kuva/hakusi_ei_tuottanut_tuloksia.png)