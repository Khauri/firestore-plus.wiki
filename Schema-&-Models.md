Schema and Models in this library were inspired by mongoose. A Schema is what a document hopes to be, while a Model defines what documents apply to what schema. The models are defined by their firestore paths, and even work for subcollections.

```js
const instance = FirestorePlus(firebase)

instance.model('collection', Schema1)
instance.model('collection/:id/subcollection', Schema2)
```

One schema can apply to multiple models, in fact you can specify them with an array like so:

```js
instance.model(['collection', 'collection/:id/subcollection'], Schema)
```

However, logically, a model can only apply to one schema at a time.

```js
instance.model('collection', Schema1)
instance.model('collection', Schema2) // Will override Schema1
```

If two schema need to share behaviors, then consider using inheritance or utilizing the validation hooks.

## Creating A Schema
There's 2.5 ways to create a schema

- *note* although instance methods will be attached, they are not yet utilizable. 

### 1. Extending the Schema Class

```js
import { Schema } from 'firestore-plus'

class MySchema extends Schema {
    /**
    * Called before validation
    */
    static preValidate(data){
         console.log(data)
    }
    /**
    * Called after validation
    */
	static postValidate(data){
        console.log(data)
    }
}
```

### 2. Using the SchemaBuilder

This is better for environments that don't support the class-extends syntax.

```js
import { SchemaBuilder } from 'firestore-plus'
import * as yup from 'yup'

const props = {
  fields : {
      field1 : yup.number()
      field2 : {
         type : yup.number(),
         default : 100
      }
  },
  statics : {
      postValidate( data ){ console.log(data) }
  },
  methods : {
    
  },
}

const schema = SchemaBuilder()
```

### 2.5 Using `firestorePlusInstance.model`

If the schema passed to `firestorePlusInstance.model` is a plain object, then it will be automatically transformed into a schema using the SchemaBuilder internally. It also returns the newly created schema object.

```js
const instance = FirestorePlus(firebase)
// using the props object from above
const MySchema = instance.model('collection', props)
```