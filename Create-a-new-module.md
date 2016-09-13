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
│   ├── schemas/
│   │   ├── ...    
│   │   └── schema.js     
│   └── index.js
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

module.exports = (moduleDB) => {
    return [
        //require('./middleware_file_name')(moduleDB)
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

# Работа с заданиями

Каждый модуль может принимать на обработку задания, которые поступают в базу данных в коллекцию **tasks**. Когда сервер обнаруживает, что в коллекции появилась новая запись, он вызывает соответствующее событие для модуля, которому оно предназначено.

Метод, который используется для обработки события, принимает 3 параметра:
* _task_ - **TaskModel** в виде Object.
* _params_ - параметры, переданные вместе с заданием.
* _originalTask_ - объект класса **TaskModel**.

## Пример

Создадим модуль, который принимает на обработку задание и отправляет его клиенту. Задание будет содержать в себе перечень команд для выполнение на клиенте. Код, представленный выше, будет использоваться для основы модуля. 

Сперва надо добавить метод-обработчик в класс TestModule:
```javascript
    _onNewTask(task, params, originalTask) {
        let err = null;
        let message = null;
        if (!params.hasOwnProperty('cmdList')) {
            err = new Error('Missing "cmdList" parameter');
        } else {
            message = this.createMessage('NewTask', null, {
                taskKey: task._id.toString(),
                cmdList: params.cmdList
            });

            //сохраняем задание в кэше, чтобы потом записать в него результаты
            this._cache.set(task._id.toString(), {agentsCount: task.agents.length, task: originalTask});
        }

        this.sendTask(err, message, originalTask, task.agents);
    }
```

_В отправляемом сообщение клиенту всегда должен присутствовать **taskKey**, если вам необходимо сохранять результаты выполненных заданий._

Для отправки задание используется метод **sendTask**, который автоматически отправляет задания всем клиентам, указанных в задание, а также способствует отработке последующих обработчиков. Поэтому рекомендуется использовать данные метод, чтобы не нарушать общую концепцию.

После этого, в конструкторе, необходимо добавить обработчик на нужное нам событие. Задания могут нести в себе различные действия. Чтобы отделить одно задание от другого (по действиям) можно использовать несколько обработчиков событий в рамках одного модуля. Это разграничение делается с помощью свойства **action** у модели **TaskModel**. Сервер использует его в качестве постфикса, когда вызывает события для модуля. Для нашего примера будет использоваться следующий код внутри конструктора:
```javascript
    constructor(serverDB, moduleDB, serverInstance, server, options) {
        super(serverDB, moduleDB, server);

        this._serverInstance = serverInstance;
        this._cache = new Map();
        this._options = options;
        // нащ обработчик
        this.on('task.new-cmd', this._onNewTask.bind(this));
    }
```

Также необходимо использовать **bind**, чтобы сохранить нужный контекст внутри метода обработчика.

Теперь, если в БД поступит новая запись в коллекцию tasks вида:
```json
{
    ...
    "module" : "test",
    "cmd" : "new-cmd",
    "params" : "{\"cmdList\":[\"ls -al\", \"ps -ex\"]]}"
    ...
}
```
то сервер вызовет событие **task.new-cmd** для нашего модуля.

После того, как задание было обработано и отправлено клиенту, необходимо принять ответный пакет от клиента, чтобы сохранить результат выполненного задания. В родительском классе модуля **ModuleBase** есть метод **onCommonEventComplete**, который выполняет сохранение результатов выполненных заданий каждым клиентом.

У класса **TestModule** есть метод **handle**, который вызывается каждый раз, когда клиент присылает сообщение модулю сервера. Чтобы сохранить результат нашего задания, необходимо добавить проверку поступающего события в сообщение и вызвать метод для сохранения результатов. Метод **handle** будет выглядеть следующим образом:
```javascript
    handle(message, agent, next) {
        if (message.version != this.version) {
            logger.warn('Receive message with incorrect version number');
            return;
        }

        if (message.event === 'NewTask') {
            this.onCommonEventComplete(message, agent);
        }
    }
```

Хочется отметить, если ваш модуль работает с собственными моделями БД и необходимо сохранять или редактировать записи в БД, вы можете использовать свойство **model**, когда сохраняете объект в кэше. **Model** должен быть объектом модели **Mongoose** и для него будет вызываться метод **save** или **remove** (если в наименование вашего события есть слово "**Remove**"). Для примеров, вы можете посмотреть реализацию в готовых модулях.