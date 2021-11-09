# Autocolumn Scripti jQueryn Avulla - jQuery.AutoColumnList



Linkki source codeen - [Neolot](https://neolot.com/narabotki/autocolumnlist-jquery-plugin-dlya-razdeleniya-spiskov-na-kolonki)

Tämän jQuery lisäosan avulla muutimme reseptien raaka-aineet listoista columneiksi. **(add_resepti.html)**

## Options

* **columns** — columns number (default: 4)
* **classname** — column class, several classes need to divide the spaces (default: column)
* **min** — minimal number of columns (default: 1)

### Example

```javascript
<script type="text/javascript">
    (function($) {
        $(function() {
            $('#ol, #ul, .ol, .ul, ol, ul').autocolumnlist({
                columns: 4, // columnien määrä.
                classname: 'col', // Mihin classiin vaikuttaa.
                min: 2 // Columnien määrä on minimissään 2.
            });
        })
    })(jQuery)
</script>
```