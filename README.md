<p align="center"><img src="img/lmt-go-icon-clean.png" width="96" height="96" alt="LMT GO icon"></p>

<h1 align="center">Lanka Metro Redesign</h1>

**A concept redesign of the website for Sri Lanka's Metro Bus.**

### 🔗 [View the live site](https://clickstoggled.github.io/lanka-metro-redesign/)

### 🎬 Watch the launch video

[![Same buses, new website: the current site flips to the redesign. Click to watch the 20-second launch video with sound](docs/video/launch-preview.gif)](https://clickstoggled.github.io/lanka-metro-redesign/docs/video/launch.mp4)

**[▶ Watch the launch video (20 s, with sound)](https://clickstoggled.github.io/lanka-metro-redesign/docs/video/launch.mp4)** · [Full before-and-after walkthrough (54 s)](https://clickstoggled.github.io/lanka-metro-redesign/docs/video/before-vs-after.mp4)

![The first screen: the headline, Plan a journey, the route line of stops and the LMT GO app on a live map](docs/screenshots/hero.png)

> **Unofficial concept.** This is a personal design project. It is not affiliated with or endorsed by
> Lanka Metro Transit. Their name, logo, the LMT GO app and the photographs belong to them
> ([lankametro.lk](https://lankametro.lk/en)). Lines, times and fares shown in the planner are sample data.

---

## The idea

Lanka Metro Transit runs air-conditioned, low-floor Metro Buses in Colombo, Kandy and Galle. Riders
find the next bus and buy tickets in the LMT GO app. This redesign rebuilds the public website around
the questions a rider actually has:

- **When is my bus coming?**
- **How do I get from here to there?**
- **How do I pay?**

It aims to answer all three on the first screen, with no menus to dig through.

## Goal

Public transport sites are often the weakest part of a good transport service: slow, crowded with
notices, and hard to use on a phone at a bus stop. The goal of this project is to show what a
Sri Lankan transit site could feel like if it were built with the same care as a modern product site:

1. **Rider first:** plan a trip, see the next bus and learn how to pay, all within a thumb's reach.
2. **Made for Sri Lanka:** the cities and stops riders know, three languages in the header (English,
   Sinhala and Tamil), and payment with the debit card people already carry.
3. **Fast and light:** one HTML file with no framework and no build step, so it loads quickly on mobile data.
4. **A small amount of delight:** motion that explains something, never motion for its own sake.

Next steps would be connecting the planner and the live map to the real LMT route feed, completing the
Sinhala and Tamil versions, and testing the design with riders.

## What's on the page

| | |
|---|---|
| ![Journey planner over a photo of the Metro Bus interior](docs/screenshots/planner.png) | ![The bus: climate control, low floor ramp, Wi-Fi and CCTV beside a photo of the fleet](docs/screenshots/bus.png) |
| **Plan a journey:** pick two stops and get the lines, where to change, the next departure and the fare. | **The bus:** what's on board, beside real photographs of the fleet. |
| ![Pay by debit card or QR ticket](docs/screenshots/pay.png) | ![Six commitments to every rider](docs/screenshots/promise.png) |
| **Fares and cards:** tap a debit card or show a QR ticket from LMT GO, with the real Play Store QR code. | **Six commitments:** a scroll-driven card deal through the service promises. |

<p align="center"><img src="docs/screenshots/mobile.png" width="320" alt="The first screen on a phone"></p>

### Details worth a look

- **The route line:** the places the Metro Bus serves slide past as stops on a transit line. A bus sits
  on the line and lights up each stop it reaches. Colombo, Kandy and Galle are drawn as interchanges.
  Hover over it and the bus eases to a stop.
- **LMT GO in the phone:** the hero's phone shows the app on a Colombo street map, with your stop and the next buses due.
- **Smooth scrolling:** the whole page glides with momentum (Lenis), and the menu links glide to each section.
- **Photo backdrops** fade in only once they have loaded, so nothing flashes or jumps while you scroll.
- **Fits any screen:** checked on 18 sizes, from a 320px phone to a 4K TV. Phones turned sideways get a compact
  first screen with the phone beside the text, and large monitors and TVs scale the whole design up instead of
  leaving it small in the middle.
- **Accessible by default:** keyboard focus rings, a skip link, labelled controls, and everything holds
  still for visitors who turn on reduced motion.

## Built with

- Plain **HTML, CSS and JavaScript** in a single `index.html`
- [**GSAP**](https://gsap.com/) for the route line and scroll moments
- [**Lenis**](https://lenis.darkroom.engineering/) for smooth scrolling
- **Inter** and **Inter Tight** type

## Run it locally

No install or build is needed. Serve the folder and open it:

```bash
python -m http.server 5178
# then open http://localhost:5178
```

## Credits

Logo, app screens and photographs: [Lanka Metro Transit](https://lankametro.lk/en). They are used here
for a non-commercial design concept only.
