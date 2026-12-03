# 7. Dashboard design for small screens

The Echo Show 5 has a 960×480 display and little RAM. What worked for me:

## Don't duplicate what Kiosk Satellite already does

| Feature | Where it lives |
|---|---|
| Clock, weather | Kiosk Satellite screensaver |
| Calendar | Kiosk Satellite view (in Compass) |
| Cameras, intercom | Kiosk Satellite views |
| Timers, alarms | Quick Controls |
| Music | Now Playing / Music Library |
| **Room status & control** | **Home Assistant dashboard** |

So the HA dashboard only shows what Kiosk Satellite can't.

## Layout

- **No navbar.** With Compass you swipe between views – a navbar on every page wastes
  space on a 480 px high screen.
- **Main view = the room:** scenes as big buttons (e.g. Gaming, Movie, Bright, Off),
  lights with brightness sliders, one slim status row (temperature, humidity, window,
  heating).
- **Conditional hints only when relevant:** window open while heating, PC on with current
  power, low battery in the room.
- **Second view (swipe down):** climate – thermostat, 24 h temperature graph, blinds.

## Performance

- Avoid heavy cards with background images (big calendar or clock cards).
- Prefer lightweight card styles (I use Mushroom).
- Use a median/group sensor for room temperature instead of listing every sensor.
- Remove leftover entities from old kiosk apps (e.g. Fully Kiosk media players) after
  migrating.

Echo Dot (2nd gen)? → [chapter 8](08-echo-dot-2nd-gen.md)
