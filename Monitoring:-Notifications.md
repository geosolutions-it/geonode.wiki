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




   