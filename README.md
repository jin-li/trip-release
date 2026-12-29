<p align="right">
  <img src="images/lang-en-on.svg" alt="English (this page)" height="32">
  <a href="README.zh-CN.md"><img src="images/lang-zh.svg" alt="中文" height="32"></a>
</p>

# JinLi Travel

**An AI agent plans the trip. JinLi Travel keeps it.**

JinLi Travel is a private travel notebook at
[trip.jinli.io](https://trip.jinli.io/). Tell your own AI agent, or the
site's assistant, where you want to go: it writes the whole trip into your
notebook, with every day, a map, the budget, checklists and notes. You read
it on any device, keep your tickets with it, and share it with friends. It
is free to use, by [invitation](#getting-an-account).

This repository holds the releases of the **Android app**.

<p>
  <a href="../../releases/latest"><img src="images/download-en.svg" alt="Download for Android" height="48"></a>
</p>

[See example trips](https://trip.jinli.io/demo/) ·
[iPhone and iPad](https://trip.jinli.io/app/)

![The JinLi Travel website: every journey starts with a page](images/landing-en.png)

## Two ways to plan a trip

- **With your own AI agent** (recommended). Paste one message into the agent
  you already use and plan the trip together: it researches, asks, and
  writes the trip straight into your library. It must be able to send web
  requests, as Claude Code, Codex and Gemini CLI do: a plain chat cannot save
  a trip. The [guide](https://trip.jinli.io/guide/) shows which agents work
  and how to connect one.
- **With the site's assistant** (experimental). No AI agent? Write a wish in
  your own words, and the assistant writes the trip. When it is available it
  usually takes several minutes, longer when others are waiting. It is a
  small model on the site owner's own computer, not as capable as the
  commercial AI agents, and it makes mistakes: check what it wrote.

![Two ways to plan a trip: with your own AI agent, or with the site's assistant](images/two-ways-en.png)

## What you get

- **A private notebook.** Your library is not public: the site shows a trip
  only to you and to the members you share it with, unless you make a public
  link for it.
- **Everything on one page.** Each trip has its days and activities, a map
  of its places, the budget, checklists and notes.
- **Tickets where you need them.** Keep boarding passes, bookings and entry
  tickets on the activity they belong to.
- **Share with friends.** Share a trip with other members, read-only, and
  take it back whenever you like.
- **A public link for anyone.** Make a link that opens without an account. It
  shows a copy without your tickets, contacts, notes and checklists, and the
  budget only if you choose. Update it or withdraw it at any time.
- **With you on the road.** Save a trip with its tickets on your phone and
  it opens on a plane, or abroad without roaming.
- **In your language.** English, 中文, Español, Deutsch, Italiano, Français,
  Română, Русский, 한국어, 日本語 and العربية.
- **Free.** JinLi Travel costs nothing: bring the AI agent you already use, or
  let the site's assistant write your trips.

![An example trip: the first day's plan beside the map of its places](images/trip-map-en.png)

Look through the [example trips](https://trip.jinli.io/demo/): no account
needed.

![Three of the example trips, each with its cover](images/example-trips-en.png)

## The Android app

The app shows the website and adds what a browser cannot do well on a trip:

- your trips on its first screen, with a card to plan a new one;
- trips saved on the phone with their tickets, to open without a network;
- a ticket viewer, and tickets shared into a trip from another app;
- an optional lock with your fingerprint, face or screen lock;
- light and dark, in the site's eleven languages.

**Get it**

1. **Download** the newest `jinli-travel-<version>.apk` from
   [Releases](../../releases/latest). The same file is offered on
   [trip.jinli.io/app/](https://trip.jinli.io/app/).
2. **Install**: open the downloaded file on the phone and allow your browser
   or file manager to install apps when Android asks. Android 10 or later.
   Updates are installed the same way, over the app you have.
3. **Sign in** with your JinLi Travel account.

**Check the file** if you like: every release lists its SHA-256, and every
genuine release is signed with the certificate whose SHA-256 is
`31:E6:72:06:EC:E0:1A:07:F9:16:88:1C:F3:95:90:FD:FB:85:E9:81:18:82:30:D7:1A:CB:FF:BD:92:73:DC:03`.

On **iPhone and iPad** there is nothing to download: the site installs as a
home-screen app, and [trip.jinli.io/app/](https://trip.jinli.io/app/) shows
how.

## Getting an account

JinLi Travel is not open for public registration: there is no sign-up form.
Ask the site's owner or someone who is already a member for an invitation
link.

---

This repository holds the released files and this page only. The source
code is not published here.
