### What is Modele?

Modele is a Javascript library that allow create (smart) models and connect them on server with a RESTful interface.

### What can I do with Modele?

A model has...

1. RESTful API
2. Associated models
3. Default attributes
4. Computed attributes
5. Client-side validators
6. Methods

For example...

``` js
import Modele from 'modele'

const Person = new Modele({
  name: 'Person',
  scopes: {
    default: {
      url: 'https://myserver.com/api/people'
    }
  }
})

Person.create({ name: 'Luke', surname: 'Skywlker' })

Person.find(1).then(data => {
  var luke = Person.new(data)

  luke.surname = 'Skywalker'
  luke.save()
})
```

