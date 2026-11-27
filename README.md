# GPS lap times vs circuit transponders

81 laps timed by a [GridCore](https://www.getgridcore.com) lap timer and by the circuit's own transponder system, one row per lap. Three cars, two tracks.

- **0.004 s** from the transponder in a Porsche 911 GT3 RS (3.7 ms standard deviation over 10 laps).
- **Half of all 81 laps are within 0.007 s** of the transponder, and 73 of them within 0.02 s.

Write-up: [How accurate is a GPS lap timer?](https://www.getgridcore.com/guides/gps-lap-timer-accuracy/)

## Results

Difference between GridCore and the transponder, standard deviation.

| Track | Car | Laps | SD (ms) | GridCore session | Official timing |
|---|---|--:|--:|---|---|
| Serres | Porsche 911 GT3 RS | 10 | 3.7 | [open](https://www.getgridcore.com/s/M5xNzZFrmurY-k8QKlC34g/session/serres-2026-11-07_08-51-26.ld/best-lap?device=gridcore-35230895) | [s-timing](https://s-timing.com/wp-content/uploads/timekeeps/LAPTIMES_07-11-26.html) · [saved copy](official-timing/serres-2026-11-07-porsche-911-gt3-rs.png) |
| A1 Motor Park | Praga R1T | 7 | 6.1 | | [Speedhive](https://speedhive.mylaps.com/sessions/13020567) · [saved copy](official-timing/a1-2026-10-24-praga-r1t.png) |
| Serres | McLaren | 47 | 11.4 | [open](https://www.getgridcore.com/s/XrG92t_uxN8ETkUJ7RXvRw/session/serres-2026-11-07_11-53-20.ld/best-lap?device=gridcore-35230895) | [s-timing](https://s-timing.com/wp-content/uploads/timekeeps/LAPTIMES_07-11-26.html) · [saved copy](official-timing/serres-2026-11-07-mclaren.png) |

`laps.csv` has every lap, including the stints not in this table.

## How it gets this close

- **The receiver.** A multi-constellation GNSS receiver at up to 25 Hz, reporting velocity along with position.
- **The crossing is calculated, not sampled.** GridCore takes the last position before the finish line and the first one after it, and uses position and velocity together to work out the moment the car crossed in between. The lap time is not limited to the GPS rate.
- **The line sits on the timing loop.** The virtual finish line is at the same place as the circuit's transponder loop, so both systems time the same crossing.

## Files

- `laps.csv`: the compared laps
- `official-timing/`: screenshots of the circuits' published lap times for these cars
- `excluded_laps.csv`: out laps and pit laps, with the reason each was left out

## Columns

| Column | Meaning |
|---|---|
| `transponder_s` | official lap time from the circuit's timing |
| `gridcore_s` | GridCore lap time |
| `diff_ms` | GridCore minus transponder |
| `gps_rate_hz` | rate the GPS was logged at |
| `unit` | which device did the timing |
| `lap_number_in_session` | the device's lap number; it keeps counting across stints |

Transponder times are from the circuits' public results (s-timing for Serres, Speedhive for A1). Screenshots of those results are saved in `official-timing/`.

Questions: hello@getgridcore.com
