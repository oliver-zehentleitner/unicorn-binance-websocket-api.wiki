Every received data record gets added to the `stream_buffer` stack/pipe (based on [`deque()`](https://docs.python.org/3/library/collections.html#collections.deque)) and you can pick up the oldest or latest entry via [`pop_stream_data_from_stream_buffer(mode='FIFO')`](https://lucit-systems-and-development.github.io/unicorn-binance-websocket-api/unicorn_binance_websocket_api.html?highlight=stream_buffer#unicorn_binance_websocket_api.manager.BinanceWebSocketApiManager.pop_stream_data_from_stream_buffer) or 
[`pop_stream_data_from_stream_buffer(mode='LIFO')`](https://lucit-systems-and-development.github.io/unicorn-binance-websocket-api/unicorn_binance_websocket_api.html?highlight=stream_buffer#unicorn_binance_websocket_api.manager.BinanceWebSocketApiManager.pop_stream_data_from_stream_buffer).

To limit the `stream_buffer` to a max length use the parameter `stream_buffer_maxlen` of `BinanceWebSocketApiManager()` or `create_stream()`.

You can use one `stream_buffer` for all streams or you can use individual and shared buffers for specific streams. All you have to do is to provide a `stream_buffer_name` to [`create_stream()`](https://lucit-systems-and-development.github.io/unicorn-binance-websocket-api/unicorn_binance_websocket_api.html?highlight=stream_buffer_name#unicorn_binance_websocket_api.manager.BinanceWebSocketApiManager.create_stream). 
 
If you get errors during processing the received data, for example the database is down and throws an exception, you can put the data back to the `stream_buffer` with [`add_to_stream_buffer()`](https://lucit-systems-and-development.github.io/unicorn-binance-websocket-api/unicorn_binance_websocket_api.html?highlight=stream_buffer#unicorn_binance_websocket_api.manager.BinanceWebSocketApiManager.add_to_stream_buffer) and reprocess it later again.

To observe the `stream_buffer` use [`get_stream_buffer_byte_size()`](https://lucit-systems-and-development.github.io/unicorn-binance-websocket-api/unicorn_binance_websocket_api.html?highlight=stream_buffer#unicorn_binance_websocket_api.manager.BinanceWebSocketApiManager.get_stream_buffer_byte_size) and [`get_stream_buffer_length()`](https://lucit-systems-and-development.github.io/unicorn-binance-websocket-api/unicorn_binance_websocket_api.html?highlight=stream_buffer#unicorn_binance_websocket_api.manager.BinanceWebSocketApiManager.get_stream_buffer_byte_size).

Reset/clear a `stream_buffer` with [`clear_stream_buffer()`](https://unicorn-binance-websocket-api.docs.lucit.tech/unicorn_binance_websocket_api.html#unicorn_binance_websocket_api.manager.BinanceWebSocketApiManager.clear_stream_buffer)

It is possible to replace the `stream_buffer` with a custom [`callback function`](https://unicorn-binance-websocket-api.docs.lucit.tech/readme.html#or-with-a-callback-function-just-do). 

## Examples
- [example_stream_buffer.py](https://github.com/LUCIT-Systems-and-Development/unicorn-binance-websocket-api/blob/master/examples/_archive/example_stream_buffer.py)
- [example_stream_buffer_extended.py](https://github.com/LUCIT-Systems-and-Development/unicorn-binance-websocket-api/blob/master/examples/_archive/example_stream_buffer_extended.py)
- [example_stream_buffer_fifo-lifo.py](https://github.com/LUCIT-Systems-and-Development/unicorn-binance-websocket-api/blob/master/examples/_archive/example_stream_buffer_fifo-lifo.py)   