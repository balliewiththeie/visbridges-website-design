# VISBRIDGES · Responsive website design

[**Visit the live website ↗**](https://balliewiththeie.github.io/visbridges-website-design/) · [Mobile preview](docs/showcase/mobile.jpg)

I designed a product website for VISBRIDGES, an industrial inspection platform. The challenge was to give first-time visitors a sense of how the product works, even if they’ve never seen a 3D site survey.

**My role** — Website design, page structure and interaction design. I used Codex to help implement and refine the site.

<p>
  <a href="https://balliewiththeie.github.io/visbridges-website-design/"><img width="76%" src="docs/showcase/desktop.jpg" alt="VISBRIDGES desktop homepage with a night view of a refinery beside the headline"></a>
  <a href="docs/showcase/mobile.jpg"><img width="22%" src="docs/showcase/mobile.jpg" alt="Mobile homepage with the refinery below the headline and demo button"></a>
</p>

## Designing the first screen

On desktop, the headline and refinery photograph sit side by side. On mobile, I moved the photograph below the headline and demo button so visitors can start the tour before scrolling.

The page then follows one inspection from a site survey to a repair request. I used questions like “What did the inspector see?” and “How much is in the tank?” as headings so visitors can skim the page and jump to the part they’re curious about.

## Showing the difference with a slider

[![A draggable red divider aligns a simulated point cloud with a full-colour panorama of the same tanks, pipes and stairs.](docs/showcase/comparison.jpg)](https://balliewiththeie.github.io/visbridges-website-design/#features)

A point cloud can be hard to read on its own. I aligned the scan and panorama around the same yellow stairs, then added a red divider visitors can drag across the scene. The stairs stay in place as the image changes, giving visitors a landmark in both views.

## Keeping the photo in context

[![Four foundation photos beside an inspection finding, with a line connecting the selected detail to a circular magnifier.](docs/showcase/inspection.jpg)](https://balliewiththeie.github.io/visbridges-website-design/#inspection)

I paired the inspection notes with a photo gallery. Hovering or tapping brings up a circular magnifier with a line back to the original detail. Visitors can inspect a small gap without losing sight of the rest of the tank.

## Adapting the layout for touch

<p>
  <a href="https://balliewiththeie.github.io/visbridges-website-design/#calibration"><img width="78%" src="docs/showcase/calibration.jpg" alt="Desktop tank simulator with the liquid level alongside net volume, fill percentage and remaining capacity"></a>
  <a href="docs/showcase/mobile-calibration.jpg"><img width="19.5%" src="docs/showcase/mobile-calibration.jpg" alt="Phone layout with the tank above its readings and slider"></a>
</p>

On a wide screen, the tank and its readings sit side by side. On a phone, I placed the slider below the illustration so a finger doesn’t cover the changing water level. The amber fill, height marker and volume readings update together.

## Ending the page with a guided example

[![Three steps for selecting findings, reviewing the ticket name and checking the number of findings before sending.](docs/showcase/ticket.jpg)](https://balliewiththeie.github.io/visbridges-website-design/#ticket)

The final example breaks a repair request into three steps. I kept the same reading order in the [stacked mobile layout](docs/showcase/mobile-ticket.jpg). Selecting a finding updates the suggested title and count, so visitors see how their choices affect the request. The confirmation is simulated and sends nothing to Planexa.

<details>
<summary>Implementation and local preview</summary>

Serve the `docs/` folder over HTTP with a static web server. For example, run `python -m http.server 8000 --directory docs --bind 127.0.0.1` and open [localhost:8000](http://localhost:8000/). No build step is needed.

The website uses HTML, CSS, JavaScript and Canvas. The scan, AI-generated inspection photos and tank readings are illustrative. The one-minute overview includes English captions, 4K streaming and a 1080p fallback.

[Manrope font license](docs/OFL.txt) · [HLS player license](docs/video/LICENSE)

</details>
