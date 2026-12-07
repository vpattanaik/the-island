# The Island

A browser-based instrument for behavioral measurement through gameplay.

**[Try it](https://vpattanaik.github.io/the-island)**

## Overview

The Island presents participants with a three-minute exploration game on a procedurally generated island. As participants navigate terrain and collect items, the instrument records behavioral data as a byproduct of play. After the session, participants receive a profile derived from their gameplay.

The instrument serves two purposes: as a research tool for investigators studying alternatives to self-report behavioral assessment, and as a demonstration for stakeholders evaluating whether game-based measurement warrants further investment. The specific constructs measured and the scoring methodology are documented in the accompanying publication rather than in this repository, to preserve measurement validity. See Participant Access below.

## Architecture

The instrument is a single HTML file with no external dependencies. It requires no server, no build step, and no package manager. All computation runs in the browser. No data leaves the client.

### Components

**Procedural terrain.** Noise-based generation produces four visually distinct terrain types with water features. Multiple blur passes blend tile boundaries into a continuous landscape. A seeded pseudorandom number generator (Mulberry32) ensures reproducibility across sessions when the same seed is used.

**Hexagonal grid.** The play area is divided into hexagonal cells using axial coordinates. Items are distributed across cells in clusters, so that entering a new cell reveals a variable number of items. This spatial structure creates natural decision points without explicit instruction.

**Timed events.** Two events occur during the session at fixed intervals. Each briefly alters the play environment. Both events are described to participants in a pre-game tutorial.

**Behavioral recording.** A tracker samples player position at 100ms intervals throughout the session. A calibration window at the start is excluded from analysis.

**Profile computation.** Recorded data is processed into a behavioral profile and presented to the participant after the session ends.

### Seeding strategy

The first session uses deterministic seeding. All first-time participants encounter identical terrain and item distribution. This enables direct comparison across participants who played on the same environment.

Subsequent sessions, initiated through replay or the tutorial skip option, generate new seeds. This prevents familiarity effects from confounding repeated measurement.

## Usage

The instrument is a single HTML file. Open `the-island.html` in any modern browser. To host it, enable GitHub Pages on this repository or place the file on any static web server.

## Participant Access

Distribute the game URL and this repository separately. Participants should receive only the game URL. If participants access this repository, its documentation, or the accompanying publication before playing, they may adjust their behavior in response to what they read. This would compromise measurement validity.

## Research Use

### Ethics

The post-session results screen shows participants a summary of their gameplay. For research use, obtain approval from your Institutional Review Board (IRB) or ethics committee before collecting data. Consider providing pre-play informed consent that describes data collection in general terms, and offering post-play debriefing with the option to withdraw.

### Data export

All data remains client-side by default. The internal `trackerData` object contains raw position samples, timing data, and event annotations. To collect data across participants, implement a server-side export mechanism appropriate to your protocol and consent framework.

### Validation status

This instrument is a proof of concept. It has not been validated against established psychometric measures. Before drawing inferential conclusions from game-derived profiles, a validation study should compare instrument outputs to recognized scales and assess test-retest reliability across different map seeds.

## Configuration

Key parameters appear at the top of the script block in `the-island.html`:

```javascript
var GRID=80, TILE=10, WORLD=800;      // Map grid and world size in pixels
var PLAYER_SPEED=1.0, COLLECT_DIST=20; // Movement speed and collection radius
var HEX_R=80;                          // Hexagonal cell radius in pixels
var GAME_DURATION=180;                 // Session length in seconds
var TOTAL_GEMS=60;                     // Base item count
```

Event timing, cloud parameters, and terrain generation weights are configurable within the same block.

## Project Structure

```
the-island/
├── the-island.html   # Complete instrument (single file, ~65KB)
├── README.md
├── LICENSE            # MIT
└── CITATION.cff       # Citation metadata
```

## Citation

If you use this instrument in published work, please cite it:

```bibtex
@software{the_island_2026,
  title  = {The Island: Behavioral Measurement Through Play},
  author = {Vishwajeet Pattanaik},
  year   = {2026},
  url    = {https://github.com/vpattanaik/the-island}
}
```

GitHub renders a "Cite this repository" button from [CITATION.cff](CITATION.cff).

## License

[MIT](LICENSE)
