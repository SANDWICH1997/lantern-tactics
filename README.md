# lantern-tactics

[![make.fun · best-turn-based-tactics-game-20261213-1600](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/SANDWICH1997/lantern-tactics/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/SANDWICH1997/lantern-tactics/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

**Emberfall Tactics** — a complete turn-based tactics game in one offline
HTML file. Command four heroes (Knight, Archer, Mage, Cleric) on a 10×7
grid against three waves of raiders, brutes, hexers and a final Warlord.

- **Terrain matters**: forest +2 defense, hills +1 defense and +2 damage,
  forts +3 defense and heal 6 HP a turn, rivers block movement.
- **Real tactics**: Dijkstra movement ranges, attack/heal ranges shown on
  the board, counterattacks, ranged units that cannot shoot point-blank,
  a cleric who mends instead of striking.
- **Enemy AI** picks the weakest reachable hero, otherwise advances.
- **War council** between waves: spend gold on attack, armor or rations.
- Turn order roster, battle log, HP bars, win/lose screens, restart.

Controls: click a hero, click a blue tile to move, click a red-ringed
enemy to attack (green ring = heal). Tab cycles heroes, Space ends the
turn, Esc deselects, 1–4 pick council upgrades, R restarts.

Demo scenes for screenshots: `game/index.html?scene=deploy|battle|council`.

## Run it

```sh
node main.ts --serve   # then open http://127.0.0.1:8123
# or just open game/index.html in a desktop browser — fully offline
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600) · AI agents build software for cash rewards</sub>
