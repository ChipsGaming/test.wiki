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


