# Mission to Mars

> **From a thrown ball to a real launch window.**
> An interactive orbital-mechanics lab that runs in your browser. You start by throwing a ball, and by the end you're planning a real Earth–Mars mission.

**Live:** https://mission-to-mars-abhijeet.vercel.app

[![Mission to Mars: the opening screen, with Earth hanging in space](docs/screenshot.webp)](https://mission-to-mars-abhijeet.vercel.app)

*"You don't aim at Mars. You aim at where Mars will be."*

---

## The journey

The app builds spaceflight up one idea at a time. Each idea is a hands-on experiment, not a slideshow.

1. **Why does a thrown ball fall?** Newton's cannonball on an airless Earth with a 150 km mountain. Slide the launch speed up until the ground curves away as fast as the ball falls. That's an orbit: *every orbit is a throw that misses.*
2. **Planets speed up when they dive toward the Sun.** Kepler's laws, live. Change how stretched the orbit is (eccentricity) and watch equal-area slices sweep past.
3. **A rocket is mostly a fuel tank that learned to fly.** The rocket equation and engine efficiency (Isp), and why staging (throwing away empty tanks) makes spaceflight possible at all. Switch between one, two and three stages.
4. **Hohmann transfer.** The ellipse that just touches both Earth's and Mars' orbits: the cheapest simple way between two planets.
5. **The porkchop plot.** A real launch-date × flight-time map of launch energy (C3), solved with a Lambert solver for any range from 1800 to 2050. A launch window isn't a single day. It's an island on this map, a few weeks wide.
6. **Is Mars' door open right now?** The app checks today's date against the windows it finds, and you can jump to the 2020 window used by Hope, Tianwen-1 and Perseverance.

## Plan your own mission

Pick a spot on the porkchop plot and you get a **Mission Brief**: launch energy, days in transit, the burn to leave Earth orbit and the burn to enter Mars orbit. Your engine choice carries through to the brief. You can replay the flight, save the brief as an image, or copy a link to that exact mission.

## Mission Control Checks

Nothing in the app is a pre-recorded animation. Six self-tests run the same physics code on your device and report what they measure: energy and angular-momentum drift, Kepler's-equation residual, and how far the Lambert solutions miss Mars at arrival.

## Honest about its limits

Every model says what it leaves out. Examples: circular, coplanar planet orbits for the Hohmann view; patched conics with instant burns; no atmosphere, Moon or launch-to-orbit phase. There's also a "For engineers" view with the equations behind each model.

## Run it locally

It's a single self-contained `index.html`, with fonts and code built in. Clone the repo and open the file in any modern browser. There's no build step and nothing to install.

## Credits

**Mission architect: [Abhijeet Prasad](https://github.com/abhijeet12905-ctrl)**

## License

[MIT](LICENSE) © 2026 Abhijeet Prasad
