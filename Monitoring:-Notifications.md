# Notifications architecture

 Notifications are part of monitoring that is run after each data collection cycle. It's configurable mechanism to check if metrics values are within allowed value range, and if not, send notification to designated receivers (registered users or external emails).


## Data model

 Notification mechanism is composed of several classes, responsible for different aspects:

 * High-level configuration: ``NotificationCheck``:
  
  Keeps general description, list of metric check definition, send grace period configuration and last send marker, list of users to which notification should be delivered (in helper table, ``NotificationReceiver`` class).

 * Per-metric definition: ``MetricNotificationDefinition``:
  
  Keeps per-metric-per-check configuration: name of metric, min, max values allowed for user, check type (if value should be below or above given threshold, or should last read be not older than specific period from metric check), additional scope for check (resource, label, ows service - this part is partially implemented). Definition object is created from ``NotificationCheck.user_tresholds`` data, and is used to generate validation form. Note, that one ``NotificationCheck`` can have several definition items, for set of different metrics. Definition rows are created when ``NotificationCheck`` is created, or updated.

 * Per-metric check configuration: ``MetricNotificationCheck``

 Keeps per-metric-per-check configuration: metric and threshold values. It is created after user submits configuration form for specific notification.

## Workflow

 Notifications are checked after each collection/processing period in collection script, by calling ``CollectorAPI.emit_notifications(for_timestamp)``. This will do following:
 
 * get all notifications,
 * for each notification, will get all notification checks
 * for each notification check, it will get metric valid for given timestamp and check if value matches given criteria
 * each check can raise exception, which will be captured in caller, and for each notification, list of errors will be returned
 * based on list of notifications and errors, alerts will be generated and send to users, unless last delivery was before grace period is finished.

 Additionally, notifications expose ``/monitoring/api/status/`` [status endpoint](#StatusAPI), which will show errors detected at the moment of request.

# Web API

## Notification creation

This call allows to create new notification:

```
POST /monitoring/api/notifications/config/

name=Name of notification (geonode doesn't work)
description=This will check if geonode is serving any data
emails=
user_thresholds=
```

Payload elements:
 * ``name``, ``description`` are values visible for user
 * ``emails`` is a list of emails, however, it is encoded to a string, where each email is in new line:
   ```
   email1@test.com
   email2@test.com
   ```
 * ``user_thresholds`` is a json encoded list of per-metric-per-check configurations. Each element of list should be a 10-elemnt list, containing:
   * name of metric
   * field check option (one of three values: ``min_value``, ``max_value`` or ``max_timeout``)
   * flag, if metric check can use service
   * flag, if metric check can use resource
   * flag, if metric check can use label
   * flag, if metric check can use ows service
   * minimum value for user input (no minimum check if None)
   * maximum value for user input (no maximum check if None)
   * steps count is a number of steps to generate for user input, so user can select value from select list instead of typing. This will have effect only if both min and max values are also provided
   Sample payload for ``user_thresholds``:
    ```
        [('request.count', 'min_value', False, False, False, False, 0, 100, None, "Min number of request"),
         ('request.count', 'max_value', False, False, False, False, 1000, None, None, "Max number of request"),
        ]
    ```

Response is a serialized ``NotificationCheck`` wrapped with standard response envelope (status, errors etc). Actual data is in ``data`` key. If processing failed, for example because of form validation errors, response will be non-200 OK, and ``errors`` key will be populated.

```
{
  "status": "ok",
  "errors": {},
  "data": {
    "grace_period": {
      "seconds": 600,
      "class": "datetime.timedelta"
    },
    "last_send": null,
    "description": "more test",
    "user_threshold": {
      "233": {
        "max": 100,
        "metric": "request.count",
        "steps": null,
        "description": "Min number of request",
        "min": 0
      },
      "234": {
        "max": null,
        "metric": "request.count",
        "steps": null,
        "description": "Max number of request",
        "min": 1000
      }
    },
    "id": 257,
    "name": "test"
  },
  "success": true
}
```

