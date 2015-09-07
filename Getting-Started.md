**Getting started**
--------------------

It is so easy to use this module, you need:
- MongoDB Database URL
- Schema of the MongoDB collections (if you already have a MongoDB database created)

If you don't have collections in your database yet, MongoDB will create them the first time you add a new document, but you need to know which fields you want to put in there.

Let's start!

The first thing you need to do is to install the module and import it inside javascript code.

    npm install simple-api
    
    var API = require('simple-api');

Then, you are a few lines away from your brand new API. 
The next thing is to configure the MongoDB URL. There is a function called 'setMongoDBURL' to do that.

    API.setMongoDBURL('YOUR_MONGO_URL');

Mongoose requires a schema to build a model, which is the representation of your collection fields in MongoDB. Let's setup one with two fields.

    var userModel = {
      name: String,
      address: String
    };

If you want to know more about Mongoose Schema, [click here](http://mongoosejs.com/docs/guide.html)

Next, we need to call registerEndpoint method to configure the API routes, which will make them available online.

    API.registerEndpoints('users', userModel);
    
You can pass an authentication function, like the ones you use in Express, as final parameter to the method above enabling user controlled access.

Finally, the last thing is to invoke listen method to make the server available online!

    API.listen();

**Code**
--------------------

    var API = require('simple-api');

    API.setMongoDBURL('YOUR_MONGO_URL');

    var userModel = {
      name: String,
      address: String
    };

    API.registerEndpoints('users', userModel);

    API.listen();