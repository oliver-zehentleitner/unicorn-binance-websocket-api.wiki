[Stream signals](https://github.com/LUCIT-Systems-and-Development/unicorn-binance-websocket-api/wiki/%60stream_signals%60) are a way of being informed about changes in the status of your streams.

Its possible to use a callback function instead of the [`stream_signal_buffer`](https://github.com/LUCIT-Systems-and-Development/unicorn-binance-websocket-api/wiki/%60stream_signal_buffer%60). Just provide a function to the parameter `process_stream_signals` within the [`BinanceWebSocketApiManager()`](https://lucit-systems-and-development.github.io/unicorn-binance-websocket-api/unicorn_binance_websocket_api.html?highlight=binancewebsocketapimanager#unicorn_binance_websocket_api.manager.BinanceWebSocketApiManager) call and activate signals with [`enable_stream_signal_buffer`](https://lucit-systems-and-development.github.io/unicorn-binance-websocket-api/unicorn_binance_websocket_api.html?highlight=enable_stream_signal_buffer#module-unicorn_binance_websocket_api.manager) parameter of [`BinanceWebSocketApiManager()`](https://lucit-systems-and-development.github.io/unicorn-binance-websocket-api/unicorn_binance_websocket_api.html?highlight=binancewebsocketapimanager#unicorn_binance_websocket_api.manager.BinanceWebSocketApiManager).

Example function for `process_stream_signals`:
````
def processing_of_stream_signals(signal_type=False, stream_id=False, data_record=False, error_msg=None):
    print(f"Received stream signal: {signal_type} - {stream_id} - {data_record} - {error_msg}")
````

## Example files
- [example_streams_signals.py](https://github.com/LUCIT-Systems-and-Development/unicorn-binance-websocket-api/blob/master/example_stream_signals.py)
- [example_streams_signals_callback.py](https://github.com/LUCIT-Systems-and-Development/unicorn-binance-websocket-api/blob/master/example_stream_signals_callback.py)