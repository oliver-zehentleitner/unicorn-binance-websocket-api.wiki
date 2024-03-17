Receive signals about changes in the status of your stream.

| Type | Info |
| ---- | ---- |
| CONNECT | This signal informs about a successful connection establishment. |
| DISCONNECT | This signal informs about a disconnect and also includes the last received data record. `last_received_data_record` can contain the last record or `None` | 
| FIRST_RECEIVED_DATA | This signal informs about the first received data record. |
| STREAM_UNREPAIRABLE| This signal informs about the first received data record. |