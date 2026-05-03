---
name: google_map_get_comment
description: Scrape Google Maps restaurant/shop reviews using Playwright CLI. Use when user wants to fetch Google Maps reviews, comments, or ratings for a specific place.
---

# Google Maps Review Scraper

## Workflow

### Phase 1: Navigate to reviews

```bash
# Open Google Maps, search for the place
playwright-cli -s=<name> open --headed --persistent "https://www.google.com/maps/search/<place-name>"

# Take snapshot, then click the place from search results to enter its detail page
playwright-cli -s=<name> snapshot
playwright-cli -s=<name> click <ref-of-place-result>

# Take snapshot again, click the "評論" (Reviews) tab
playwright-cli -s=<name> snapshot
playwright-cli -s=<name> click <ref-of-reviews-tab>
```

**IMPORTANT: Check for "More reviews" button.** Google Maps sometimes only shows 2-3 preview reviews on the detail page. If you don't see a full scrollable review list after clicking the Reviews tab, look for a button like "更多評論 (N)" and click it:

```bash
# If snapshot shows only a few reviews, grep for the "more reviews" button text
playwright-cli -s=<name> snapshot | grep -i "更多評論\|more reviews"

# Click it to expand into the full scrollable review list
playwright-cli -s=<name> click <ref-of-more-reviews-button>
```

### Phase 2: Find the correct scroll container (CRITICAL)

Google Maps has MANY `div` elements on the page. Only ONE is the actual scrollable review panel. Do NOT hardcode CSS class names — they change between deploys.

**Discovery method:**

```bash
# List all scrollable divs on the page to find the review panel
playwright-cli -s=<name> --raw eval "
(() => {
  const allDivs = [];
  document.querySelectorAll('div').forEach((d, i) => {
    if (d.scrollHeight > d.clientHeight + 100) {
      allDivs.push({
        idx: i,
        scrollH: d.scrollHeight,
        clientH: d.clientHeight,
        childCount: d.children.length,
        classes: d.className.substring(0, 80)
      });
    }
  });
  return JSON.stringify(allDivs);
})()
"
```

**How to identify the RIGHT container from the output:**
- `scrollHeight` is large (typically 3000-10000+) — this is the one that holds all loaded reviews
- `clientHeight` is moderate (400-700px) — this is the visible viewport of the review panel
- The difference `scrollHeight - clientHeight` is huge — meaning it CAN scroll a lot
- Ignore containers where `scrollHeight` ≈ `clientHeight` (they don't really scroll)

**Once you identify it**, build a locator from its distinguishing class combination, e.g.:
```bash
playwright-cli -s=<name> hover "div.{class1}.{class2}"
```

### Phase 3: Scroll to lazy-load reviews

**Rule: hover first, then mousewheel. JS scrollTop will NOT work.**

```bash
# Hover the scroll container (use the locator from Phase 2)
playwright-cli -s=<name> hover "<locator-from-phase-2>"

# Scroll in batches. Each iteration + 2s sleep loads ~10 more reviews.
for i in $(seq 1 N); do
  playwright-cli -s=<name> mousewheel 0 1500
  sleep 2
done
```

Estimate iterations: `target_count / 10`, then add a few extra. For 50 reviews, 8-10 iterations is safe.

### Phase 4: Discover review DOM structure, then extract

**First, discover the structure — do NOT assume selectors from past sessions.**

```bash
# Find what CSS patterns review cards currently use
playwright-cli -s=<name> --raw eval "
(() => {
  // Look for elements that contain review-like text patterns
  // Reviews are typically inside a list or feed container
  const container = document.querySelector('[role=\"feed\"]') ||
    [...document.querySelectorAll('div')].find(d => d.scrollHeight > d.clientHeight + 2000);

  if (!container) return JSON.stringify({error: 'no scroll container found'});

  // Inspect first child to learn the review card structure
  const firstCard = container.children[0];
  const cardInfo = {
    tag: firstCard?.tagName,
    classes: firstCard?.className?.substring(0, 100),
    innerHTML_preview: firstCard?.innerHTML?.substring(0, 800)
  };

  return JSON.stringify(cardInfo);
})()
"
```

**From the output, identify the pattern for:**
- Individual review cards — find a class/tag that repeats for each review
- Reviewer name — look for text nodes that look like names
- Star rating — look for `aria-label` attributes like "5 顆星" or `role="img"`
- Review text — the longest text block inside each card
- Date — text like "2 個月前", "a week ago"

**Then extract using the discovered patterns:**

```bash
playwright-cli -s=<name> --raw eval "
(() => {
  const reviews = [];
  // Use the selectors DISCOVERED in the previous step, not hardcoded ones
  const cards = document.querySelectorAll('<discovered-card-selector>');
  cards.forEach(card => {
    reviews.push({
      name: card.querySelector('<discovered-name-selector>')?.textContent || '',
      date: card.querySelector('<discovered-date-selector>')?.textContent || '',
      stars: card.querySelector('[role=\"img\"]')?.getAttribute('aria-label') || '',
      text: (card.querySelector('<discovered-text-selector>')?.textContent || '').substring(0, 500)
    });
  });
  return JSON.stringify(reviews);
})" > /tmp/reviews.json
```

### Phase 5: Verify baseline stats

Before trusting the data, cross-check:
- **Review count extracted** vs **total shown on page** — if they don't match, scroll more
- **Star distribution** — the page shows a summary bar chart (e.g. "5 ★: 1,179") — compare against what you fetched

## Core Principles

1. **Discovery over hardcoding** — Always run Phase 2 + Phase 4 discovery scripts to find current DOM patterns. Never copy-paste CSS classes from a previous session.
2. **Real events over JS manipulation** — Google Maps listens for real mouse/scroll events. `element.scrollTop = X` and `dispatchEvent(new WheelEvent(...))` do NOT trigger lazy-load. Only Playwright's `hover` + `mousewheel` works.
3. **Hover before scroll** — The `mousewheel` command targets whatever is under the mouse cursor. You must hover the review panel first.
4. **Sleep between scrolls** — Content loads asynchronously. If you scroll too fast without sleep, you'll miss reviews.
5. **Validate before summarizing** — Check that the number of reviews you extracted matches expectations before presenting results.
