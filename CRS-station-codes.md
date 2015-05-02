You can use CRS (Computer Reservation System) station codes or station names when requesting data from the Huxley API. There is also an endpoint to retrieve all CRS codes or a subset based on a query.

To get all CRS codes use this URL (or one on any Huxley instance):
- https://huxley.apphb.com/crs

To query for CRS codes based on station name use a URL like this:
- https://huxley.apphb.com/crs/clapham

Which returns this:
```javascript
[
  {
    "stationName": "Clapham High Street",
    "crsCode": "CLP"
  },
  {
    "stationName": "Clapham Junction",
    "crsCode": "CLJ"
  },
  {
    "stationName": "Clapham (North Yorkshire)",
    "crsCode": "CPY"
  }
]
```

Or a URL like this:
- https://huxley.apphb.com/crs/le-

Which returns this:
```javascript
[
  {
    "stationName": "Chapel-en-le-Frith",
    "crsCode": "CEF"
  },
  {
    "stationName": "Chester-le-Street",
    "crsCode": "CLS"
  },
  {
    "stationName": "Newton-le-Willows",
    "crsCode": "NLW"
  },
  {
    "stationName": "Poulton-le-Fylde",
    "crsCode": "PFY"
  },
  {
    "stationName": "Stanford-le-Hope",
    "crsCode": "SFO"
  },
  {
    "stationName": "Thorpe-le-Soken",
    "crsCode": "TLS"
  }
]
```

There is also the embedded CSV file which is searchable on GitHub:
- https://github.com/jpsingleton/Huxley/blob/master/src/Huxley/RailReferences.csv

Contains public sector information licensed under the Open Government Licence v3.0. 