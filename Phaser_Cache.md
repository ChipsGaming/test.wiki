`
var cache = new Phaser.Cache(game);

// Добавление данных в кеш
cache.addJSON('config', null, {
  ...
});

// Запрос данных из кеша
var config = cache.getJSON('config');
`