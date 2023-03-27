## Predefined and supported settings of [`BinanceWebSocketApiManager()`](https://unicorn-binance-websocket-api.docs.lucit.tech/unicorn_binance_websocket_api.html#unicorn_binance_websocket_api.manager.BinanceWebSocketApiManager)

| Exchange string | Exchange url | Max. subscriptions | Supported |
| -------- | --------------- | ------------------ | --------- |
| binance.com | wss://stream.binance.com:9443/ | 1024 [[source (2020-04-23)](https://binance-docs.github.io/apidocs/spot/en/#change-log)]| ![yes](https://raw.githubusercontent.com/lucit-systems-and-development/unicorn-binance-websocket-api/master/images/misc/ok-icon.png) |
| binance.com-testnet | wss://testnet.binance.vision/ | binance.com | ![yes](https://raw.githubusercontent.com/lucit-systems-and-development/unicorn-binance-websocket-api/master/images/misc/ok-icon.png) |
| binance.com-margin | wss://stream.binance.com:9443/ | binance.com | ![yes](https://raw.githubusercontent.com/lucit-systems-and-development/unicorn-binance-websocket-api/master/images/misc/ok-icon.png) |
| binance.com-margin-testnet | wss://testnet.binance.vision/ | binance.com | ![yes](https://raw.githubusercontent.com/lucit-systems-and-development/unicorn-binance-websocket-api/master/images/misc/ok-icon.png) |
| binance.com-isolated_margin | wss://stream.binance.com:9443/ | binance.com | ![yes](https://raw.githubusercontent.com/lucit-systems-and-development/unicorn-binance-websocket-api/master/images/misc/ok-icon.png) |
| binance.com-isolated_margin-testnet | wss://testnet.binance.vision/ | binance.com | ![yes](https://raw.githubusercontent.com/lucit-systems-and-development/unicorn-binance-websocket-api/master/images/misc/ok-icon.png) |
| binance.com-futures | wss://fstream.binance.com/ | 200 [[source (2020-10-27)](https://binance-docs.github.io/apidocs/futures/en/#change-log)] | ![yes](https://raw.githubusercontent.com/lucit-systems-and-development/unicorn-binance-websocket-api/master/images/misc/ok-icon.png) |
| binance.com-futures-testnet | wss://stream.binancefuture.com/ | binance.com-futures | ![yes](https://raw.githubusercontent.com/lucit-systems-and-development/unicorn-binance-websocket-api/master/images/misc/ok-icon.png) |
| binance.com-coin_futures | wss://dstream.binance.com/ | 200 [[source (2021-04-15)](https://binance-docs.github.io/apidocs/delivery/en/#websocket-market-streams)] | ![yes](https://raw.githubusercontent.com/lucit-systems-and-development/unicorn-binance-websocket-api/master/images/misc/ok-icon.png) Not complete: [issue#134](https://github.com/LUCIT-Systems-and-Development/unicorn-binance-websocket-api/issues/134) |
| binance.us | wss://stream.binance.us:9443/ | binance.com | ![yes](https://raw.githubusercontent.com/lucit-systems-and-development/unicorn-binance-websocket-api/master/images/misc/ok-icon.png) |
| trbinance.com | wss://stream-cloud.trbinance.com/ | binance.com | ![yes](https://raw.githubusercontent.com/lucit-systems-and-development/unicorn-binance-websocket-api/master/images/misc/ok-icon.png) NO USERDATA! |
| jex.com | wss://ws.jex.com/ | 10 [[source (2019-10-28)](https://jexapi.github.io/api-doc/spot.html#change-log)] | ![yes](https://raw.githubusercontent.com/lucit-systems-and-development/unicorn-binance-websocket-api/master/images/misc/ok-icon.png) |
| binance.org | wss://dex.binance.org/api/ | binance.com | ![yes](https://raw.githubusercontent.com/lucit-systems-and-development/unicorn-binance-websocket-api/master/images/misc/ok-icon.png) |
| binance.org-testnet | wss://testnet-dex.binance.org/api | binance.com | ![yes](https://raw.githubusercontent.com/lucit-systems-and-development/unicorn-binance-websocket-api/master/images/misc/ok-icon.png) |

## Override connection settings of [`BinanceWebSocketApiManager()`](https://unicorn-binance-websocket-api.docs.lucit.tech/unicorn_binance_websocket_api.html#unicorn_binance_websocket_api.manager.BinanceWebSocketApiManager)
### Parameter list
- `websocket_base_uri`
- `max_subscriptions_per_stream`
- `restful_base_uri`
- `restful_path_userdata`
- `exchange_type`