## ORM Basic example

Remember installing [mysql](https://github.com/mysqljs/mysql) driver to allow [orm](https://github.com/dresende/node-orm2) to connect with MySQL.

```javascript
const Koa = require('koa');
const Router = require('koa-router');
const orm = require('orm');
const bodyParser = require('koa-bodyparser');
const Rester = require('koa-rester');

const definition = {
  title: {
    type: 'text',
    required: true,
  },
  description: {
    type: 'text',
    required: true,
  },
  _id: {
    type: 'serial',
    key: true,
  }, // the auto-incrementing primary key
};

orm.connect('mysql://root@localhost:3306/test', (err, db) => {
  if (err) {
    console.error(err);
    process.exit();
  }
  const model = db.define('users', definition);
  db.sync((nErr) => {
    if (nErr) {
      console.error(nErr);
      process.exit();
    }
    start(model);
  });
});

function start(model) {
  const router = new Router();
  const base = 'test';

  router.use(bodyParser());
  rester = new Rester({ router, base });
  
  rester.add(model, 'resource').rest();
  
  new Koa()
    .use(router.routes())
    .use(router.allowedMethods())
    .listen(30001);
}
```