# Создание нового модуля

Так как платформа **ServantJS** состоит из нескольких компонентов, то модули приходится писать для каждого компонента отдельно. На данной странице будет описан общий принцип написания модулей для сервера. 

## Структура модуля

```
module_name/
├── middlewares/
│   ├── middleware_handle.js
│   ├── ...
│   ├── index.js
├── models/
│    ├── schemas/
│    │   └── schema.js     
│    └── index.js
├── db.js
├── index.js
└── module.js

```

А теперь по порядку что должно находится в каждом из файлов:
* *index.js* - главный файл, который используется сервером для получения объекта класса модуля. Имеет следующую структуру:
```javascript
'use strict';

//модели БД данного модуля
const db = require('./db');

//класс модуля
const TestModule = require('./module').TestModule;
//экземпляр класса для логирования
const logger = require('../core').logger;

module.exports = (serverDB, serverInstance, server, options) => {
    let module = new TestModule(serverDB, db, serverInstance, server, options);

    logger.info(`Init "${module.name.toUpperCase()}" module. Version - ${module.version}`);
    
    // возвращается экземпляр класса модуля и все дополнительные middleware, которые необходимы для модуля
    return {
        module: module,
        middlewares: require('./middlewares')(db)
    };
};
```

* *db.js* - файл, который экспортирует модели БД. Имеет следующую структуру:
```javascript
'use strict';

const mongoose = require('mongoose');

//вызов функции для регистрации всех моделей в mongoose
require('./models').load();

exports.TestModel = mongoose.model('Test');
```

* *module.js* - содержит реализацию класса модуля. Имеет следующую структуру:
```javascript
'use strict';

const ModuleBase = require('../core').ModuleBase;
const ServantMessage = require('../message').ServantMessage;

const logger = require('../core').logger;

const MODULE_NAME = 'test';
const MODULE_VERSION = '1.0';

class TestModule extends ModuleBase {
    constructor(serverDB, moduleDB, serverInstance, server, options) {
        super(serverDB, moduleDB, server);

        this._serverInstance = serverInstance;
        this._cache = new Map();
        this._options = options;
    }

    get name() {
        return MODULE_NAME;
    }

    get version() {
        return MODULE_VERSION;
    }
    
    handle(message, agent, next) {
        if (message.version != this.version) {
            logger.warn('Receive message with incorrect version number');
            return;
        }

        //...
    }
}

exports.TestModule = TestModule;

```

* *middlewares/index.js* - файл, который возвращает массив middleware классов. Имеет следующую структуру:
```javascript
'use strict';

module.exports = (serverDB) => {
    return [
        //require('./middleware_file_name')(serverDB)
    ]
};
```

* *models/index.js* - файл для регистрации всех моделей БД, использующихся модулем. Имеет следующую структуру:
```javascript
'use strict';

const fs     = require('fs');
const path   = require('path');

const logger = require('../../core').logger;

exports.load = () => {
    logger.verbose('Load schemas:');

    fs.readdirSync(path.join(__dirname, 'schemas')).forEach((name) => {
        logger.verbose('\t', name);
        require(path.join(__dirname, 'schemas', name));
    });
};
```

Вы можете использую любую удобную вам реализацию для регистрации всех моделей mongoose. Данный файл содержит лишь одну из возможных реализаций для упрощения этого процесса. 

* *models/schemas/schema.js* - файл содержит пример общего содержимого для каждой схемы mongoose. Имеет следующую структуру:
```javascript
'use strict';

const mongoose = require('mongoose');
const Schema = mongoose.Schema;

const TestSchema = exports.TestSchema = new Schema({

});

mongoose.model('Test', TestSchema);
```

