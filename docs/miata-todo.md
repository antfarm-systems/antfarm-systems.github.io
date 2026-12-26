# Miata — to do

For a future session. Read the Miata section of `CLAUDE.md` first. Don't build these until
Luis asks.

## When the page gets long (discussed 2026-12-25, probably around spring 2027)

- [ ] **Timeline shows only big moments.** A drive appears on "Life so far" only with
      `timeline: true` in its front matter; shop visits and `_data/miata/timeline.yml`
      entries always show. (Recommended.)
- [ ] **Fold up older years.** Current year open; each past year collapses to a line like
      "2027 · 34 drives, 4 shop visits" (`<details>` works without JavaScript). (Recommended.)
- [ ] Alternative: show the latest few with a "show all" button.
- [ ] Alternative: move the full story to `/miata/story/`, keeping the last few entries on
      the dashboard.
- [ ] **Cap the Drives grid** at the last six, with a link to all of them. This gets long first.

## Red-car easter egg (`js/easter-eggs.js`, found 2026-12-25 by reading the code)

- [ ] **Reduced motion:** the idle swarm (§9) ignores `prefers-reduced-motion`; the tunnel
      traffic (§6) respects it. Skip the swarm when it's set. (Affects the ants too.)
- [ ] **Jitter at the cursor:** arrived cars will likely flip left/right rapidly. Park them,
      or only flip when `dx` is more than a few pixels.
- [ ] **Scroll-bar car:** scrolled back to the top, `left: calc(0% - 24px)` leaves it almost
      fully off the left edge. Scale the offset with the scroll percentage.

Accepted, don't fix: on phones, scrolling doesn't count as activity, so cars can gather over
the text after 30s of reading. Luis is fine with it.

## Other open items

- [ ] Coyote Motors inspection, mid-January: log it with `bin/miata visit`, add costs, clear
      it from `_data/miata/upcoming.yml`, update the inspection-request page on luiscerezo.org.
- [ ] Automatic drive logging (OBD-II adapter, privacy zones): see
      `antfarm-miata-plan.md` in the notes repo.
- [ ] Redact-and-upload step for shop invoice PDFs (first needed after the Coyote visit).
- [ ] Name the car (Luis and Leslie). Put it in `_data/miata/car.yml`; `/miata/` stays.
