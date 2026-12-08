# The Island

A browser-based instrument for behavioral measurement through gameplay.

**[Try it](https://vpattanaik.github.io/the-island)**

## Overview

The Island presents participants with a three-minute exploration game on a procedurally generated island. As participants navigate terrain and collect gems, the instrument records behavioral data as a byproduct of play. After the session, participants receive a profile derived from their gameplay.

The instrument serves two purposes: as a research tool for investigators studying alternatives to self-report behavioral assessment, and as a demonstration for stakeholders evaluating whether game-based measurement warrants further investment. The specific constructs measured and the scoring methodology are documented in the accompanying publication rather than in this repository, to preserve measurement validity. See Participant Access below.

## Architecture

The instrument is a single HTML file with no external dependencies. It requires no server, no build step, and no package manager. All computation runs in the browser. No data leaves the client.

### Components

**Procedural terrain.** Noise-based generation produces four visually distinct terrain types with water features. Multiple blur passes blend tile boundaries into a continuous landscape. A seeded pseudorandom number generator (Mulberry32) ensures reproducibility across sessions when the same seed is used.

**Hexagonal grid.** The play area is divided into hexagonal cells using axial coordinates. Gems are distributed across cells in clusters, so that entering a new cell reveals a variable number of gems.

**Timed events.** Two events occur during the session at fixed intervals. Each briefly alters the play environment. Both events are described to participants in a pre-game tutorial.

**Behavioral recording.** A tracker samples player position at 100ms intervals throughout the session. Each click is recorded as a vector (origin, angle, distance, timestamp). Gem positions are snapshotted at game start. A calibration window at the start is excluded from analysis.

**Vector analysis.** At session end, each recorded click is analyzed as a vector relative to the game state at the moment it occurred: its angle to the nearest visible gem, whether it pointed toward unvisited territory, and how many hex cell boundaries its path crossed. Gems are classified by whether the player targeted them (visible before clicking) or discovered them (found by entering a new hex).

**Profile computation.** Vector analysis outputs are normalized into a six-axis behavioral profile and presented to the participant. A radar chart shows where the player falls within the achievable range on each dimension.

### Seeding strategy

The first session uses deterministic seeding. All first-time participants encounter identical terrain and gem distribution. This enables direct comparison across participants who played on the same environment.

Subsequent sessions, initiated through replay or the tutorial skip option, generate new seeds. This prevents familiarity effects from confounding repeated measurement.

## Usage

The instrument is a single HTML file. Open `index.html` in any modern browser. To host it, enable GitHub Pages on this repository or place the file on any static web server.

### Two modes

The default view includes a second results page that explains the research parallels behind each measured dimension. This is designed for stakeholder demonstrations, where the goal is to show authorities what the instrument captures and why it matters.

For research use, append `?experiment` to the URL. This hides the second page so that participants see only their behavioral profile, with no construct names or research framing exposed.

- Stakeholder demo: the base URL (as linked above)
- Participant access: append `?experiment` to the base URL

## Participant Access

Distribute the `?experiment` URL to participants, not the base URL or this repository. If participants access the base URL, this repository, its documentation, or the accompanying publication before playing, they may adjust their behavior in response to what they read. This would compromise measurement validity.

## Research Use

### Ethics

The post-session results screen shows participants a summary of their gameplay. For research use, obtain approval from your Institutional Review Board (IRB) or ethics committee before collecting data. Consider providing pre-play informed consent that describes data collection in general terms, and offering post-play debriefing with the option to withdraw.

### Data export

All data remains client-side by default. The internal `trackerData` object contains raw position samples, timing data, and event annotations. To collect data across participants, implement a server-side export mechanism appropriate to your protocol and consent framework.

### Validation status

This instrument is a proof of concept. It has not been validated against established psychometric measures. Before drawing inferential conclusions from game-derived profiles, a validation study should compare instrument outputs to recognized scales and assess test-retest reliability across different map seeds.

## Configuration

Key parameters appear at the top of the script block in `index.html`:

```javascript
var GRID=80, TILE=10, WORLD=800;      // Map grid and world size in pixels
var PLAYER_SPEED=1.0, COLLECT_DIST=20; // Movement speed and collection radius
var HEX_R=80;                          // Hexagonal cell radius in pixels
var GAME_DURATION=180;                 // Session length in seconds
var TOTAL_GEMS=60;                     // Base gem count
var CLOUD_TIME=75, STORM_TIME=120;     // Event timing in seconds
```

Terrain generation weights are also configurable within the same block.

## Project Structure

```
the-island/
├── index.html   # Complete instrument (single file)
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
