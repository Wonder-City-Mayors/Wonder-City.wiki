**Конечные точки API** позволяют фронтенд-приложению получать данные с сервера и записывать их на него.

## Местоположение
Каждая модель в своей директории может иметь файлы `./routes.json` и `./controllers.js`, причём они, для корректной работы, **должны быть всегда вместе**.
Например, если к модели пользователя (User) разработчику необходимо добавить API, он создаст файлы по путям `/src/api/User/routes.json` и `/src/api/User/controllers.js` соответственно.

## Routes
`./routes.json` - файл, который отвечает за то, какие конечные точки доступны для модели, какой у них [URL-путь](https://ru.wikipedia.org/wiki/URL), какая функция (из файла `./controllers.js`) ответственна за обработку запроса (и потому называется обработчиком) и какую конфигурацию они имеют.

Файл содержит массив объектов, каждый из которых является конечной точкой API. Выглядит это примерно так:
<pre>
[
  {
    "method": String  // <a href="https://developer.mozilla.org/ru/docs/Web/HTTP/Methods">Метод запроса</a>, например, "GET", "POST"...
    "path": String    // Постфикс <a href="https://github.com/Wonder-City-Mayors/Wonder-City/wiki/%D0%98%D0%BC%D1%8F+%D0%BC%D0%BE%D0%B4%D0%B5%D0%BB%D0%B8">URI</a> конечной точки
                      // Например, модель User с "path": "/me" будет располагать конечной точкой на /api/users/me
    "handler": String // Название обработчика из ./controllers.js
    "config": {
      policies: [String]? // Массив названий <a href="https://github.com/Wonder-City-Mayors/Wonder-City/wiki/%D0%9F%D0%BE%D0%BB%D0%B8%D1%82%D0%B8%D0%BA%D0%B8">политик</a>.
    }?
  },
  {
    ...
  },
  ...
]
</pre>

## Controllers
`./controllers.js` - файл, который экспортирует объект с функциями-обработчиками, указанными в `./routes.json`.

Файл должен по умолчанию экспортировать объект, содержащий обработчики. Например, так:
<pre>
export default {
  async foo(req, res) {
    res.send({
      bar: 'baz'
    });
  },

  async qux(req, res) {
    ...
  },

  ...
};
</pre>