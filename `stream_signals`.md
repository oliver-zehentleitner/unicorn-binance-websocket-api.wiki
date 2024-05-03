Receive signals about changes in the status of your stream with the [`stream_signal_buffer`](https://github.com/LUCIT-Systems-and-Development/unicorn-binance-websocket-api/wiki/%60stream_signal_buffer%60) or with an [event-based callback function](https://github.com/LUCIT-Systems-and-Development/unicorn-binance-websocket-api/wiki/%60stream_signals%60-callback).

| Type | Info |
| ---- | ---- |
| CONNECT | This signal informs about a successful connection establishment. |
| DISCONNECT | This signal informs about a disconnect and also includes the last received data record. `last_received_data_record` can contain the last record or `None`. | 
| FIRST_RECEIVED_DATA | This signal informs about the first received data record. `first_received_data_record` contains the first received record. |
| STOP | This signal informs about the stop of the stream. |
| STREAM_UNREPAIRABLE| This signal informs you when a stream cannot be restarted, e.g. an invalid API key or an exception within your provided [`process_asyncio_queue`-coroutine](https://github.com/LUCIT-Systems-and-Development/unicorn-binance-websocket-api?tab=readme-ov-file#or-await-the-webstream-data-in-an-asyncio-coroutine). Attention: This signal is NOT sent if there is no network connection, as soon as the Internet connection is re-established, the stream automatically reconnects. `error_msg` contains the full error message. |