# Delays

The **delays** API endpoint performs calculations server side to easily let you know with a simple response if there are problems on a particular route. It checks if trains are `Delayed`, `Cancelled` or more than 5 minutes late (configurable in the `Web.config` file). It also checks if there are no trains and rail replacement buses instead or if there are any National Rail Communication Centre (NRCC) disruption messages.

### URL Format
[`/delays/{CRS|StationName}/{filterType}/{filterCRS|StationName}/{numRows}/{times}?accessToken={Your GUID token}`](https://huxley.apphb.com/delays/gtw/to/lon/50?accessToken=)

As with the other endpoints, you can use a CRS code or station name as the location and/or filter location.
Also, this endpoint will accept `LON` or `London` as a filter CRS to find trains going to or coming from any London terminal.

Additionally, you can also pass in a single or comma separated list of 24 hour train times to filter on.
_If times are provided then Darwin will only be queried from 2 hours before to one hour after each train._

## Examples
- [`/delays/gtw/to/clj/25`](https://huxley.apphb.com/delays/gtw/to/clj/25?accessToken=)
- [`/delays/balham/to/clj/25`](https://huxley.apphb.com/delays/balham/to/clj/25?accessToken=)
- [`/delays/gtw/to/london/25`](https://huxley.apphb.com/delays/gtw/to/london/25?accessToken=)
- [`/delays/east croydon/to/london victoria/50`](https://huxley.apphb.com/delays/east croydon/to/london victoria/50?accessToken=)
- [`/delays/btn/to/london victoria/50/0729`](https://huxley.apphb.com/delays/btn/to/london victoria/50/0729?accessToken=)
- [`/delays/btn/to/london/50/0729,0744,0748`](https://huxley.apphb.com/delays/btn/to/london/50/0729,0744,0748?accessToken=)

**Sample Response:**
```javascript
{
  "generatedAt": "2015-04-24T14:59:29.6198809+01:00",
  "locationName": "Gatwick Airport",
  "crs": "GTW",
  "filterLocationName": "London",
  "filtercrs": "LON",
  "delays": true,
  "totalTrainsDelayed": 8,
  "totalDelayMinutes": 4,
  "totalTrains": 20
}
```

