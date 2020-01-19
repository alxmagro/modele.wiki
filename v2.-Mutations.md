Mutators are defined by a model’s static `mutations()` method, which should return an object mapping property names to their mutator functions. Mutations are called at `.toJSON()`. Usually when this method is implemented, this is called before an HTTP request.

**NOTE:** Validations are applied to the object returned by `.toJSON`

Example:

```js
import Modele from 'modele'
import axios from 'axios'

class User extends Modele {
  static options () {
    return {
      ...super.options(),
      baseURL: 'https://my-api.com/users'
    }
  }

  static request(config) {
    return axios(config)
  }

  static mutations () {
    return {
      name: (value) => value && value.trim()
    }
  }
}
```

Usage:

```js
const luke = new User({ name: '   Luke   ' })

User.create(luke)
// => Promise <POST https://my-api.com/users (data = { name: 'Luke' })>

luke.toJSON()
// => { name: 'Luke' }
```