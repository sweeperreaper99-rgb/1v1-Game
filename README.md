# Momentum Clash

A small, original browser platform fighter with local two-player combat. Luffy has a straw hat and red vest; Zoro has green hair and a sword detail. They are drawn as simple original shapes, with no copied One Piece art.

## The big change: attacks cost energy

Quick attacks cost 28 energy. Each fighter also has a heavy attack that costs 60 energy, hits harder, and has a longer cooldown. Both fighters can use a heavy attack, and either fighter can be launched by one. Energy refills only while grounded (about 13 energy per second), so players choose between attacking now and landing to recover. Quick hits add 9 damage; heavy hits add 16. Knockback grows with damage. Ring out a rival below or beyond the arena to take a stock; the last fighter with stocks wins.

## Play

Open `index.html` in a modern browser and press **Start match**. It is local two-player:

- Luffy: **A / D** move, **W** jump, **F** quick attack, **G** heavy attack
- Zoro: **← / →** move, **↑** jump, **Enter** quick attack, **Right Shift** heavy attack
- Press **Space** after a match to restart, or click **Play again**

## Rules and testing notes

- Setup: each fighter starts with 3 stocks and 100 energy on the Drift Deck.
- Legal actions: move, jump while grounded, quick attack with at least 28 energy, or heavy attack with at least 60 energy and its cooldown clear.
- Attack exception: while airborne you may attack, but you cannot recharge until you land.
- Scoring: quick hits add 9% damage; heavy hits add 16%. Knockback grows with the target's damage.
- Boundary: falling below the platforms or passing the side blast zones costs one stock. A fighter respawns with 55 energy and zero damage after losing a stock.
- Ending/restart: the last fighter with stocks wins. Click **Play again** or press **Space** to reset.

Repeatable checks:
1. Press Start match; both fighters and energy bars appear.
2. Press F with Luffy at full energy; the quick attack appears and energy drops to 72. A hit adds 9 damage.
3. Spend energy, stand on a platform, and wait; the energy bar refills gradually. Jumping pauses that refill until landing.
4. Press G with Luffy at full energy; the heavy attack appears and energy drops to 40. Land it on Zoro; it adds 16 damage and a stronger launch. Zoro can use the same move with Right Shift.
5. With fewer than 60 energy, press the heavy attack key; no heavy attack appears and no energy is spent. Ring out a fighter; one stock is removed. Lose all three stocks; the winner screen appears and Play again resets the match.

## Choice made about the AI code

I chose local two-player controls so a classmate can test both directions of the heavy-attack interaction without online play or a computer opponent. The energy cost and cooldown make the stronger launch a deliberate choice: players can spend 60 energy for a chance to ring out a rival, or land and recover first.
