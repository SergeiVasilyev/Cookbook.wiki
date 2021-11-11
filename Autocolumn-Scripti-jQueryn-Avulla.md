# jQuery.AutoColumnList

Linkki source codeen - [Neolot](https://neolot.com/narabotki/autocolumnlist-jquery-plugin-dlya-razdeleniya-spiskov-na-kolonki) sekä [GitHub](https://github.com/Neolot/jQuery.AutoColumnList)

Tämän jQuery lisäosan avulla muutimme reseptien raaka-aineet listoista columneiksi. **(add_resepti.html)**

## Ilman koodia...

![Raaka-aineluettelo ilman jQuery koodia](https://raw.githubusercontent.com/SergeiVasilyev/Cookbook/main/documenti%20kuva/chrome_mBfyoFa5cK.png)

![HTML koodi ilman jQueryä](https://raw.githubusercontent.com/SergeiVasilyev/Cookbook/main/documenti%20kuva/chrome_AVkTFC4ITL.png)

## Koodilla...

![Raaka-aineluettelo jQueryllä](https://raw.githubusercontent.com/SergeiVasilyev/Cookbook/main/documenti%20kuva/chrome_zeI6cQy94Q.png)

![HTML koodi jQueryllä](https://raw.githubusercontent.com/SergeiVasilyev/Cookbook/main/documenti%20kuva/chrome_awnUwQRFAH.png)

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