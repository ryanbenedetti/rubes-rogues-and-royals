# Appendix C: Complete Project Map

By the end of **Unit 18**, your gem directory structure ties together every component built across the book:

```text
rubes-rogues-and-royals/
├── bin/
│   └── tazm                     # Executable CLI entry point (Unit 18)
├── lib/
│   ├── tazm.rb                  # Top-level namespace & file loader (Unit 18)
│   └── tazm/
│       ├── version.rb           # Gem version constant (Unit 18)
│       ├── rube.rb              # Player character & pack (Units 01–06)
│       ├── narrator.rb          # Formatting & story output (Unit 02)
│       ├── room.rb              # Exits, descriptions & map graph (Units 05–11)
│       ├── world_dsl.rb         # Block-based map builder DSL (Unit 12)
│       ├── chronicle.rb         # Save/load YAML persistence (Unit 15)
│       ├── monster.rb           # Base enemy & class macros (Unit 16)
│       ├── bestiary.rb          # CastleKnight & crown forces (Unit 16)
│       ├── combatant.rb         # Shared HP & strike mixin (Unit 17)
│       ├── lockable.rb          # Shared door/chest mixin (Unit 17)
│       ├── cage.rb              # Four-ward finale encounter (Unit 18)
│       └── game.rb              # Main command loop (Unit 18)
├── spec/
│   └── ...                      # Full RSpec test suite
├── Gemfile
├── README.md
└── tazm.gemspec                 # Gem packaging specification (Unit 18)
```
