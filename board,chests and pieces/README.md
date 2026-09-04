# Neon Heights — 9 League Board Designs

One JSON file per league (`league_N_<board-name>.json`). Every board keeps the
**exact same 40-space topology, space types, and layout** as League 1
(`board_library.gd`) — same corner positions (0/10/20/30), same district
grouping, same transport/utility/tax/event/community placement. Only three
things change per league:

1. **Names** — every property, transport line, utility, tax, event terminal,
   and community hub is reskinned to the league's theme.
2. **Economy** — rent, rent-level brackets, tax amounts, and card cash
   effects are scaled by a **cumulative +4% per league** multiplier
   (League 1 = 1.00x, League 9 = ~1.37x). **Purchase prices and building
   costs are held constant across every league on purpose** — this keeps
   entry cost to owning property identical everywhere, so the escalating
   pool entry fee and medal requirements (tracked separately) stay the only
   "big" difficulty levers, exactly as discussed: board difficulty barely
   moves, competition and stakes do the heavy lifting.
3. **Flavor text** — Event and Community Chest cards keep the same 12 + 10
   effects and structure as the base deck, reworded per theme (authority
   name, power-word, jail name, transport vehicle) with amounts scaled by
   the same multiplier.

## League summary

| League | Theme | Board Name | Difficulty Direction | Rent Multiplier |
|---|---|---|---|---|
| 1 | Classic | Classic City | Standard | 1.0000 |
| 2 | Modern | Metro Heights | Slightly faster economy | 1.0400 |
| 3 | Tropical | Tropical Island | More expensive economy | 1.0816 |
| 4 | Wild West | Frontier Town | Tougher property strategy | 1.1249 |
| 5 | Fantasy | Royal Kingdom | Advanced | 1.1699 |
| 6 | Cyberpunk | Neon City | High intensity | 1.2167 |
| 7 | Arctic | Frozen Empire | Expert | 1.2653 |
| 8 | Space | Galactic Colony | Very difficult | 1.3159 |
| 9 | Legendary | The Final Dominion | Ultimate | 1.3686 |

## JSON structure

```
{
  "league": 5,
  "theme": "Fantasy",
  "board_name": "Royal Kingdom",
  "visual_identity": "...",
  "difficulty_direction": "Advanced",
  "cumulative_rent_multiplier": 1.16985856,
  "spaces": [ { "id": 0..39, "type": "...", "name": "...", ... } ],
  "event_cards": [ {...} ],      // 12 cards
  "community_cards": [ {...} ]   // 10 cards
}
```

Space `type` values: `START`, `PROPERTY`, `TRANSPORT`, `UTILITY`, `TAX`,
`EVENT`, `COMMUNITY`, `DETENTION`, `FREE_PARK`, `GO_TO_DETENTION`.

Card `effect` values match `CardData.Effect` in your existing
`card_library.gd`: `GAIN_CREDITS`, `PAY_CREDITS`, `COLLECT_FROM_EACH`,
`PAY_EACH`, `MOVE_RELATIVE`, `MOVE_TO_SPACE`, `GO_TO_DETENTION`,
`REPAIR_PER_BUILDING`, `GET_OUT_CARD`.

## Wiring this into Godot

Each file maps 1:1 onto a `build_board_leagueN()` you'd add to
`board_library.gd` (or, cleaner, a single `build_board(league: int)` that
loads the matching JSON at runtime via `FileAccess` + `JSON.parse_string()`
and constructs `SpaceData`/`PropertyData`/`CardData` from it — avoids hand
duplicating 9 near-identical GDScript functions). `district_color_group` on
each property maps directly to the existing `DISTRICT_COLORS` dictionary,
so board coloring needs no changes.

## Utility rent note

Utility rent in the base game is dice-roll-based (a multiplier on the dice
total), not a fixed number, so it isn't part of the flat rent-scaling system
— that's called out per-utility-space in each file. If you want utility
rent to also scale with league, that'd need to be a separate multiplier
applied at resolution time in `game_manager.gd`, not baked into board data.
