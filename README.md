# Chromatic Engine · Triad Explorer · Names

A live dial on a 26-letter wheel. Every pair of bodies shown on the dial forms a triad with Polaris, which sits above 0° as the third point.

Two buttons at the top open the videos "The Story Behind the Chromatic Engine" and "How to Use the Engine".

The tabs below them choose the engine form. The page opens on Sun & Moon:

- **Sun & Moon:** the Sun and the Moon.
- **Mercury & Venus:** Mercury and Venus.
- **Triad Explorer:** choose any two bodies: the Sun, Moon, Mercury, Venus, Mars, Jupiter, Saturn, Uranus, Neptune and Pluto, the True Node (the Moon's ascending node, from its true orbit), or the fixed stars Algol, Sirius, Arcturus, Vega, Capella, Rigel, Betelgeuse, Aldebaran, Antares, Spica, Regulus, Fomalhaut, the Pleiades, the Galactic Center (Sagittarius A*) and Morech (the Morech wheel).

Every body is placed by its actual compass bearing (azimuth) from your chosen location, measured clockwise from true north. Fixed stars start from their J2000 catalog positions, adjusted to the current date. The page remembers the last tab used. To open a specific pair directly, add it to the end of the link, for example `#explore-mars-saturn`, or `#mercven` for Mercury & Venus.

## Features

- **Morech wheel:** choosing Morech in the Triad Explorer adds an outer ring around the degree circle, numbered 1–360 in the geocentric tropical frame: degree 1 (Morech) is the first degree of Aries, and degree 360 (Boria) the last degree of Pisces. The card at 90° (the middle of letter G) shows the Ascendant, the tropical degree rising on the eastern horizon at your location, with its wheel degree and name. It matches the Ascendant (AC) on the Astrodienst (astro.com) chart of the moment, checked for Richmond, VA on Dec 31, 2026 at 11:01:54 AM (AC 18°46′48″ Pisces; engine 18°46′50″). The ring turns so that degree sits at G. The star Sheratan (β Arietis) is marked as a small dot on the ring, at about degree 35.

- **Sun names:** whenever the Sun is on the dial, the name for its current degree appears inside the Sun's lit letter box and on the Sun card. There are 45 names, each covering 8°, from Algenib (1–8°) around to Markab (353–360°).
- **Lunar stations:** whenever the Moon is on the dial, the name of its current lunar station appears inside the Moon's lit letter box (on the outer side) and on the Moon card. The 28 stations divide the wheel into equal segments of 12°51′26″, starting at 0° with Al-Sharatain and ending with Batn al-Hut.
- **Mercury names:** whenever Mercury is on the dial, the name for its current degree appears inside Mercury's lit letter box and on its card. There are 72 names, each covering 5°, starting at 0° with Vehuiah and ending with Mumiah at 355–360°.
- **Jupiter names:** whenever Jupiter is on the dial, the name for its current position appears inside Jupiter's lit letter box and on its card. There are 12 names, each covering 30°, starting at Polaris (0°) with Malchjdael and ending with Jophaniel at 330–360°.
- **Saturn names:** whenever Saturn is on the dial, the name for its current position appears inside Saturn's lit letter box and on its card. There are 5 names, each covering 72°, starting at Polaris (0°): Agiel (0–72°), Arathron (72–144°), Cassiel (144–216°), Machatan (216–288°) and Uriel (288–360°).
- **Mars names (Martian Beings):** whenever Mars is on the dial, the name for its current position appears inside Mars's lit letter box and on its card. There are 36 names, each covering 10°, starting at Polaris (0°) with Rarum and ending with Odorom at 350–360°.

- **Horizon circle:** a green circle around the Earth marks the horizon. A body outside the circle is above the horizon, and the farther out it sits, the higher it is in the sky. A body inside the circle is below the horizon and is shown dimmer. Faint rings mark +30° and +60° above the horizon and −30° and −60° below it.

- **Letters and cards:** each body's letter, exact degree and height above or below the horizon. In Sun & Moon, the Moon card also names the phase.
- **Midpoint:** a green diamond on the degree ring, halfway between the two bodies along the shorter way around, with its own card.
- **Location:** enter latitude and longitude, or press "Use my current location" to fill them in from your device.
- **Find a Time:** finds when any body or star will reach a chosen letter or degree, with a "Show on dial" button for each result.
- **Sky Tones:** soft ambient music made from the dial. The first body's letter sets the key, the second body's letter sets where the bell chimes play, and the midpoint adds a middle tone. Press "Play sky tones" to start it, since browsers need a click before a page can play sound.

## Running it

Open `index.html` in any web browser. The whole app is in that one file.

The sky calculator is built into the page, so it works without an outside website. If the built-in copy ever fails to start, the page loads the same version from jsDelivr as a backup.

The Builder's Notes section works only when the page is opened in Claude. Everywhere else, the rest of the app works normally.

## Credits

Build number 0_32. Created by Khalil Shabazz, assembled by Claude.

Sky calculator: [Astronomy Engine](https://github.com/cosinekitty/astronomy) 2.1.19 by Don Cross, MIT License. Its license notice is kept inside `index.html`.
