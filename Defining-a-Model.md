The Modele class works like a Model (*Model-View-Controller*). An example class looks like this.

``` js
import Modele from 'modele'

const User = new Modele({
  name: 'User',

  // api: { ... }
  // associations: { ... }

  data: function () {
    return {
      createdAt: new Date()
    }
  },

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