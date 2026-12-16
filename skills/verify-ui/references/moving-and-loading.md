# Interruptions and slow loads

Two things a developer never sees: an animation reversed halfway, because they click once and wait, and a page arriving in pieces, because their cache is warm. Both need doing on purpose. The fixes are `design/motion`, `design/gestures` and `design/layout-shift`.

Use demo data in a local or test environment, and never type or store someone's password: if a page needs signing in, the user does it, or a test account the project already has.

## Interrupt every animation

List what opens, closes, moves or switches in the change, then for each:

- close it while it opens, and open it while it closes, at about 30 % and 70 %;
- toggle it five times in a second; it must end in the state of the last click;
- press Escape halfway; it closes and focus returns to the opener;
- click the page behind it while it closes; the click must land;
- switch to a third tab or view before the second has settled;
- grab a drawer while it moves, then let go.

Slow it down first to see a jump, then repeat at full speed, and again with reduced motion on. From a script, read the element's computed `transform` and `opacity` on each frame: a jump is one frame that changes far more than the frames around it.

| Where | Interrupted by | What happened | Fix in |
| --- | --- | --- | --- |
| Account menu | Closing at 30 % | Jumped to fully open, then closed | `design/motion` |
| Settings dialog | A click on the page as it closed | Click lost | `design/motion` |

## Load it slowly

- **Throttle to Slow 4G or slower with the cache off**, at phone width (about 390 px) and desktop width (about 1440 px), with scrollbars always shown. A pass on a fast, warm connection proves nothing.
- **Record shifts before any page script runs**, and wait a few seconds after the network settles:

```js
new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    console.log(Math.round(entry.startTime), entry.value.toFixed(4), entry.hadRecentInput,
      entry.sources.map((s) => s.node))
  }
}).observe({ type: 'layout-shift', buffered: true })
```

- **Then use it, because the worst shifts come after load:** submit a form with errors, click every button whose label changes, let each counter update, hover every tab, open every dialog, filter and page the list, and leave it open past a toast or banner.
- **Watch as well as measure.** The observer misses movement made with `transform`, anything inside a cross-origin frame, anything off screen, and text that changes width with nothing beside it.
- **Movement the user asked for isn't a shift**, unless it lands late.
- **Record before and after a fix under the same throttling.** A video or a pair of screenshots shows it best.

Report the worst first: **mis-tap** (a control moved while it could be tapped), **jump** (content moved by itself), **jitter** (small or repeated movement).

| Severity | Where | What moved | Cause | Fix in |
| --- | --- | --- | --- | --- |
| Mis-tap | `/projects`, phone | New project button, 64 px down at 2.1 s | Usage banner loads above it with no space reserved | `design/layout-shift` |

## Before you finish

| Pattern | Fix |
| --- | --- |
| An animation checked only by opening it and waiting | Reverse it halfway, then toggle it quickly |
| Layout judged with a warm cache | Throttled, cache off, two widths |
| Only the initial load recorded | Use the page after it settles |
| A shift reported by the element that moved | Name what changed size above or beside it |
| A touch gesture called verified on a desktop | Say it needs a real phone |
