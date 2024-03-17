[Stream signals](https://github.com/LUCIT-Systems-and-Development/unicorn-binance-websocket-api/wiki/%60stream_signals%60) are a way of being informed about changes in the status of your streams.

Activate signals with [`enable_stream_signal_buffer`](https://lucit-systems-and-development.github.io/unicorn-binance-websocket-api/unicorn_binance_websocket_api.html?highlight=enable_stream_signal_buffer#module-unicorn_binance_websocket_api.manager) parameter of [`BinanceWebSocketApiManager()`](https://lucit-systems-and-development.github.io/unicorn-binance-websocket-api/unicorn_binance_websocket_api.html?highlight=binancewebsocketapimanager#unicorn_binance_websocket_api.manager.BinanceWebSocketApiManager).

Use [`pop_stream_signal_from_stream_signal_buffer()`](https://lucit-systems-and-development.github.io/unicorn-binance-websocket-api/unicorn_binance_websocket_api.html?highlight=pop_stream_signal_from_stream_signal_buffer#unicorn_binance_websocket_api.manager.BinanceWebSocketApiManager.pop_stream_signal_from_stream_signal_buffer) to pick up signals!

Its possible to use a callback function instead of the `stream_signal_buffer`. Just provide a function to the parameter `process_stream_signals` within the [`BinanceWebSocketApiManager()`](https://lucit-systems-and-development.github.io/unicorn-binance-websocket-api/unicorn_binance_websocket_api.html?highlight=binancewebsocketapimanager#unicorn_binance_websocket_api.manager.BinanceWebSocketApiManager) call.

## Example files
- [example_streams_signals.py](https://github.com/LUCIT-Systems-and-Development/unicorn-binance-websocket-api/blob/master/example_stream_signals.py)
- [example_streams_signals_callback.py](https://github.com/LUCIT-Systems-and-Development/unicorn-binance-websocket-api/blob/master/example_stream_signals_callback.py)