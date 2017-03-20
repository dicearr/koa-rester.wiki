## Custom models

It's possible to use custom models with koa-rester if all this methods are implemented in the model object.

|Method signature|Callback signature|Expected performance|
|---|---|---|
|find({}, callback)|(err, doc)|Fetch all the records
|find({ _id: id }, callback)|(err, doc)|Fetch all the documents with the given id
|create(doc, callback)|(err)|Create a new document
|save(callback)|(err)|Save a modified document
|remove(callback)|(err)|Remove a document

In order to handle custom error events you can use the errorHandler option while creating the rester.

```javascript
const Rester = require('koa-rester');
const errorHandler = require('custom-error-handler');

const rester = new Rester({ errorHandler, router });
```

The custom-error-handler should export a single function that will receive the database error and it will return the http response in JSON. I recommend you to see the default [errorHandler](https://github.com/dicearr/koa-rester/blob/master/lib/errorHandler.js).