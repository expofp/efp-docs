---
title: Load a fixed SDK version
description: Load the ExpoFP JavaScript SDK at a fixed version from unpkg instead of the event's floorplan.js, when to do it, and what it costs.
---

# Load a fixed SDK version

Every event serves the JavaScript SDK at `https://<expoKey>.expofp.com/floorplan.js`.
That module loads the SDK version that the plan of the event is set to in the
ExpoFP admin, so your page runs the same version as the page of the event. It is
the default way to embed a plan:

```js
import { load } from "https://demo.expofp.com/floorplan.js";

const fp = await load({ element: document.querySelector("#floorplan") });
```

## When to fix the version

Load a fixed version only when you need one:

- your page must run a runtime that never changes under it;
- you load the SDK with
  [Subresource Integrity](https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity),
  which the event URL cannot offer, because its content follows the plan;
- your page shows several events one after another in one document. The
  `floorplan.js` of an event always loads that event.

## The snippet

Import an exact version of `@expofp/floorplan` from unpkg (see the
[changelog](https://js-sdk.expofp.com/changelog)), and pass the `manifest.json`
of the event as the first argument of `load()`. The package does not know which
event to load.

```js
import { load } from "https://unpkg.com/@expofp/floorplan@3.65.0";

const fp = await load(
  { $ref: "https://demo.expofp.com/manifest.json" },
  { element: document.querySelector("#floorplan") },
);
```

<a href="/examples/pinned-version.html" target="_blank">Open the example</a>: a
complete page with this snippet.

If you use a bundler, `npm i @expofp/floorplan` gives you the same thing: the
version is the one in your lockfile, and you call `load()` in the same form.

## What it costs

A fixed version does not follow the plan. When the version of the plan changes
in the admin, the page of the event moves on and your page keeps the version you
fixed. Moving it is your job: change the version in the URL, and check your page
against the [changelog](https://js-sdk.expofp.com/changelog).
