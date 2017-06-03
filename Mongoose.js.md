# Mongoose
## What is Mongoose
* Schema based solutions to model your application data
* schema create key values pair for different data types
* Creates easy to use object reference interacting with mongoDB

## How to use mongoose
* Create Model
```
var mongoose = require('mongoose');
var Schema = mongoose.Schema; //variable reference
var BookSchema = new Schema({
  title: String,
  keyword: Array,
  published: Boolean
})
Module.exports = mongoose.model('Book', BookSchema);
```

* Create Connection
```
var myDB = 'mongodb://localhost/dbname';
mongoose.connect(myDB);
```

## Schema Type
* String, Number, Date, Buffer, Boolean, Mixed, Array, ObjectId
```
var mongoose = require('mongoose');
var Schema = mongoose.Schmea;
var BookSchema = new Schmea({
  title: String,  //one way as key value pair
  title: {        //another way as an object with optional properties
    type: String, //data type
    required: true, //required - true/false
    unique: true  //unique - true/false
  },
  published: {
    type: Date,
    default: Date.now //default value 
  },
  keywords: Array,
  author: {
    type: Schema.ObjectId, //Object id from other documents
    type: Schema.Type.ObjectId, //another way 
    ref: 'User'  //Other Model
  },
  //Embeded Sub document
  details: {
    modelNumber: Number,
    hardCover: Boolean,
    review: Number,
    rank: Number
  }

})
module.exports = mongoose.model("Book", BookSchema);
```
