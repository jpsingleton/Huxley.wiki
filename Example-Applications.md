This is a list of applications using Huxley and some extra example code.

# Python
- [Raspberry Pi & Blinky Tape (RGB LED strip) Train Delays Alerter](https://github.com/Blinkinlabs/BlinkyTape_Python/blob/master/Huxley_UK_Rail_Station_Delays.py) by [James Singleton](https://github.com/jpsingleton)
- [UK Station Live Arrivals and Departures](https://github.com/OliPicard/UKStationLive) by [Oli Picard](https://github.com/OliPicard)
- Pebble watch face (in development) by Mike Wilson

# JavaScript
Paste this into your web console <kbd>F12</kbd>:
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