---
status: done
---
# Lunar spell and unusual shop methods

## Next action

Measure the full tick-manipulated snake-weed and Sanfew-serum route in game to replace the provisional gathering and action-time assumptions.

## Scope

Add profitable Lunar spell methods that are absent from the catalogue and add shop-pack methods suggested by the project's unusual money-making research. Recharge Dragonstone and Plank Make already exist, so they are not duplicated.

## Acceptance

- Tan Leather, Spin Flax, Superglass Make, Humidify, and Hunter Kit use verified mechanics, sourced rates, item IDs, requirements and runes.
- Expected Superglass Make yield is modelled as an average, not a guaranteed integer output.
- Sandworm one-pack and ten-pack variants, plus bone bolt shop packs, have separate NPC purchase costs, output items and requirements, with provisional cycle estimates that count pack purchases and openings and retain a distinct hop-only ceiling.
- Bandit's brew, limestone and spades are added from the live unusual-method list with verified NPC stock, costs and access requirements, plus provisional cycle estimates and a separate hop-only ceiling.
- Each enabled method has a verified OSRS Wiki audit record.
- The catalogue is validated, CI passes, and the change is merged to `master`.

## Shop-hop cycle timing follow-up

The prior model used the seven-second world-hop interval as the full cycle for ten shop-hopping methods. Their configured rate now includes a provisional 0.6-second tick per shop-open action, transaction action, and pack-opening action. Full-stocking Baba Yaga's 250 astral runes uses five Buy-50 transaction actions. Bone-bolt cycles open two packs. Travel, banking, and GE offer time remain excluded, so these are estimates rather than measured end-to-end rates. The mixed-hide method keeps its separate guide-based throughput estimate.

The sandworm entry now explicitly distinguishes two quantities:

- One pack per world: 100 sandworms at 9,000 gp, with an 8.8-second provisional cycle and about 409.1 worlds/hour.
- Ten packs per world: 1,000 sandworms for 94,050 gp at the 1% shop price change per pack, with a 19.6-second provisional cycle and about 183.7 worlds/hour (roughly 180).

Both rates count the seven-second hop, one shop-open action, pack purchases and pack openings at 0.6 seconds per action. Both exclude travel, banking and GE offer time. These rates remain provisional. The ten-pack mechanical rate would output about 180,000 sandworms/hour, far above recent daily GE volume, so executable GP/hour must remain constrained by the market-capacity model.

