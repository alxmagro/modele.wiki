The Modele class works like a Model (*Model-View-Controller*). An example class looks like this.

``` js
import Modele from 'modele'

const Person = new Modele({
  name: 'Person',

  // api: { ... }
  // associations: { ... }

  attributes: {
    defaults: {
      is_client: false
    },

    validates: {
      email: {
        presence: true
      }
    },

    computed: {
      full_name() {
        `#{this.name} #{this.surname}`
      }
    }
  },

  methods: {
    hello(name) {
      console.log(`Hello ${name}!`)
    }
  }
})
```