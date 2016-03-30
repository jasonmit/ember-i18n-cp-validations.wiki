A common issue, across every ember project relying on initializers, is how do you tests code dependent on an initializer being invoked.

To work around this, invoke the initializer during the `setup` for your test dependent on the initializer.

```js
import { moduleForComponent, test } from 'ember-qunit';
import initialize from 'ember-i18n-cp-validations/initialize';

moduleForComponent('x-product', 'XProductComponent', {
  integration: true,
  setup() {
    initialize(this);
  }
});
```