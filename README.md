# Rubes, Rogues, and Royals

A test-driven text adventure that teaches Ruby. Every chapter is a quest: you get a failing spec, write the code that fixes it, and the story moves forward. And from Unit 2 on, there's a game you can run at the end of every unit.

## The story

Beneath Castle Oom-Sattum, the last dragon of an ancient line is imprisoned. His name is Tazm, and King Urik and Queen Hiyo are draining his fire to power their tower. They've told the whole kingdom he's a monster. Can you, a seemingly harmless country rube, write the spells that set him free?

## How it works

Each unit follows the same run:

1. **The hook:** a story beat that creates a need
2. **The quest log:** the failing specs that define the goal
3. **Red, green, refactor:** tiny steps, driven by the error messages
4. **Run the game:** `ruby bin/adventure` gains one new thing every unit
5. **In the wild:** where the idea shows up in real Ruby code
6. **Loot:** a recap, plus optional side quests

The campaign is continuous. Each unit builds on the code from the last, so the game you write in Unit 1 is still running in the finale.

## Units

Titles and concepts for units that aren't drafted yet may change as they're written.

| Unit | Quest | Concepts | Status |
|------|-------|----------|--------|
| 0 | Setting Up Camp | the terminal, installing Ruby and Git, Bundler, RSpec, reading a failure | Drafted |
| 1 | The Ability Check | methods, integers, integer division, `floor`, `eq` vs `eql` | Drafted |
| 2 | The Narrator | strings, interpolation, `format`, `join`, ternaries, `bin/adventure`, `bin/console` | Drafted |
| 3 | The Room | classes, `initialize`, `attr_reader`, symbols, a first look at hashes, constants, `let` | Drafted |
| 4 | The Command Loop | `case`, `split`, `gets`, `nil`, keyword arguments, injected input and output, `private`, the walkthrough spec | Drafted |
| 5 | The Backpack | arrays, `each`, truthiness and `empty?`, mutation while iterating, `while`, `%`, `fetch` | Drafted |
| 6 | The Character Sheet | hashes in depth, `fetch`, the shared-default trap, `Struct` and `Data` | Planned |
| 7 | The Armor Class | table-driven specs, `product`, `rspec -e`, `select`, `reject`, `detect`, `any?`, `sum`, defaults in `Data` | Drafted |
| 8 | Loaded Dice | testing randomness, dependency injection, lambdas, `Method` objects, closures, shared spec helpers | Drafted |
| 9 | The Ambush | state and behavior, `self.` and setters, duck typing, `attr_accessor`, a first fight | Drafted |
| 10 | Spoils | modules as containers, constants, `::`, `def self.`, `map`, `reduce`, `partition`, `freeze` | Drafted |
| 11 | The Turn Order | writing your own `each`, `yield`, `include Enumerable`, `sort_by`, stable sorting | Drafted |
| 12 | Rooms Built With Blocks | block initializers, `&block`, `instance_eval`, building a DSL | Drafted |
| 13 | Lights Out | execute-around and toggle-around, `ensure`, a torch that always goes back | Drafted |
| 14 | When Things Go Wrong | `raise`, `rescue`, custom error classes, failing early, `raise_error` | Drafted |
| 15 | Saving the Game | file I/O, `File.open` blocks, YAML, `safe_load`, the world as a data file | Drafted |
| 16 | The Bestiary | inheritance, class-level macros, `define_method` | Planned |
| 17 | Mixin' It In | mixins | Planned |
| 18 | Tazm's Cage | namespaces, `.gemspec`, publishing a gem, the finale | Planned |

Chapters live in [`units/`](units/). The game code lives in [`lib/`](lib/), the specs in [`spec/`](spec/), and the programs you run in [`bin/`](bin/).

## Setup

You need Ruby 3.3 or newer and Git. Unit 0 walks through installing both.

```bash
git clone https://github.com/<your-username>/rubes-rogues-and-royals.git
cd rubes-rogues-and-royals
bundle install
```

Run the specs:

```bash
bundle exec rake
```

Play the game (from Unit 2 on):

```bash
ruby bin/adventure
```

Poke at the game's code interactively:

```bash
ruby bin/console
```

## Following along

The code is tagged at the end of every unit. If you get stuck, check out the tag for the previous unit and continue from a known-good state:

```bash
git checkout unit-01-done
```

Return to the latest with `git checkout main`.

## Credits

The test-driven rhythm of red, green, refactor, and learning from the error messages, is inspired by [Learn Go with Tests](https://quii.gitbook.io/learn-go-with-tests) by Chris James. The order in which Ruby ideas are introduced, and the emphasis on blocks and on seeing how Ruby's "magic" is just Ruby, are inspired by the Ruby courses and tutorials from [The Pragmatic Studio](https://pragmaticstudio.com). All of the examples and code in this book are original. This book also has a sibling, *Peat-Bogs and Pythons*, which teaches Python in the same style.

The units were co-written (bulk-drafted) with [Claude](https://claude.ai, an AI assistant made by Anthropic) and refined, revised, tested, refactored, and edited by a human (Rhino Benedetti).
