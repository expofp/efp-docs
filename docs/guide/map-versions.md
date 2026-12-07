---
description: "Latest, your event's, or a fixed version: which version of the ExpoFP map the event page, an iframe, the mobile SDKs and the JavaScript SDK load, and how to choose."
---

# Which Map Version You Load

Two phrases come up in almost every integration conversation, and they are
often used as if they meant the same thing: *the latest version* of the ExpoFP
map, and *your event's version*. They are not the same. Mixing them up is the
usual reason an integration shows a different map from the event's own page.
This page explains the difference, lists what loads which version, and states
what you get and what you give up with each way of loading the JavaScript SDK.

## The short version

| Version | What it is | Changes when | Loaded by |
| --- | --- | --- | --- |
| **Your event's** | The version ExpoFP set for your event | Only when ExpoFP moves it; frozen ahead of the event | The event page, the mobile SDKs, and `https://<event>.expofp.com/floorplan.js` |
| **Fixed** | One exact version that you name | Never — you move it yourself | `https://unpkg.com/@expofp/floorplan@<version>`, or npm with a lockfile |
| **Latest** | The map as the product evolves, release after release | On every release, without notice | `https://unpkg.com/@expofp/floorplan` with no version |

The single sentence that resolves most of the confusion:

> **The latest version** is about *the product*.
> **Your event's version** is about *your event*.
> When you integrate the map of an event, you almost always want the event's.

## Two versions, two purposes

The latest version moves forward all the time. Every release of the map lands
there, and that is where the product's ongoing work becomes public.

Your event's version is the one ExpoFP chose for that event. It changes only when
ExpoFP moves it, and ahead of the event it is frozen, so that the product's
ongoing development cannot change a live event under its organizer.

Neither one is simply ahead of the other. For a given feature, your event's
version can be **older or newer** than latest:

- a feature built for an event can reach that event before it reaches latest;
- latest can carry changes that the event deliberately does not take yet.

"The newest version" and "the right version for my event" are two different
questions, with two different answers.

## What loads your event's version by itself

These need no choice from you. Each one loads the version your event is on:

- the event page, `https://<event>.expofp.com`, opened directly or embedded in
  an `<iframe>`;
- the mobile SDKs for iOS, Android and React Native, which open that same page;
- the JavaScript SDK imported from `https://<event>.expofp.com/floorplan.js` and
  started with `load(options)`.

The consequence: **these always show the same map, with the same features, as
each other.** If the event page has a feature, an iframe of it has it, the
mobile app has it, and an embed that imports the event's `floorplan.js` has it.

## The JavaScript SDK: three ways to load it

The JavaScript SDK is the one integration where you choose the version yourself,
by the URL you import it from.

### Your event's version (recommended)

```js
import { load } from "https://demo.expofp.com/floorplan.js";

await load({ element: document.querySelector("#floorplan") });
```

Replace `demo` with your event's subdomain. The module already knows its event.

**Use it when** your page shows one event — which is most integrations.

**What you get:** the same version as the event's own page, including its
freeze. When ExpoFP moves your event to a newer version, or brings a fix to it,
your page follows. There is nothing to update in your code.

**What you give up:** one event per page. The module always loads the event in
its URL, so a page that switches between events without reloading needs a fixed
version instead — see
[Switching plans](https://js-sdk.expofp.com/guide/map-integration#switching-plans).

### A fixed version

```js
import { load } from "https://unpkg.com/@expofp/floorplan@3.65.0";

await load(
  { $ref: "https://demo.expofp.com/manifest.json" },
  { element: document.querySelector("#floorplan") },
);
```

The package on its own does not know which event to show, so you pass the event
as the first argument of `load()`. With a bundler, `npm i @expofp/floorplan`
gives you the same thing: the version is the one in your lockfile, and you call
`load()` in the same form.

**Use it when** your page switches between events without reloading, when you
load the SDK with Subresource Integrity, or when your product must not change
between your own releases.

**What you get:** a version that never changes under you. What you tested is
what runs, until you decide otherwise.

**What you give up:** it does not follow the event. When ExpoFP moves your event,
the event page moves on and your page stays where it was — without the features
and fixes the event received. Upgrading is your job: change the version in the
URL, read the [changelog](https://js-sdk.expofp.com/changelog), and check your
page. Details: [Load a fixed SDK version](https://js-sdk.expofp.com/guide/pinned-version).

::: tip A fixed version is not the event's freeze
The event's freeze is chosen by ExpoFP, for your event, and your event's version
follows it. A fixed version is chosen by you and ignores the event entirely. If
what you want is "the version my event is on", load the event's `floorplan.js`.
:::

### Latest

```js
import { load } from "https://unpkg.com/@expofp/floorplan";

await load(
  { $ref: "https://demo.expofp.com/manifest.json" },
  { element: document.querySelector("#floorplan") },
);
```

**Use it when** you want to try what a new release does, on a test page or
during development.

**What you get:** every release as soon as it is published.

**What you give up:** everything the other two give you. It changes on every
release, without notice. It ignores your event's freeze. And a feature your
event already has may not be in it yet, so your page can show less than the
event page next to it.

::: warning Do not ship latest to production
A page that imports latest changes the moment a new release is published — the
day before your event, or during it. Nobody tests that release against your page
first. For production, load your event's version, or a fixed version if you need
one.
:::

## Choosing

| Situation | Use |
| --- | --- |
| Embedding one event's map on a website | The event page in an `<iframe>`, or the event's `floorplan.js` |
| A mobile app | The mobile SDK — it is on your event's version already |
| A web app that shows one event per page | **Your event's version**: the event's `floorplan.js` |
| A web app that switches events without reloading | A **fixed** version, passing each event to `load()` |
| A product that ships on its own release cycle, or needs Subresource Integrity | A **fixed** version, upgraded with your releases |
| Evaluating what is coming next | **Latest**, on a test page only |

## Common misconceptions

**"Latest is the newest, so it has everything my event has."**
No. A feature can reach your event before it reaches latest. If the event page
shows something your embed does not, check which version your embed loads before
anything else.

**"Latest is the safe default."**
No. It is the one version that changes without notice and ignores your event's
freeze. The safe default is your event's `floorplan.js`.

**"The event page and my JS SDK embed always behave the same."**
Only if the embed loads your event's version. An embed on latest or on a fixed
version runs a different version from the event page, and can show different
features.

**"A fixed version gets fixes automatically."**
No. It never changes. A fix reaches it only when you change the version number.

**"To get a fix for my event, I have to wait for a new SDK release."**
Not with your event's version: the fix arrives when ExpoFP brings it to your
event, and your page follows with no change on your side. With latest you wait
for the release; with a fixed version you wait for the release and then upgrade.

## See also

- [Getting Started](https://js-sdk.expofp.com/guide/getting-started) — the
  JavaScript SDK from your event's `floorplan.js`
- [Load a fixed SDK version](https://js-sdk.expofp.com/guide/pinned-version) —
  when to fix the version, and what it costs
- [Map integration](https://js-sdk.expofp.com/guide/map-integration) — embedding
  with `load()` or an iframe, and switching between events
- [Online, offline, preload & caching](/guide/plan-loading-modes) — how the
  mobile SDKs load an event's page
