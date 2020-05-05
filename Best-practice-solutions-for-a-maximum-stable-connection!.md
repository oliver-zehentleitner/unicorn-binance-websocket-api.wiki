Here we collect all informations that help to build stable websocket connections to Binance.

- Dont mix up stream channels too much. Even if Binance and UNICORN Binance Websocket API are supporting it, those streams are not as stable as one-channel-streams. 
- Use the `stream_buffer`, instead of the `process_stream_data` callback functions.