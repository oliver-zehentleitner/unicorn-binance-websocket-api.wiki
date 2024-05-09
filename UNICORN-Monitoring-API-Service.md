## Description
With `binance_websocket_api_manager.start_monitoring_api()` you can start a restful API service ([example_monitoring.py](https://github.com/LUCIT-Systems-and-Development/unicorn-binance-websocket-api/blob/master/example_monitoring.py)) on http://127.0.0.1:64201/status/icinga/ to report the status of the UNICORN Binance WebSocket API Manager to a monitoring system inclusive performance metrics. The check_command has the opportunity to send its version to the monitoring API via http://127.0.0.1:64201/status/icinga/0.1.0 to receive update infos.

The [ICINGA](https://icinga.com)/[Nagios](https://www.nagios.com) check_command '[check_lucit_collector.py](https://github.com/LUCIT-Systems-and-Development/check_lucit_collector.py)' for the UNICORN Monitoring API can connect to this restful API service, collect the data and deliver it to the ICINGA/Nagios system.

Read the [Howto: Monitoring UNICORN Binance WebSocket API Manager with ICINGA2](https://www.technopathy.club/2019/11/02/howto-monitoring-unicorn-binance-websocket-api-manager-with-icinga2/) to learn, how you can connect your application with ICINGA2.

[Module documentation](https://lucit-systems-and-development.github.io/unicorn-binance-websocket-api/unicorn_binance_websocket_api.html#module-unicorn_binance_websocket_api.unicorn_binance_websocket_api_restserver)

## Technical
### Status
OK, WARNING, CRITICAL or UNKOWN
- WARNING: 
    - restarts_last_hour_of_stream_x >= 3
    - available updates 
        - [UNICORN Binance WebSocket API](LUCIT-Systems-and-Development/unicorn-binance-websocket-api)
        - [UnicornFy](https://github.com/LUCIT-Systems-and-Development/unicorn_fy)
        - [check_lucit_collector.py](https://github.com/LUCIT-Systems-and-Development/check_lucit_collector.py)'
- CRITICAL: 
    - restarts_last_hour_of_stream_x >= 10
    - crashed streams
- UNKOWN: the check_command is not able to connect to the monitoring API services

### Perfdata
- average_receives_per_second
- current_receiving_speed_per_second
- total_received_length
- total_received_size
- stream_buffer_size
- stream_buffer_length
- reconnects
- uptime_days

![icinga2-demo](https://s3.gifyu.com/images/icinga2-unicorn_binance_websocket_api.png)

## Parameter
Use `manager.start_monitoring_api(warn_on_update=False)` to disable the WARNING status on 
available updates.

## Examples:
- [example_monitoring.py](https://github.com/LUCIT-Systems-and-Development/unicorn-binance-websocket-api/blob/master/examples/_archive/example_monitoring.py)