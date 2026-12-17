# AetherGround Spectrum

ITU Article 22 compliance for satellite operators: protect the
geostationary links you have, and get your own constellation filed. Spectrum
runs the Radiocommunication Bureau's examination methods (Rec. ITU-R S.1503-4
and BR practice) on your own machine, and its verdicts match the BR's on
**375 of 376 published down-link examination runs across 21 filings**,
and on 13 of 13 up-link runs across 6 filings.

![Protect what I have: three earth stations, two new filings, a plain answer](docs/demo.gif)

This repository describes the product; the software is
available to operators and administrations on request (see [Talk to us](#talk-to-us)).

## Two journeys, one tool

**Protect what I have** (GSO operators). Enter your satellite, your earth
stations and the new non-geostationary filings that worry you. Spectrum checks
each filing against the Article 22 EPFD limits at every site and, with your
link figures, tells you how many minutes of outage a year they add.

**Get my system filed** (NGSO operators). Build the filing one question at a
time and see which Appendix 4 items are still missing. Design the PFD masks
you will file and find the highest beam power that still passes every
limit, under the BR's examination practice, with Rec. ITU-R S.1503-4 as
written shown beside it.

| | |
|---|---|
| ![Protect what I have](docs/screens/protect.png) | ![Coordination screen](docs/screens/screen.png) |
| ![Filing builder](docs/screens/build.png) | ![EPFD analysis](docs/screens/epfd.png) |

Both journeys, start to finish:

[![Watch the demo](docs/video-poster.jpg)](https://github.com/AetherGround/spectrum-showcase/releases/download/v0.2.0/aetherground-spectrum-demo.mp4)

## What it checks

| Area | Method |
|---|---|
| EPFD↓, EPFD↑, EPFD(is) | RR Article 22 (Tables 22-1A to 22-3), Rec. ITU-R S.1503-4, BR examination practice |
| Operational and aggregate limits | Tables 22-4A/4A1/4B, Resolution 76 aggregate across several NGSO systems |
| NGSO into NGSO | Rec. ITU-R S.1325-3 time simulation, S.1323-2 long- and short-term criteria |
| GSO networks | Off-axis e.i.r.p. density, Appendix 8 ΔT/T |
| Effect on your service | I/N, C/(N+I) and added outage with rain (Rec. ITU-R P.618) |
| Coordination | New filings ranked by threat, comment deadlines (RR No. 9.52), coordination record, Resolution 35 milestones |
| Filing | Appendix 4 checklist, PFD mask design |
| Antennas | Rec. ITU-R S.1428, BO.1443, S.465, S.672, S.1528, Appendix 8 |

## How we validate it

Every engine change is compared with the BR's own published examinations: the
verdict, and the EPFD level at each percentage of time. Today our verdict
agrees on 375 of 376 down-link runs (21 filings, all at the BR's full run
length) and 13 of 13 up-link runs (6 filings). The remaining run is documented
with its cause under study; our verdict there is the stricter one. Quick checks
are labelled as screening; only full-length runs are offered as evidence for an
administration or the BR.

## Where it runs

- **Your own machine or server**: one Docker image with a web studio.
- **Your own cluster**: Kubernetes (Helm chart); long runs split across nodes
  give exactly the same result as one machine.
- **Desktop app** for macOS, Windows and Linux, with the same engine inside.

A study is one portable file: open it on another machine, rerun it, and
Spectrum confirms the result is identical.

## Your ITU data

Spectrum reads ITU data (SRS, IFIC, BR examination packages) from your own
copy under your own ITU licence. None is bundled: the examples in this
repository and in the demo are invented systems marked "illustrative".

## Talk to us

Spectrum is built by [AetherGround](https://aetherground.space).

- **A demo on your own case, or a trial**: [request one](https://github.com/AetherGround/spectrum-showcase/issues/new?template=demo.yml).
- **Questions about a method, a table or a case**: ask in [Discussions](https://github.com/AetherGround/spectrum-showcase/discussions).

Both are public: describe your case in general terms, without confidential filing details, and we continue privately.

---

AetherGround is not affiliated with the International Telecommunication
Union. ITU, BR, SpaceCap, SRS and IFIC are names of the ITU and its
publications; Recommendations are cited by number only.

© 2026 AetherGround. The text, screenshots and video here may be shared with
credit to AetherGround; the software itself is not published in this repository.
