# WorldCupSim

Every World Cup from 2026 to 2058, played out match by match: qualifying in every
confederation, the draw, the group stage, the knockout bracket and the golden boot race.
Each match is simulated from the squads, with goals, cards, injuries and shootouts, and
any of them can be replayed on a 2D pitch.

- **Match engine** (`js/simulation.js`): attack, midfield and defence ratings set each
  side's expected goals; the score comes from a correlated Poisson, so draws show up
  about as often as in real football.
- **What moves a result:** home advantage, form over the last five games, playstyle,
  fatigue, injuries and suspensions.
- **Formats:** the real 48-team World Cup, a 64-team version and a 256-team super cup.

Plain JavaScript, no build step. Serve the folder (for example `npx serve .`) and open
`index.html`.

World Cup logos in `data/` belong to FIFA and are used here for a non-commercial fan
project.
