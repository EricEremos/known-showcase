<p align="center"><img src="assets/known-mascot.svg" alt="Known, the mascot" width="120"></p>

<h1 align="center">Known</h1>

<p align="center"><strong>Tell Cathay once. Be known everywhere.</strong></p>

<p align="center">A personal AI voice assistant inside the Cathay Pacific app for passengers who need assistance. It remembers what helps, so a family never has to explain again.</p>

<p align="center"><strong>Cathay Hackathon 2026 · Student Track · First Runner-up</strong><br>Team E497 · Premium Travel</p>

<p align="center"><a href="https://known-app-omega.vercel.app"><b>Try the prototype</b></a><br><sub>Opens a rebuilt Cathay app with a trip booked for tonight. Tap the round Known button.</sub></p>

<p align="center"><img src="assets/known-deck-01.jpg" alt="Known: tell Cathay once, be known everywhere" width="100%"></p>

## The case

Mei Lau is eight. She is autistic and uses a wheelchair: one need you can see and one you cannot. Today, her parents have to phone the airline days before the flight and explain her again at every step. Known follows the family through one trip.

<p align="center"><img src="assets/known-deck-02.jpg" alt="Case study: Mei Lau, aged 8" width="80%"></p>

## Say it once

A parent says it once, in their own words. Known hears the needs and turns them into tasks with the codes airline staff already use. The family sees every line Known keeps, can change or forget any of it, and staff see only the brief card the family approves. Known keeps what helps, never the diagnosis.

<p align="center">
<img src="assets/known-deck-05.jpg" alt="A parent says it once, in their own words, and Known turns it into tasks" width="49%">
<img src="assets/known-deck-06.jpg" alt="What I remember: the family sees and controls everything Known keeps" width="49%">
</p>

## Help with a place and a time

Known books wheelchair help and gives the family a place, a time and a name. Ground staff get one brief card, so the right person is waiting when Mei arrives.

<p align="center"><img src="assets/known-deck-08.jpg" alt="Known arranges wheelchair help with a place and a time" width="80%"></p>

## Calm places and a quiet route

Known reads the terminal zone by zone from flight times, people counters, Wi-Fi counts and sound meters, using counts and levels only, with no faces and no recordings. It finds the quiet toilet near the gate and takes the family the quiet, step-free way, drawn on a 3D map of Hong Kong International Airport.

<p align="center">
<img src="assets/known-deck-11.jpg" alt="Calm places: the quiet toilet, a minute away, on the 3D map" width="49%">
<img src="assets/known-deck-12.jpg" alt="Calm route: the quiet, step-free way to the Sensory Corner" width="49%">
</p>

## A gate change without the announcement

Sudden noise is one of the hardest moments for autistic travellers. Known speaks first, with a silent alert and a new quiet route to the new gate. At home, grandma asks the same assistant whether they have boarded.

<p align="center">
<img src="assets/known-deck-14.jpg" alt="Gate watch: a silent alert and a quiet route to the new gate" width="49%">
<img src="assets/known-deck-16.jpg" alt="Grandma asks Known whether they have boarded" width="49%">
</p>

## One supervised pilot

One assistant, seven skills, the whole journey. The team proposed proving it in one supervised pilot: one station first, thirty to fifty real cases, and a go or no-go decision within twelve weeks.

<p align="center">
<img src="assets/known-deck-17.jpg" alt="Impact: one assistant, seven skills, one supervised pilot" width="49%">
<img src="assets/known-deck-18.jpg" alt="Roadmap: five milestones, each one earning the next" width="49%">
</p>

## Try it on your phone

<table>
<tr>
<td width="200" align="center">
<img src="assets/known-qr.png" alt="QR code for known-app-omega.vercel.app" width="170"><br>
<sub><a href="https://known-app-omega.vercel.app">known-app-omega.vercel.app</a></sub>
</td>
<td>

1. Scan the code. A rebuilt Cathay Pacific app opens with a trip booked for tonight.
2. Tap the round **Known** button at the bottom right.
3. Tap the mic bar and talk, or tap a shortcut under the mascot. Without a microphone, tap the keyboard button and type.

Try saying "Find a quiet toilet near our gate" or "Have they boarded yet?"

</td>
</tr>
</table>

## How it is built

- **App:** Vite and plain JavaScript, with an Express server for the AI calls, deployed on Vercel.
- **Voice:** one Gemini call transcribes the speech, picks the skill and writes Known's reply; Gemini text-to-speech reads it aloud, and the words on screen keep time with the voice.
- **Mascot and cards:** GSAP animation on SVG, shared between the deck and the app.
- **Map:** three.js, with routes, minutes and metres taken from the map's own walking graph of the terminal.

## Team and status

Known was built by Team E497 for Cathay Hackathon 2026, where it received Student Track First Runner-up. The prototype above is the team's hackathon submission. After the hackathon, Hyunjun Kim continued the work as a standalone accessible-departure service that runs without an airline app or account; it is verified locally and not yet deployed. The source code is private.

---

[More projects by Hyunjun Kim](https://github.com/EricEremos) · [Get in touch](https://www.linkedin.com/in/ericmos/)
