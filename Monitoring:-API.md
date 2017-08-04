# GeoNode Monitoring

## Overview

Geonode monitoring is an optional infrastructure for monitoring resource usage in GeoNode, accompanying GeoServer(s) and hosts on which each service is running. This is not full-fledge monitoring, like zabbix or nagios, rather a moderate size tool to diagnose deployment health. It will be used by users that mostly are not full-time sysops, so usage is simplified.

## API

Monitoring API exposes various data to monitoring client. 

API root URL is ``/monitoring/``, each path in this documentation is relative to that root.

#### Host

Host is a physical or virtualized instance, on which specific service (GeoNode or GeoServer) is running. This entity is not monitored, but it's used to group services by their deployment location. Hosts list is available in API in ``/api/hosts/`` endpoint:

```
GET /monitoring/api/hosts/

{
  "hosts": [
    {
      "ip": "127.0.0.1",
      "name": "localhost"
    }
  ]
}
```

While host is not monitored directly, some service types (and services of those types) are responsible for monitoring underlying host,hardware resources are monitored indirectly (no dedicated system-level agent is needed).

#### Service

Service is a name of monitored service. Services are configurable from admin interface, and exposed in API in ``/api/services/``:

```
GET /monitoring/api/services/

{
  "services": [
    {
      "name": "local-system",
      "last_check": "2017-08-03T13:33:26.674",
      "host": "localhost",
      "check_interval": 60,
      "type": "hostgeonode",
      "id": 3
    },
    {
      "name": "local-geoserver",
      "last_check": "2017-08-03T13:33:26.455",
      "host": "localhost",
      "check_interval": 60,
      "type": "geoserver",
      "id": 2
    },
    {
      "name": "local-geonode",
      "last_check": "2017-08-03T13:33:27.741",
      "host": "localhost",
      "check_interval": 60,
      "type": "geonode",
      "id": 1
    }
  ]
}
```

 Each service is described by properties:
 * ``name`` - unique name of service
 * ``type`` - service type name
 * ``host`` - host on which service is running
 * ``id`` - object id
 * ``last_check`` - timestamp with last check (data collection) on that service
 * ``check_interval`` - interval in seconds, how often data should be collected from this service.


#### Service type

