## IMA.js + Seznam Design

Implementace Seznam Design do aplikace postavené na IMA.js

### Implementace Seznam Design

Pro implementování Seznam Design do aplikace využijeme Bower

Nejdříve nastavíme v souboru .bowerrc v kořenovém adresáři,  
kam chceme, aby se soubory z Boweru nainstalovaly.

``` json
{
    "directory": "./app/assets/static/bower"
}
```

A následně nainstalujeme.

```
bower install --save seznam-design
```

### Nastavení samotných stylů

V app/build.js doplníme připojení LESS souboru.

``` js
var less = [
		
	'./app/assets/static/bower/seznam-design/src/less/szd.settings.less',

	'./app/assets/less/app.less',
	'./app/assets/less/setting.less',

	...
];
```

A v /app/assets/less/settings.less nastavíme cestu k souborům.

``` css
/* nastavení cesty k souborům */
@szd-lib-path-import: './app/assets/static/bower/seznam-design/src/less/'; 			/* cesta pro LESS soubory */
@szd-lib-path-static: '/static/bower/seznam-design/src/'; 							/* cesta ke statickým souborům */
```

Mimo jiné zde můžeme nastavit a přetížit další proměnné z szd.settings.less.

``` css
/* PŘÍKLAD změny nastavení Gridu */
@szd-desktop-maxWidth-px: 1120px;
@szd-desktop-maxWidth: 70em;
```

### Nastavení JS widgetu

V souboru /app/config/settings.js připojíme widget ke skriptům, pro renderování na devu.

Při změně nastavení breakpointů widget nebude zatím korektně zobrazovat název aktuálního layoutu,  
ale jinak by měl fungovat správně.

``` js
dev: {
	$Http: {
		defaultRequestOptions: {
			timeout: 2000
		}
	},
	$Page:{
		$Render: {
			scripts: [
				'/static/bower/seznam-design/dist/js/szd.min.js' + versionStamp,
				
				...
			]
		}
	}
}
```

Inicializaci provedeme v souboru /app/config/services.js

``` js
if ($window.isClient()) {
	if (window.hasOwnProperty('Grid')) {
		window.Grid.cfg({ directlyCfg: true });
	}
}
```
