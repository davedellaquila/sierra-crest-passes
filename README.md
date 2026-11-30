# Sierra Crest Passes — The Crossing Log

Dave Dell'Aquila's quest to drive every paved pass on the Sierra crest:
29 passes, tracked on a map (topographic / satellite / 3D terrain), with
the crest elevation profile as the navigator.

**Live page:** https://passes.fiddletowngazette.com/

- `index.html` is the whole page — self-contained except for the map
  libraries and tile layers it loads from their CDNs.
- **The design (Jonny's redesign, built Nov 30, 2026):** three views.
  *The Log* — all 29 passes in crest order (north → south), one column,
  each row with a photo thumbnail, status dot, and crossed check, under
  filter pills (All · ✓ Crossed · Not yet · Open now · Closed). *The
  Pass view* — one pass large (photo, facts, status), with four ways to
  move: swipe/arrows, the crest scrubber, a filmstrip of the passes,
  and Back to the log, which restores the exact scroll spot with the
  row still lit. *The Tour* — "▶ Tour the crest," an auto-advancing
  showing in crest order with the scrubber dot traveling. The crest
  profile is the scrubber in both main views: every dot tappable, the
  current pass a big rust dot, "N of 29" in words. Views are
  hash-addressable (`#/pass/sonora-pass`, `#/log`). The OpenTopoMap
  fly-in map is unchanged, linked from each Pass view and the Log.
- Road statuses are baked in from a fresh read (Caltrans / NDOT /
  Forest Service — the same reads the Fiddletown Gazette prints) and
  carry their read date on the page; the Gazette's standing fresh-read
  rule keeps them current.
- Crossed passes are baked into the page (27 of 29 as of Nov 30, 2026 —
  Kaiser and Fredonyer remain). When Dave crosses another pass, the
  crossed set in `index.html` is updated and this repo is pushed again.
- Live road cameras (added Nov 25, 2026): passes with a Caltrans CCTV camera at or near the summit show its still on their Pass view stage — credited to Caltrans, captioned with what the camera actually shows, auto-refreshed every two minutes, tap to enlarge; a few passes carry linked resort camera pages instead (Kirkwood for Carson, Sierra-at-Tahoe for Echo, Bear Valley for Ebbetts/Pacific Grade). Sonora Pass shows a live still from Dodge Ridge’s Summit Cam, and Ebbetts Pass + Pacific Grade Summit show Bear Valley’s Summit Cam (both are YouTube live streams; the page embeds each stream’s live thumbnail still, refreshed in place and credited to the resort). Passes with no camera near them show a crest-profile panel with the pass marked, never a borrowed view.
