## Description
With `binance_websocket_api_manager.start_monitoring_api()` you can start a restful API service ([example_monitoring.py](https://github.com/unicorn-data-analysis/unicorn-binance-websocket-api/blob/master/example_monitoring.py)) on http://127.0.0.1:64201/status/icinga/ to report the status of the UNICORN Binance WebSocket API Manager to a monitoring system inclusive performance metrics. The check_command has the opportunity to send its version to the monitoring API via http://127.0.0.1:64201/status/icinga/0.0.1 to provide update infos.

The [ICINGA](https://icinga.com)/[Nagios](https://www.nagios.com) check_command '[check_unicorn_monitoring_api.py](https://github.com/unicorn-data-analysis/check_unicorn_monitoring_api)' for the UNICORN Monitoring API can connect to this restful API service, collect the data and deliver it to the ICINGA/Nagios system.

Read the [Howto: Monitoring UNICORN Binance WebSocket API Manager with ICINGA2](https://www.unicorn-data.com/blog/article-details/howto-monitoring-unicorn-binance-websocket-api-manager-with-icinga2.html) to learn, how you can connect your application with ICINGA2.

## Technical
### Status
OK, WARNING, CRITICAL or UNKOWN
- WARNING: 
    - restarts_last_hour_of_stream_x >= 3
    - available updates 
        - [UNICORN Binance WebSocket API](https://github.com/unicorn-data-analysis/unicorn-binance-websocket-api)
        - [UnicornFy](https://github.com/unicorn-data-analysis/unicorn_fy)
        - [check_unicorn_monitoring_api.py](https://github.com/unicorn-data-analysis/check_unicorn_monitoring_api)'
- CRITICAL: 
    - restarts_last_hour_of_stream_x >= 10
    - crashed streams
- UNKOWN: the check_command is not able to connect to the monitoring API services

### Perfdata
- average receives per second since last status check
- average speed per second since last status check
- total received bytes since start
- total received length since start
- stream_buffer length
- stream_buffer items
- reconnects
- uptime

![icinga2-demo](https://s3.gifyu.com/images/icinga2-unicorn_binance_websocket_api.png)

## Parameter
Use `binance_websocket_api_manager.start_monitoring_api(warn_on_update=False)` to disable the WARNING status on 
available updates.
