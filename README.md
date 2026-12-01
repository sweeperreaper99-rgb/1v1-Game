# One Piece Battle

A local two-player ship-deck fighter with detailed, hand-drawn Luffy- and Zoro-inspired characters. Luffy throws a visible punching fist when attacking; Zoro sweeps all three of his swords through an attack arc. They have human-like heads, torsos, arms, legs, feet, facial details, and recognizable costume colors: Luffy wears his straw hat, red vest, blue shorts, and sandals; Zoro has green hair, a white shirt, green waist wrap, dark pants, and sword details. The Going Merry, sea, and pirate-style parchment menu are also drawn from original shapes rather than copied game art. The full page uses a deep ocean backdrop, side rigging ropes, flying seagulls, and wood-and-rope fighter status panels.

## Big change: energy attacks and mega knockouts

Quick attacks cost 28 energy. Heavy attacks cost 60 energy and have a longer cooldown. Energy refills gradually only while a fighter is standing on the Going Merry deck. A quick hit adds 9 damage; a heavy hit adds 16, and knockback grows with damage.

If a heavy attack lands while its target is already above 75% damage, it immediately knocks that fighter out of the Going Merry and removes one stock. At exactly 75% or below, the heavy still adds damage and strong knockback, but does not trigger the guaranteed mega knockout. Falling below the ship or passing a side blast zone also removes one stock. The last fighter with stocks wins.

## Play

Open `index.html` in a modern browser. On the pirate captain’s notice-board menu, press **Set sail** to start.

- Luffy: **A / D** move, **W** jump, **F** quick attack, **G** heavy attack
- Zoro: **← / →** move, **↑** jump, **Enter** quick attack, **Right Shift** heavy attack
- Press **Space** after a match to restart, or click **Sail again**

## Rules

- Setup: both players start on the Going Merry deck with 3 stocks and 100 energy. The deck is the only platform; there are no invisible floating platforms.
- Move left or right at any time. Jump is legal only while standing on the ship deck.
- Quick attacks require 28 energy and a clear quick-attack cooldown. Heavy attacks require 60 energy and a clear heavy-attack cooldown. Both attacks work in the air, but energy only refills while grounded on the ship deck.
- A quick hit adds 9 damage; a heavy hit adds 16. Knockback increases as target damage rises.
- Heavy-hit exception: if the target's damage is already greater than 75% when hit, the target immediately loses one stock, then respawns with zero damage and 55 energy.
- Ring-out: falling below the ship or passing a side blast zone costs one stock. Losing the final stock ends the match.
- Restart by clicking **Play again** or pressing **Space** after the match ends.

## Repeatable test cases

1. **Normal start:** Press Set sail. Expect Luffy, Zoro, the ship, the sea, and both energy bars to appear.
2. **Quick hit:** Move Luffy near Zoro, face him, and press F with 100 energy. Expect the energy bar to drop to 72 and a successful hit to add 9 damage.
3. **Heavy hit:** Press G with 100 energy. Expect the energy bar to drop to 40. Land the hit; expect 16 damage and a larger launch. Zoro can use the same attack with Right Shift.
4. **Threshold boundary:** Arrange for a target to have exactly 75 damage, then land a heavy hit. Expect no guaranteed mega knockout. Repeat with target damage above 75; expect one stock to be removed immediately and the target to respawn.
5. **Invalid energy:** With fewer than 60 energy, press the heavy key. Expect no heavy attack and no energy spent. Stand on the ship deck to recover energy.
6. **Match end and restart:** Lose all three stocks. Expect a winner screen; click Sail again or press Space to restore both fighters to 3 stocks.

Luffy visibly punches with his fist and Zoro swings all three swords during attacks. Only the visible ship deck has collision, so there are no invisible floating platforms. The 60-energy cost and heavy cooldown make the mega knockout a deliberate choice: players can spend energy to risk a powerful launch or land and recover first.
