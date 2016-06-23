This is a list of applications using Huxley and some extra example code.

# Python
- [Train Disruption Indicator with a Blinky Tape RGB LED Strip and Raspberry Pi](https://unop.uk/dev/train-disruption-indicator-with-a-blinky-tape-rgb-led-strip-and-raspberry-pi/) by [James Singleton](https://github.com/jpsingleton)
- [UK Station Live Arrivals and Departures](https://github.com/OliPicard/UKStationLive) by [Oli Picard](https://github.com/OliPicard)

# JavaScript
- [InstaBail](https://instabail.uk/): An app to help you instantly bail on your mates.

- Example code (paste this into your web console <kbd>F12</kbd>):
```javascript
var r = new XMLHttpRequest();
r.open("GET", "https://huxley.apphb.com/all/stp/from/bxs/1?accessToken=DA1C7740-9DA0-11E4-80E6-A920340000B1", true);
r.onreadystatechange = function () {
    if (r.readyState != 4 || r.status != 200) return;
    var resp = JSON.parse(r.response);
    if (resp.trainServices && resp.trainServices.length > 0) {
        alert("The next train to arrive at " + resp.locationName + " from " + resp.filterLocationName + " will get in at " + resp.trainServices[0].sta);
    } else {
        alert("Sorry, no trains from " + resp.filterLocationName + " arriving soon");
    }
};
r.send();
```

# Pebble
- [Commuter Bliss UK](https://github.com/stevenblair/commuter-bliss-uk) by [Steven Blair](http://personal.strath.ac.uk/steven.m.blair/)
- ??? (in development) by Mike Wilson

# Ruby (on Rails)
 - [Traintrack](https://www.traintrack.io) by [Jalada](https://github.com/jalada), a dashboard for commuters.
