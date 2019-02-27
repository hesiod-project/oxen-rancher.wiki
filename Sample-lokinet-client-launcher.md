Autodetects and creates a valid config for lokinet and starts it (and will restart if it dies)

```js
// no npm!
const lokinet   = require('./lokinet');

//
// start config
//

var lokinet_config = {
//  binary_location : 'src/loki-network/lokinet',
//  bootstrap_url   : 'http://206.81.100.174/n-st-1.signed',
//  rpc_ip          : '127.0.0.1',
//  rpc_port        : 28082,
//  auto_config_test_host: 'www.google.com',
//  auto_config_test_port: 80,
//  testnet         : true,
}
//
// end config
//

lokinet.startClient(lokinet_config)
```