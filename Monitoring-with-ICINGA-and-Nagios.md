# check_unicorn_monitoring_api

[ICINGA](https://icinga.com)/Nagios check_command '[check_unicorn_monitoring_api](https://exchange.icinga.com/bithon/check_unicorn_monitoring_api)' for the UNICORN Monitoring Rest API.

Requirements are listed in [requirements.txt](https://github.com/unicorn-data-analysis/check_unicorn_monitoring_api/blob/master/requirements.txt)

This command is written in python 3 and depends on the UNICORN Monitoring Rest API service of
- [UNICORN Binance WebSocket API](https://github.com/unicorn-data-analysis/unicorn-binance-websocket-api)

Run `./check_unicorn_monitoring_api -h` for further information!

Download the latest stable release from https://exchange.icinga.com/bithon/check_unicorn_monitoring_api/releases

Read the [Howto: Monitoring UNICORN Binance WebSocket API Manager with ICINGA2](https://www.unicorn-data.com/blog/article-details/howto-monitoring-unicorn-binance-websocket-api-manager-with-icinga2.html) to learn, how you can connect your application with ICINGA2

## Monitoring
### Status
OK, WARNING, CRITICAL or UNKOWN
- WARNING: on restarts, available updates (UNICORN Binance WebSocket API and UnicornFy)
- CRITICAL: crashed streams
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
