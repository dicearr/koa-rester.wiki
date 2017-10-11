## Mongoose basic example

```javascript
const Koa = require('koa')
const mongoose = require('mongoose')
const Persistence = require('kr-persistence-mongoose')
const Rester = require('koa-rester')
const bodyParser = require('koa-bodyparser')

mongoose.Promise = Promise
mongoose.connect('mongodb://localhost/test', {
  useMongoClient: true
})

const blogSchema = new mongoose.Schema({
  title: String,
  author: String,
  body: String,
  comments: [{ body: String, date: Date }],
  date: { type: Date, default: Date.now },
  hidden: Boolean,
  meta: {
    votes: Number,
    favs: Number
  }
})

const Blog = mongoose.model('Blog', blogSchema)

const log = (ctx, next) => {
  console.log(`Logger middleware: response sent.`)
  return next()
}

const koa = new Koa()
const rester = new Rester({
  persistence: Persistence,
  routerOptions: {
    prefix: '/api'
  },
  logger: console
})

const blogResource = rester.add(Blog, 'blog').rest({
  after: log
})

koa
  .use(bodyParser())
  .use(blogResource.routes())
  .use(blogResource.allowedMethods())
  .listen(3000)
```