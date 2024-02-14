Activate signals with [`enable_stream_signal_buffer`](https://lucit-systems-and-development.github.io/unicorn-binance-websocket-api/unicorn_binance_websocket_api.html?highlight=enable_stream_signal_buffer#module-unicorn_binance_websocket_api.manager) parameter of [`BinanceWebSocketApiManager()`](https://lucit-systems-and-development.github.io/unicorn-binance-websocket-api/unicorn_binance_websocket_api.html?highlight=binancewebsocketapimanager#unicorn_binance_websocket_api.manager.BinanceWebSocketApiManager).

Use [`pop_stream_signal_from_stream_signal_buffer()`](https://lucit-systems-and-development.github.io/unicorn-binance-websocket-api/unicorn_binance_websocket_api.html?highlight=pop_stream_signal_from_stream_signal_buffer#unicorn_binance_websocket_api.manager.BinanceWebSocketApiManager.pop_stream_signal_from_stream_signal_buffer) to pick up signals!

| Type | Info |
| ---- | ---- |
| CONNECT | This signal informs about a successful connection establishment. |
| DISCONNECT | This signal informs about a disconnect and also includes the last received data record. `last_received_data_record` can contain the last record or `None` | 
| FIRST_RECEIVED_DATA | This signal informs about the first received data record. |

Its possible to use a callback function instead of the `stream_signal_buffer`. Just provide the parameter [`process_stream_signals`](https://github.com/LUCIT-Systems-and-Development/unicorn-binance-websocket-api/blob/master/example_stream_signals_callback.py) to [`BinanceWebSocketApiManager()`](https://lucit-systems-and-development.github.io/unicorn-binance-websocket-api/unicorn_binance_websocket_api.html?highlight=binancewebsocketapimanager#unicorn_binance_websocket_api.manager.BinanceWebSocketApiManager) or [`create_stream()`](https://unicorn-binance-websocket-api.docs.lucit.tech/unicorn_binance_websocket_api.html#unicorn_binance_websocket_api.manager.BinanceWebSocketApiManager.create_stream).

## Examples
- [example_streams_signals.py](https://github.com/LUCIT-Systems-and-Development/unicorn-binance-websocket-api/blob/master/example_stream_signals.py)
- [example_streams_signals_callback.py](https://github.com/LUCIT-Systems-and-Development/unicorn-binance-websocket-api/blob/master/example_stream_signals_callback.py)