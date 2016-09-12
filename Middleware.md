# Описание middleware 

**Middleware** - это классы-обработчики, которые используются сервером для манипуляции данными на разных этапах обработки пакетов заданий. Класс-обработчик получает в метод **handle** 3 параметра: **message**, **agent**, **next**, где:
* _message_ - объект класса **ServantMessage**
* _agent_ - объект класса **ServantClient**
* _next_ - функция для перехода к следующим обработчикам

Всего есть 4-и этапа обработки:
* _MESSAGE_RECEIVED_STAGE_ - на данной стадии сервер получает сообщение от клиента и сериализует его к объекту **ServantMessage**. 
* _MODULE_STAGE_ - данная стадия наступает сразу после стадии _MESSAGE_RECEIVED_STAGE_.
* _TASK_RECEIVED_STAGE_ - стадия, когда получено задание на обработку из базы данных. Важно! На данной стадии вместо **message**, метод получает **task** - объект класса **TaskModel**.
* _MESSAGE_SEND_STAGE_ - стадия наступает как только полученное задание будет полностью обработано и готово к отправки.

# Пример

Каждый **middleware** должен быть унаследован от базового класса **MiddlewareBase** и расположен в папке **middlewares** в корневой папке сервера или модуля. Ниже представлен пример реализации **middleware**, который добавляет дополнительное поле в каждое сообщение от клиентов:
```javascript
'use strict';

const core = require('./core');

const MiddlewareBase = core.MiddlewareBase;

class TestMiddleware extends MiddlewareBase {
    constructor(db) {
        super();

        this.db = db;
    }

    get stage() {
        return core.MESSAGE_RECEIVED_STAGE;
    }

    handle(message, agent, next) {
        if (message.data) {
            message.data.param1 = 'Test param';
        }
    }
}

module.exports = (serverDB) => {
    return new TestMiddleware(serverDB);
};
```

Для модулей **middleware** будет немного отличаться, а именно тем, что в них используется БД модуля, а не сервера.