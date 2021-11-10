# Rich Text Editor (Django CKEditor)

Lisäsimme reseptien lisäämis- sekä muokkaussivulle rich text editorin _('what you see is what you get' (WYSIWYG) editor)_ jonka avulla käyttäjä pystyy lisäämään reseptiinsä niin tekstin lihavointia, kuvia ja linkkejä. **KÄYTTÄJÄN EI TARVITSE KIRJOITTAA RIVIÄKÄÄN HTML:ÄÄ!!!**

## Asentaminen

Ohjeet editorin asentamiseen Djangoon löytyy osoitteesta - [https://github.com/django-ckeditor/django-ckeditor#django-ckeditor](https://github.com/django-ckeditor/django-ckeditor#django-ckeditor)

## Asetukset

Teimme editoriin omat asetukset jotta vaihtoehtojen määrä ei olisi niin suuri...

Asetukset löytyvät projektin alta `settings.py` tiedostosta.

```python
CKEDITOR_UPLOAD_PATH = "uploads/"
CKEDITOR_FILENAME_GENERATOR = 'utils.get_filename'

CKEDITOR_CONFIGS = {
    'default': {
        # 'skin': 'office2013',
        'toolbar_Basic': [
            ['Source', '-', 'Bold', 'Italic']
        ],
        'toolbar_YourCustomToolbarConfig': [
            {'name': 'styles', 'items': ['Format', 'Font', 'FontSize']},
            {'name': 'colors', 'items': ['TextColor', 'BGColor']},
            {'name': 'tools', 'items': ['Maximize', 'ShowBlocks']},
            
            {'name': 'insert',
                'items': ['Image', 'Table', 'HorizontalRule', 'Smiley', 'SpecialChar',]},
            {'name': 'links', 'items': ['Link', 'Unlink',]},
            {'name': 'clipboard', 'items': ['Undo', 'Redo']},
            
        ],
        'toolbar': 'YourCustomToolbarConfig',  # put selected toolbar config here
        # 'toolbarGroups': [{ 'name': 'document', 'groups': [ 'mode', 'document', 'doctools' ] }],
        # 'height': 291,
        'width': '100%',
        # 'filebrowserWindowHeight': 725,
        # 'filebrowserWindowWidth': 940,
        # 'toolbarCanCollapse': True,
        # 'mathJaxLib': '//cdn.mathjax.org/mathjax/2.2-latest/MathJax.js?config=TeX-AMS_HTML',
        'tabSpaces': 4,

    }
}
```

Asetusten jälkeen, editori näyttää tältä...

![Rich Text Editor meidän asetuksilla](https://github.com/SergeiVasilyev/Cookbook/blob/juhani/documenti%20kuva/Rich%20Text%20Editor.png?raw=true)