### Конструктор
**new Game(width, height, renderer, parent, state)**

* **width** - ширина
* **height** - высота
* **renderer** - режим визуализации (Phaser.AUTO will auto-detect, Phaser.WEBGL, Phaser.CANVAS, Phaser.HEADLESS )
* **parent** - DOM-элемент который будет выступать в качестве холста
* **state** - ассоциативный массив, в котором передаются обработчики событий (preload, create, update, render)

 `var game=new Phaser.Game (800,600, Phaser.AUTO, '', {preload: preload, create:create, update:update});`


### Загрузка внешнего контента (картинки, звуки, текстурные карты и т.д.)
**Phaser.Game.load.image(key, url, overwrite) : Phaser.Loader** -загрузка изображения по ссылке

* **key** - уникальный ключ, с которым мы и работает в дальнейшем
* **url** - путь к картинке
* **overwrite** - требуется ли перезаписать картинку, если указанный ключ уже используется

`game.load.image('background','img/background.png');`


**Phaser.Game.load.spritesheet(key, url, frameWidth, frameHeight, frameMax, margin, spacing) : Phaser.Loader** - загрузка спрайт-листов (в одном файле хранится несколько спрайтов)

* **key** - уникальный ключ, с которым мы и работает в дальнейшем
* **url** - путь к картинке
* **frameWidth** - ширина спрайтов
* **frameHeight** - высота спрайтов
* **frameMax** - количество спрайтов
* **margin** - если спрайты сделаны с запасом (если такие имеются)
* **spacing** - отступы между спрайтами (если такие имеются)

`game.load.spritesheet('boom','img/explosion.png',64,64,23);`