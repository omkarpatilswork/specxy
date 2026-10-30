<div align="center">

<img src="docs/assets/hero.svg" alt="Specxy (2022): a second life for the glasses in your drawer" width="100%"/>

<br/>

[![Live site](https://img.shields.io/badge/live%20site-specxy.netlify.app-2d3be0?style=for-the-badge)](https://specxy.netlify.app)
![Pitch Tank](https://img.shields.io/badge/Pitch%20Tank-winner-17161c?style=for-the-badge)
![Hult Prize](https://img.shields.io/badge/Hult%20Prize-regional%20finalist-17161c?style=for-the-badge)

![HTML](https://img.shields.io/badge/HTML%20%C2%B7%20CSS%20%C2%B7%20JS-no%20build%20step-E34F26?style=flat-square&logo=html5&logoColor=white)
![Netlify](https://img.shields.io/badge/Netlify-hosted-00C7B7?style=flat-square&logo=netlify&logoColor=white)

**[The problem](#01--the-problem)** ·
**[The idea](#02--the-idea)** ·
**[Refurbishing](#03--refurbishing)** ·
**[Unit economics](#05--unit-economics)** ·
**[Results](#06--results-2022)** ·
**[The site](#08--the-site)**

</div>

---

> **A 2022 startup, told as a website.** Specxy was a marketplace for refurbished prescription eyewear, started at Manipal by four students and led by Omkar Patil. This repo is the site that tells its story. Market statistics are as cited in the original 2022 pitch decks.

---

## 01 · The problem

Glasses are built to last, but people throw them away as if they weren't. Prescriptions change, frames break or go out of style, and in 2022 India had no system to take the old pair back. A decent new pair cost ₹1,500–1,800. The pitch decks cited that only **3%** of glasses get recycled, **1 in 4** people throw their old pair away, and **25%** of the 477M Indians who need glasses actually wear them.

## 02 · The idea

**Buy back old specs, restore them by hand, match them to a new owner's prescription, and sell them at about a third of the price of a new pair.**

<div align="center">
<img src="docs/assets/loop.svg" alt="Sell your old specs, earn wallet points, buy a restored pair, subscribe for a fresh pair every 12 weeks, return the old pair" width="100%"/>
</div>

The buyback was paid in wallet points (about ₹100 a pair), so the value stayed inside the loop.

## 03 · Refurbishing

Four steps from obsolete to almost new:

| Step | What happens |
|---|---|
| **1. Vapour honing and polishing** | A high-grit slurry under pressure strips grime and oxidation, leaving the material clean and ready for hand polishing |
| **2. Plastic mending** | Heat and epoxy filling correct cracks, chips and other frame defects |
| **3. Hinge repair** | The hinge is the usual failure point. Rivet and spring repairs make it work like new |
| **4. Lens reglazing** | Surface scratches and imperfections are removed from the lens |

Before any app, the team checked whether people would actually hand over glasses they no longer used. They did: the site shows some of the frames collected.

## 04 · The product

**Shop by prescription, not by guesswork.** Most people know one thing about their glasses: their power. The app started there. Enter sphere, cylinder and axis for each eye, and see only the frames that fit. Each listing shows the lens prescription to compare with yours, plus condition, colour, style, size, IPD, tint and brand.

The site includes a working rebuild of the 2022 clickable prototype, and a [walkthrough video](docs/specxy-app-walkthrough.mp4).

## 05 · Unit economics

**₹400 to restore. ₹500–600 to own,** against ₹1,500–1,800 for a comparable new pair.

| Cost per pair | ₹ |
|---|---|
| Buyback (as wallet points) | 100 |
| Logistics and handling | 120 |
| Refurbishing | 80 |
| Warehousing and staffing | 50 |
| Miscellaneous | 50 |
| **Total cost** | **400** |
| **Margin** at a ₹500 price | **100** (about 20% net) |

<sub>From the 2022 Pitch Tank deck.</sub>

## 06 · Results (2022)

| Result | Competition | Organised by |
|---|---|---|
| **Winner** | Pitch Tank, Manipal Entrepreneurship Summit | MIT E-Cell × Manipal Universal Technology Business Incubator (MUTBI) |
| **1st runner-up** | Hult Prize MAHE (March 2022) | Hult Prize on-campus programme, Manipal Academy of Higher Education |
| **Finalist** | Hult Prize Regional Summit, Dhaka (May 2022) | Hult Prize Foundation |
| **Finalist** | Idea Validation Competition | MIT E-Cell, Manipal |
| **Finalist** | Udyamee: The Shark Tank Competition | Delhi Technological University |

Certificates from Hult Prize and E-Cell MIT Manipal are on the site.

## 07 · The team

| | Role |
|---|---|
| **Omkar Patil** | Founder and team lead: the idea, pitching every competition, the prescription-matching app prototype, business model and unit economics, and the glasses collection and refurbishing trials |
| **Shivangi Somani** | Management lead |
| **Anurag Shenoy** | Research lead |
| **Raghav Shah** | Operations lead |

## 08 · The site

<table>
<tr>
<td width="50%"><img src="docs/screenshots/top.webp" alt="Hero: a second life for the glasses in your drawer"/><br/><sub><b>Hero.</b> The pitch, the 2022 price comparison and glasses the team collected.</sub></td>
<td width="50%"><img src="docs/screenshots/how.webp" alt="One pair, many owners: the closed loop"/><br/><sub><b>The loop.</b> One pair, many owners.</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/screenshots/refurb.webp" alt="Four refurbishing steps with a before and after slider"/><br/><sub><b>Refurbishing.</b> Four steps, with a before-and-after slider of frames the team restored.</sub></td>
<td width="50%"><img src="docs/screenshots/product.webp" alt="The prescription-matching app prototype"/><br/><sub><b>Product.</b> The prescription-matching prototype, clickable on the page.</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/screenshots/model.webp" alt="Unit economics: ₹400 to restore, ₹500 to 600 to own"/><br/><sub><b>Unit economics.</b> Every rupee of a refurbished pair, drawn to scale.</sub></td>
<td width="50%"><img src="docs/screenshots/milestones.webp" alt="2022 in five results"/><br/><sub><b>Results.</b> Five competitions in one season.</sub></td>
</tr>
</table>

**Under the hood:** one static page (HTML, CSS and vanilla JS) with no build step, deployed on Netlify from the repo root ([`netlify.toml`](netlify.toml)). Fonts are Young Serif, Hanken Grotesk and IBM Plex Mono.

## Run it yourself

```bash
git clone https://github.com/omkarpatilswork/specxy.git
cd specxy
npx serve .          # or any static file server
```

Serve the folder rather than opening `index.html` directly: browsers block CSS masks on `file://` pages, which hides the logo.

## Repository map

```
specxy/
├── index.html          the whole page
├── netlify.toml        publish settings and cache headers
├── assets/             team photos of collected and restored frames, certificates, logo
├── og-image.jpg        social preview
└── docs/               prototype walkthrough video, README screenshots and diagram
```

---

<div align="center">
<sub><a href="https://www.omkarpatil.in">Omkar Patil</a>, founder of Specxy (2022) · now building <a href="https://github.com/omkarpatilswork/ez-bill1">EZZ BILL</a></sub>
</div>
