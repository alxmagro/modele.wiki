The Modele class works like a Model (*Model-View-Controller*). An example class looks like this.

``` js
import Modele from 'modele'

const Person = new Modele({
  name: 'Person',

  // api: { ... }
  // associations: { ... }

  data: {
    return {
      createdAt: new Date()
    }
  }

  validates: {
    onSave: {
      email: {
        presence: true
      }
    }
  },

  computed: {
    fullName() {
      `#{this.name} #{this.surname}`
    }
  },

  methods: {
    hello(name) {
      console.log(`Hello ${name}!`)
    }
  }
})
```