## Mongoose basic example

If you decide to use [koa-router](https://github.com/alexmingoia/koa-router/tree/master/) version 7.x is required.

```javascript
const Koa = require('koa');
const Router = require('koa-router');
const mongoose = require('mongoose');
const bodyParser = require('koa-bodyparser');
const Rester = require('koa-rester');

const schema = new mongoose.Schema({
  title: {
    type: String,
    required: true,
  },
  description: {
    type: String,
  },
});

const model = mongoose.model('resource', schema);

mongoose.Promise = global.Promise;
mongoose.connect('mongodb://localhost/test');
mongoose.connection.on('error', console.error);

const router = new Router();
const base = 'test';

router.use(bodyParser());
rester = new Rester({ router });

rester.add(model, 'resource').rest();

new Koa()
  .use(router.routes())
  .use(router.allowedMethods())
  .listen(30001);
```