- Source for tick length and shop batch sizes: [Game tick](https://oldschool.runescape.wiki/w/Game_tick), [Shop](https://oldschool.runescape.wiki/w/Shop).
- Sources for pack size and shop price: [Sandworms](https://oldschool.runescape.wiki/w/Sandworms), [Tynan's Fishing Supplies](https://oldschool.runescape.wiki/w/Tynan%27s_Fishing_Supplies).
- PR #44 merged to `master` as `30ce7d66406c80bc86ab568deb59e1cc820a4d1b`.
- CI run 227 passed: catalogue test job and Chromium/Firefox browser acceptance.

## Validation

- PR #38 merged to `master` as `77eb10dcbb4587d406166604da3cf3a0f4044e5c`.
- CI run 214 passed: 244 tests; Chromium and Firefox browser acceptance passed.
- The live Pages site loaded with the new Tan Leather, Spin Flax, and Humidify entries.
- PR #39 added Bandit's brew, Papyrus and Spades; PR #40 fixed YAML formatting required by the publish workflow; PR #41 corrected the Hunter Kit output mapping from item ID 598 to Unlit torch ID 596; PR #42 replaced Papyrus with Limestone because the app had no usable current Papyrus price.
- PR #42 CI passed the test and browser-acceptance jobs. The master refresh run `46018065761` completed successfully.
- The published catalogue was checked on 2026-11-27. It shows Bandit's brew, Limestone from Razmire and Spades; the merged Lunar catalogue includes Recharge Dragonstone jewelry and other spell methods.
- PR #44 corrected shop-hop throughput to include shop interactions and pack openings; the current rate model remains provisional until an end-to-end loop is measured.
- PR #48 CI run 242 passed: catalogue test and Chromium/Firefox browser acceptance. The Tynan catalogue now distinguishes one-pack and ten-pack routes; the 19.6-second ten-pack cycle remains provisional.

## Sources and limitation

- [Recharge Dragonstone](https://oldschool.runescape.wiki/w/Recharge_Dragonstone)
- [Tan Leather](https://oldschool.runescape.wiki/w/Tan_Leather)
- [Spin Flax](https://oldschool.runescape.wiki/w/Spin_Flax)
- [Superglass Make](https://oldschool.runescape.wiki/w/Money_making_guide/Casting_Superglass_Make)
- [Humidifying clay](https://oldschool.runescape.wiki/w/Money_making_guide/Humidifying_clay)
- [Filling buckets with water](https://oldschool.runescape.wiki/w/Money_making_guide/Filling_buckets_with_water)
- [Hunter kit](https://oldschool.runescape.wiki/w/Money_making_guide/Casting_Hunter_kit)
- [Tynan's Fishing Supplies](https://oldschool.runescape.wiki/w/Tynan%27s_Fishing_Supplies)
- [Nardok's Bone Weapons](https://oldschool.runescape.wiki/w/Nardok%27s_Bone_Weapons)
- [The Big Heist Lodge](https://oldschool.runescape.wiki/w/The_Big_Heist_Lodge)
- [Razmire Builders Merchants](https://oldschool.runescape.wiki/w/Razmire_Builders_Merchants)
- [Limestone](https://oldschool.runescape.wiki/w/Limestone)
- [Spade](https://oldschool.runescape.wiki/w/Spade)
- [User-provided unusual money-making site](https://unusualmoneymaking.com/)

The live unusual-method page displayed 118 Unusual Methods and 14 Special Methods when reviewed on 2026-11-27. Bandit's brew, limestone and spades were added from that list. OSRS Wiki shop data supplies the configured NPC prices, stock and access requirements; the limestone model buys one item per world at the fully stocked 10 gp price. Market proceeds use the app's live price and liquidity model. The ten methods that previously used the seven-second hop-only ceiling now use a provisional cycle-time estimate. One 0.6-second game tick is budgeted for each shop-open action, purchase or sale transaction, and pack opening. The hop-only ceiling remains 3600 / 7 = 514.3 cycles/hour. The mixed-hide method retains its separate guide-based throughput estimate.


## Tick-manipulated snake weed and Sanfew serum

Snake weed cannot be sold on the Grand Exchange, so it is included as a gathered input in one combined Sanfew-serum method rather than shown as a standalone cash-making row. The method uses live GE prices for Super restore(4), unicorn horn dust, nail beast nails and Sanfew serum(4).

The provisional rate combines 500 snake weed per hour from a community tick-manipulation demonstration with one herb-clean action and three manual potion additions. The Sanfew Wiki page lists two ticks per addition, at 0.6 seconds per tick. The resulting estimate is 7.2 seconds gathering + 0.6 seconds cleaning + 3 × 1.2 seconds additions = 11.4 seconds per serum, or about 315.8 per hour. This is an estimate, not a measured route rate; Herblore level affects snake-weed gathering success, and travel, banking, inventory changes and GE offers are excluded.

- Requirements: 65 Herblore and Zogre Flesh Eaters.
- Sources: [Snake weed](https://oldschool.runescape.wiki/w/Snake_Weed), [Sanfew serum](https://oldschool.runescape.wiki/w/Sanfew_serum), [Making Sanfew serum(4)](https://oldschool.runescape.wiki/w/Money_making_guide/Making_sanfew_serum%284%29), [Tick manipulation](https://oldschool.runescape.wiki/w/Tick_manipulation), [500+/hour community demonstration](https://www.youtube.com/watch?v=Sy1RDhrw9WQ).


## Recharge Dragonstone search visibility

On 2026-11-30, the live Money Makers page showed the Fountain of Rune routes for a recharge search under its default Profitable only filter. Switching Profitability to All exposed the three Lunar Recharge Dragonstone conversions. Their expected executable GP/h was negative or unavailable at inspection, which caused the filter to hide them. The method titles now include Recharge Dragonstone (Lunar spell), and the page reports matching methods hidden by Profitable only with a link to show all matches. Spell mechanics and profit calculations are unchanged.

- PR #47 CI run 239 passed on code commit `14fdb069900e50357212a8445f7f61003d142d48`: the repository test job and browser acceptance in Chromium and Firefox.
