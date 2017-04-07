### Typografická škála

Každý textový styl z Typografické škály má jasně definované vlastnosti. 

Každý styl má svoje jméno a jeho případná změna se děje globálně. 

Každý řádek textu sedí svým účařím na [Baseline](https://github.com/conymaniac/seznam-design/wiki/grid#baseline) – s výjimkou textového stylu **Chleba**, kde sedí každý druhý řádek.

[Baseline](https://github.com/conymaniac/seznam-design/wiki/grid#baseline) je **horizontální část** mřížky tvořená přímkami ve vzdálenosti 8px, kdy číslo osm slouží jako virtuální jednotka určující velikosti prvků a vzdálenosti mezi nimi. Každý vědomý rozměr je jejím násobkem. 

Posazení elementů na [Baseline](https://github.com/conymaniac/seznam-design/wiki/grid#baseline) řeší částečně vlastnosti daných [textových stylů](typography#textové-styly). 

Případy, které textové styly nevyřeší, řešíme **vlastím odsazením** pomocí paddingu a marginu. I přes to se může stát, že ne vždy bude vše sedět dokonale na zobrazené Baseline. Důležité je, aby byl především dodržen vertikální rytmus elementů, které jsou vedle sebe.

---  

#### Textové styly

V rámci Typografické škály máme sedm textových stylů s definovanou velikostí fontu a prokladem - line-height.

V následující tabulce je uveden ke každému textovému stylu název, označení jeho třídy a velikost fontu a prokladu.


|            | Označení        | Velikost    |
| ---------  | :------:        | :---------: |
| Výloha     | szd-display     | 48px : 56px |
| Plakát     | szd-poster      | 34px : 40px |
| Titulek    | szd-title       | 24px : 31px |
| Nadpis     | szd-headline    | 20px : 32px |
| Podnadpis  | szd-subheadline | 16px : 24px |
| Chleba     | szd-bread       | 14px : 20px |
| Popisek    | szd-caption     | 12px : 16px |

Ve zdrojovém souboru jsou velikosti textových stylů uvedeny v relativní jednotce **rem** a s pixelovým fallbackem pro starší prohlížeče.

Zdrojový LESS soubor:

```
/web/less/general/general.text.less
```


![Typografická škála](http://demo-grid.dominikmichna.cz/img/typography.jpg)