Service type describes kind of services to which it's assigned. There are several service types available:

 * ``geonode`` - service is a GeoNode instance
 * ``geoserver`` - service is a GeoServer instance
 * ``hostgeonode`` - service is not an application, service is underlying host measured with GeoNode (see [Host](#Host))
 * ``hostserver`` - service is not an application, service is underlying host measured with GeoServer (see [Host](#Host))

#### Resource

Resource is an object that can be served by GeoNode or GeoServer. There are several resource types monitored:
 * layer
 * document
 * map

Resource can be served from either GeoNode or GeoServer. We don't check if specific resource actually exists, just keep list of items used and recorded for monitoring. Also, it won't show renames/copies/moves of the same resource. 

Resources list is available in ``/api/resources/`` endpoint:

```
GET /monitoring/api/resources/

{
  "resources": [
    {
      "type": "layer",
      "id": 13,
      "name": "unesco:Unesco_point"
    },
    {
      "type": "layer",
      "id": 7,
      "name": "geonode:test"
    },
    {
      "type": "layer",
      "id": 14,
      "name": "http://www.opengis.net/gml:GridCoverage"
    },
    {
      "type": "map",
      "id": 17,
      "name": "some map"
    },
}
```

Resource is described with following attributes:
 * ``id`` - numeric id of resource record in monitoring
 * ``type`` - type of resource
 * ``name`` - name of resource.

Resources list can be filtered with following query sting arguments:
 * ``metric_name`` - name of metric for which resources should be returned
 * ``valid_from`` - list resources that are available since that timestamp
 * ``valid_to`` - list resources that are available until that timestamp


Example:

```
GET /monitoring/api/resources/?resource_type=layer&metric_name=request.count&valid_from=2017-08-01

{
  "resources": [
    {
      "type": "layer",
      "id": 24,
      "name": "atlantis:landmarks"
    },
    {
      "type": "layer",
      "id": 2,
      "name": "topp:states"
    },
    {
      "type": "layer",
      "id": 22,
      "name": "atlantis:island"
    },
    {
      "type": "layer",
      "id": 23,
      "name": "atlantis:poi"
    },
    {
      "type": "layer",
      "id": 16,
      "name": "dissolveroad2"
    },
    {
      "type": "layer",
      "id": 21,
      "name": "atlantis:roads"
    }
  ]
}
```

#### OWS Service

OWS Service describes one of web service standard that are used in GeoNode and GeoServer to serve spatial data. Full list of OWS Services handled is available in ``/api/ows_services/`` endpoint:

```
GET /monitoring/api/ows_services/

{
  "ows_services": [
    {
      "name": "TMS"
    },
    {
      "name": "WMS-C"
    },
    {
      "name": "WMTS"
    },
    {
      "name": "WCS"
    },
    {
      "name": "WFS"
    },
    {
      "name": "WMS"
    },
    {
      "name": "WPS"
    },
    {
      "name": "other"
    },
    {
      "name": "all"
    }
  ]
}
```

#### Label

Label is a description of subset of metric data that is not described by resources (it's not served as logical data set). Things that can be described with label:
 * volume mount point.
 * network interface name.
 * request path
 * request method
 * response status code
 etc

 List of all labels recorded is available in ``/api/labels/`` endpoint:

```
GET /monitoring/api/labels/

{
  "labels": [
    {
      "id": 306,
      "name": "Other / Other / Python Requests 2.13"
    },
    {
      "id": 315,
      "name": "Kent"
    },
    {
      "id": 298,
      "name": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_12_5) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/59.0.3071.115 Safari/537.36"
    },
    {
      "id": 261,
      "name": "lo"
    },
    {
      "id": 331,
      "name": "PUT"
    },
    {
      "id": 334,
      "name": "Other / Other / Python Requests 2.18"
    }
    ]
}

```

Each metric data set will have at least one label attached. List of labels can be filtered with following query sting arguments:
 * ``metric_name`` - name of metric for which labels should be returned
 * ``valid_from`` - list labels that are available since that timestamp
 * ``valid_to`` - list labels that are available until that timestamp

Example:

```
GET /monitoring/api/labels/?metric_name=request.ua&valid_from=2017-08-05

{
  "labels": [
    {
      "id": 298,
      "name": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_12_5) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/59.0.3071.115 Safari/537.36"
    },
    {
      "id": 312,
      "name": "Java/1.8.0_131"
    },
    {
      "id": 293,
      "name": "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/36.0.1985.67 Safari/537.36"
    },
    {
      "id": 345,
      "name": "Mozilla/5.0 (Macintosh; Intel Mac OS X) AppleWebKit/538.1 (KHTML, like Gecko) PhantomJS/2.1.1 Safari/538.1"
    },
    ...
   ]
}
```

#### Metric name

Metric name is a semi-namespace description of what kind of data metric stores. Typical metric names:
``request.count``
``request.ip``
``response.size``
``response.status``

Each service type has a set of metrics available. Application-level services will have different metric set than host-level services. 

Full list of metrics is available in ``/api/metrics/`` endpoint. Returned list is not filterable. Sample response:

```
GET /monitoring/api/metrics/

{
  "metrics": [
    {
      "metrics": [
        {
          "type": "count",
          "name": "request.count",
          "unit": "Count"
        },
        {
          "type": "count",
          "name": "request.ip",
          "unit": "Count"
        },
        ...
      ],
      "service": "geonode"
    },
    { "service": "geoserver",
      "metrics": [..]
    }
}
```

Metrics are grouped by service. Each metric has following structure:

```
        {
          "type": "count",
          "name": "request.ip",
          "unit": "Count"
        }
```
where:
 * ``type`` is a metric data type (it can be count, value or rate). This is internal description of how to deal with aggregation of data for metric.
 * ``name`` name of metric
 * ``unit`` suggested Y-axis label, describing data units

