Autodetects and creates a valid config for lokinet and starts it (and will restart if it dies)

```js
// no npm!
const lokinet   = require('./lokinet');

// reads ~/.loki/[testnet/]key

//
// start config
//

var lokid_config = {
  binary_location: 'src/loki/build/release/bin/lokid',
  network : "test",
  rpc_ip  : '127.0.0.1',
  rpc_port: 0, // 0 means base on default network port
  rpc_user: 'user',
  rpc_pass: 'pass',
}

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

// autoconfig
if (lokid_config.rpc_port === 0) {
  if (lokid_config.network.toLowerCase() == "test" || lokid_config.network.toLowerCase() == "testnet" || lokid_config.network.toLowerCase() == "test-net") {
    lokid_config.rpc_port = 38157
  } else
  if (lokid_config.network.toLowerCase() == "staging" || lokid_config.network.toLowerCase() == "stage") {
    lokid_config.rpc_port = 28082
  } else {
    // main
    lokid_config.rpc_port = 18082
  }
}

// upload lokid to lokinet
lokinet_config.lokid = lokid_config

lokinet.startClient(lokinet_config)
```