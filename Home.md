<p align="center">
[![CircleCI](https://img.shields.io/circleci/project/alexandremagro/modele.svg)](https://circleci.com/gh/alexandremagro/modele) [![Codecov](https://img.shields.io/codecov/c/github/alexandremagro/modele.svg)](https://codecov.io/gh/alexandremagro/modele)
[![npm](https://img.shields.io/npm/dt/modele.svg)](https://www.npmjs.com/package/modele)
[![npm](https://img.shields.io/npm/v/modele.svg)](https://www.npmjs.com/package/modele)
[![GitHub license](https://img.shields.io/github/license/alexandremagro/modele.svg)](https://github.com/alexandremagro/modele/blob/master/LICENSE)
</p>
### What is Modele?

Modele is a client-side representation of a Model or Resource. Use as Models with RESTful API, client-side validators, default and computed properties, and methods. 

### What can I do with Modele?

#### 1. APIs

Instead spreading GETs and POSTs throughout the Views, keep it organized by Resources. Each Model may represent an API RESTful Resource.

#### 2. Validators

You can validate your object properties by:

1. **Presence:** property should be present (not undefined or white-spacing full-filled)
2. **Absence:** property should be absent
3. **Acceptance:** property should be accepted (Ex.: Terms of Use)
4. **Confirmation:** property should be confirmed (Ex.: email and email confirmation)
5. **Exclusion:** property value should not be in the list
6. **Inclusion:** property value should be in the list
7. **Format:** property value should match or not match with regex
8. **Length:** property value length should be equal, minimum and/or maximum of.

#### 3. Attributes, computeds and methods

In addition to the API and validators, Model objects still objects, and you can declare:

- Default properties
- Computed properties
- Methods

### Schema Example

``` js
import Modele from 'modele'

const UserModel = new Modele({
  name: 'User',
  // api: { ... },
  // validates: { ... },
  // static: { data, computed, methods },
  // data,
  // computed,
  // methods
})

export default UserModel
```