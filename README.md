<div align="center">

<h1>NOUV — Gallery of Masterpieces</h1>

<h3>A premium art marketplace and community, with AR viewing and a museum-calm interface</h3>

<p>
  <img src="https://img.shields.io/badge/Platform-iOS-000000?style=for-the-badge&logo=apple&logoColor=FFFFFF" alt="Platform" /> <img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=FFFFFF" alt="Platform" /> <img src="https://img.shields.io/badge/Stack-Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=FFFFFF" alt="Stack" /> <img src="https://img.shields.io/badge/Stack-Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=FFFFFF" alt="Stack" /> <img src="https://img.shields.io/badge/Stack-Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=000000" alt="Stack" /> <img src="https://img.shields.io/badge/Status-Live%20on%20both%20stores-2EA44F?style=for-the-badge" alt="Status" />
</p>

<p align="center"><img src="screenshots/01.webp" height="340" alt="NOUV — Gallery of Masterpieces app screenshot" /></p>

<p>
  <a href="https://apps.apple.com/eg/app/nouv-gallery-of-masterpieces/id6760584777"><img src="https://img.shields.io/badge/App%20Store-Download-0D96F6?style=for-the-badge&logo=apple&logoColor=FFFFFF" alt="App Store" /></a> <a href="https://play.google.com/store/apps/details?id=com.gallery.nouv"><img src="https://img.shields.io/badge/Google%20Play-Download-34A853?style=for-the-badge&logo=google-play&logoColor=FFFFFF" alt="Google Play" /></a> <a href="https://nouvgallery.com"><img src="https://img.shields.io/badge/Website-Visit-F37B19?style=for-the-badge&logo=firefox-browser&logoColor=FFFFFF" alt="Website" /></a>
</p>

</div>

---


## Overview

NOUV is a gallery and community for artists, photographers and collectors. Work is published as a piece in a gallery rather than a post in a feed: it can be viewed in 3D, previewed in augmented reality on your own wall, entered into competitive challenges, and sold through in-app purchases and subscriptions. The interface is deliberately restrained so the art is the loudest thing on screen.

| | |
|:--|:--|
| **Platforms** | iOS 15+ · iPadOS · Android |
| **Stack** | Flutter · Supabase · Cloudflare R2 · Firebase (FCM) · MVVM + Cubit |
| **Audience** | International, English-first |
| **Stores** | App Store · Google Play |
| **Public signals** | Google Play: 1K+ installs · App Store: 5.0 from 2 ratings |
| **Latest release** | v1.1.26, updated 26 November 2026 |

## Why it exists

NOUV is built on a single design decision: treat every piece as an exhibit rather than a post. Each artwork gets a page built for viewing - 3D, AR on your own wall, room to breathe - and the social layer (following, stories, challenges) sits on top of that instead of replacing it.

## What I built

I architected and launched NOUV end to end: the Flutter app for iOS and Android, the Supabase data model, Cloudflare R2 for artwork storage, RevenueCat for subscriptions, the AR and 3D viewing experience, and a private React admin dashboard for operating the app.

## Features

- **Gallery-first publishing.** Each artwork gets a detail page built for viewing, not scrolling.
- **3D and AR viewing.** Inspect a piece as an object, and preview it on your own wall through AR.
- **Social layer.** Follow artists, react to work, and publish stories between releases.
- **Challenge arenas.** Time-boxed competitions between artists with a public result.
- **Curator Mode.** A rating path for collectors and curators to surface strong work.
- **Palette Coins.** An in-app economy that rewards participation and unlocks gallery features.
- **Subscriptions.** Premium tiers and in-app purchases handled through the stores.
- **Admin dashboard.** A private React console for running the app's operations.

## Engineering notes

The app follows MVVM with Cubit over a feature-first split. The constraint that shaped the architecture was media: artwork files are large, so images and previews are stored in Cloudflare R2 while Supabase holds the relational data. Subscriptions and purchases run through the stores' own in-app purchase flow rather than custom billing code.

## Screenshots

<p align="center">
  <img src="screenshots/02.webp" height="400" alt="NOUV — Gallery of Masterpieces screen 2" />&nbsp;&nbsp;
<img src="screenshots/03.webp" height="400" alt="NOUV — Gallery of Masterpieces screen 3" />&nbsp;&nbsp;
<img src="screenshots/04.webp" height="400" alt="NOUV — Gallery of Masterpieces screen 4" />
</p>

<p align="center">
  <img src="screenshots/05.webp" height="400" alt="NOUV — Gallery of Masterpieces screen 5" />&nbsp;&nbsp;
<img src="screenshots/06.webp" height="400" alt="NOUV — Gallery of Masterpieces screen 6" />&nbsp;&nbsp;
<img src="screenshots/07.webp" height="400" alt="NOUV — Gallery of Masterpieces screen 7" />
</p>

## Status

Live on the App Store and Google Play with real users and active artwork publishing. The store listing and the website carry the current feature set; some internal features (the admin dashboard) are not public.

## Source code

The source code for this product is private. This repository is a case study: it documents the product as it exists publicly and the part I built. It does not contain or grant access to the private source.

---

<p align="center">
  <sub>Built by <b>Ahmed Etman</b> · <a href="https://3tman.vercel.app">Portfolio</a> · <a href="https://github.com/ahmed3tman">GitHub</a></sub>
</p>
