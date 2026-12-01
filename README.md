# Momentum Clash

A small, original browser platform fighter inspired by the platform-fighting genre. It uses geometric characters and no copied game art.

## The big change: attacks cost energy

Every attack costs 28 energy. Energy refills only while a fighter is standing on a platform, so players have to choose when to attack and when to land and recover. Energy recovers gradually while grounded (about 13 energy per second). Hits add 9 damage, and higher damage makes knockback stronger. Send a rival off-screen to take a stock; first to lose all three stocks loses the match.

## Play

Open `index.html` in a modern browser and press **Start match**. It is local two-player:

- Orbit: **A / D** move, **W** jump, **F** attack
- Nova: **← / →** move, **↑** jump, **Enter** attack
- Press **Space** after a match to restart, or click **Play again**

## Rules and testing notes

- Setup: each fighter starts with 3 stocks and 100 energy on the Drift Deck.
- Legal actions: move, jump while grounded, and attack with at least 28 energy and when the attack cooldown is clear.
- Attack exception: while airborne you may attack, but you cannot recharge until you land.
- Scoring: a hit adds 9% damage; knockback grows with the target's damage.
- Boundary: falling below the arena or being launched past its side costs one stock. A fighter respawns with 55 energy and zero damage after losing a stock.
- Ending/restart: the last fighter with stocks wins. Click **Play again** or press **Space** to reset.

Repeatable checks:
1. Press Start match; both fighters and energy bars appear.
2. Hold F with Orbit at full energy; the first attack appears and energy drops to 72. Holding it cannot spend energy again until the cooldown ends.
3. Spend energy, stand on a platform, and wait; the energy bar refills gradually. Jumping pauses that refill until landing.
4. Hit Nova repeatedly, then hit again; higher damage produces a stronger launch. Launch Nova past the arena edge; a stock is removed and Nova respawns.
5. With fewer than 28 energy, press attack; no attack appears and no energy is spent. Lose all three stocks; a winner screen appears and Play again resets the match.

## Choice made about the AI code

I chose a two-player keyboard match so a classmate can directly test the push-and-launch interaction without needing online play or a computer opponent. The energy rule affects both timing and positioning: a player can spend energy for a launch now, or land on a platform to recover before attacking again.
