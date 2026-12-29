# Chromatic Engine · Triad Explorer · Horizon

A live dial on a 26-letter wheel. Every pair of bodies shown on the dial forms a triad with Polaris, which sits above 0° as the third point.

The tabs at the top choose the engine form:

- **Sun & Moon:** the Sun and the Moon.
- **Mercury & Venus:** Mercury and Venus.
- **Triad Explorer:** choose any two bodies: the Sun, Moon, Mercury, Venus, Mars, Jupiter, Saturn, Uranus, Neptune and Pluto, the True Node (the Moon's ascending node, from its true orbit), or the fixed stars Algol, Sirius, Arcturus, Vega, Capella, Rigel, Betelgeuse, Aldebaran, Antares, Spica, Regulus, Fomalhaut, the Pleiades and the Galactic Center (Sagittarius A*).

Every body is placed by its actual compass bearing (azimuth) from your chosen location, measured clockwise from true north. Fixed stars start from their J2000 catalog positions, adjusted to the current date. The page always opens on Sun & Moon. To open a specific pair directly instead, add it to the end of the link, for example `#explore-venus-jupiter`, or `#mercven` for Mercury & Venus.

## Features

- **Sun names:** whenever the Sun is on the dial, the name for its current degree appears inside the Sun's lit letter box and on the Sun card. There are 45 names, each covering 8°, from Algenib (1–8°) around to Markab (353–360°).
- **Lunar stations:** whenever the Moon is on the dial, the name of its current lunar station appears inside the Moon's lit letter box (on the outer side) and on the Moon card. The 28 stations divide the wheel into equal segments of 12°51′26″, starting at 0° with Al-Sharatain and ending with Batn al-Hut.

- **Horizon circle:** a green circle around the Earth marks the horizon. A body outside the circle is above the horizon, and the farther out it sits, the higher it is in the sky. A body inside the circle is below the horizon and is shown dimmer. Faint rings mark +30° and +60° above the horizon and −30° and −60° below it.

- **Letters and cards:** each body's letter, exact degree and height above or below the horizon. In Sun & Moon, the Moon card also names the phase.
- **Midpoint:** a green diamond on the degree ring, halfway between the two bodies along the shorter way around, with its own card.
- **Location:** enter latitude and longitude, or press "Use my current location" to fill them in from your device.
- **Find a Time:** finds when any body or star will reach a chosen letter or degree, with a "Show on dial" button for each result.
- **Sky Tones:** soft ambient music made from the dial. The first body's letter sets the key, the second body's letter sets where the bell chimes play, and the midpoint adds a middle tone. Press "Play sky tones" to start it, since browsers need a click before a page can play sound.

- **The Story Behind the Chromatic Engine:** a link at the top of the page opens the narrated comic *The Empty Seat* as a [video on Google Drive](https://drive.google.com/file/d/1BwkhDYNp-UVELUfq8bAtpnBoFTamBZCO/view?usp=sharing), in a new tab.
- **How to Use the Engine:** a second link opens the illustrated guide *How to Find Your Star* as a [video on Google Drive](https://drive.google.com/file/d/1Z1Z3u7V1E3Hwy0YYX-7fR_XtUEwkLMxQ/view?usp=sharing), in a new tab.

## Running it

Open `index.html` in any web browser. The whole app is in that one file.

The sky calculator is built into the page, so it works without an outside website. If the built-in copy ever fails to start, the page loads the same version from jsDelivr as a backup.

The Builder's Notes section works only when the page is opened in Claude. Everywhere else, the rest of the app works normally.

## Credits

Build number 0_21. Created by Khalil Shabazz, assembled by Claude.

Sky calculator: [Astronomy Engine](https://github.com/cosinekitty/astronomy) 2.1.19 by Don Cross, MIT License. Its license notice is kept inside `index.html`.
