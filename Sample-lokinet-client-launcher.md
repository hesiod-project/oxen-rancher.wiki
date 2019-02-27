Autodetects and creates a valid config for lokinet and starts it (and will restart if it dies)

```js
// no npm!
const lokinet   = require('./lokinet');

// reads ~/.loki/[testnet/]key

//
// start config
//

var lokinet_config = {
  binary_location : 'src/loki-network/lokinet',
  bootstrap_url   : 'http://206.81.100.174/n-st-1.signed',
  rpc_ip          : '127.0.0.1',
  rpc_port        : 28082,
  public_port     : 1090,
  // just make them the same for now
  // but build the system so they could be separate
  testnet : lokid_config.network == "test",
  auto_config_test_host: 'www.google.com',
  auto_config_test_port: 80,
}
//
// end config
//

lokinet.startClient(lokinet_config)
```