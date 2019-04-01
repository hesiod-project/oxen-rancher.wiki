Autodetects and creates a valid config for lokinet and starts it (and will restart if it dies)

```js
// no npm!
const lokinet   = require('./lokinet');

//
// start config
//

var lokinet_config = {
}
//
// end config
//

lokinet.startClient(lokinet_config)
```