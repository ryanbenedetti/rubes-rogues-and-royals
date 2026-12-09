# Rubes, Rogues, and Royals

A test-driven Ruby text adventure where you play a country rube learning to cast spells in code to free **Tazm**, an imprisoned dragon held beneath Castle Oom-Sattum by the ruling monarchs.

Each unit introduces a core Ruby concept through a story beat, pairs it with failing RSpec examples, and builds toward a playable, packaged command-line game.

---

## Prerequisites & Quick Start

* **Ruby:** 4.0+
* **Bundler:** Included with Ruby

Clone the repository, install dependencies, and verify your test runner:

```bash
git clone [https://github.com/ryanbenedetti/rubes-rogues-and-royals.git](https://github.com/ryanbenedetti/rubes-rogues-and-royals.git)
cd rubes-rogues-and-royals
bundle install
bundle exec rspec
```

You can also open an interactive Ruby session at any point:

```bash
irb
```

---

## How Each Unit Works

1. **Read the Narrative Beat:** See what obstacle stands between your rube and the dragon's vault.
2. **Run the Specs:** Execute `bundle exec rspec` to watch the unit's expectations fail (`red`).
3. **Write the Ruby:** Implement the classes, methods, or modules in `lib/` until the suite passes (`green`), then refactor cleanly.

---

## Curriculum

* **Unit 01:** Ride On *(IRB REPL, Expressions, First Failing Spec & Running Ruby)*
* **Unit 02:** The Narrator *(Strings, Interpolation & Command-Line Output)*
* **Units 03–06:** Core Foundations *(Methods, Control Flow, Collections & Classes)*
* **Units 07–11:** State & Iteration *(RSpec Matchers, Mutation, Hashes & `Enumerable`)*
* **Units 12–14:** Blocks & Resilience *(Custom DSLs, Execute-Around Pattern & Exceptions)*
* **Unit 15:** Chronicling the Quest *(File I/O & YAML Serialization)*
* **Unit 16:** The Royal Bestiary *(Class Inheritance & Macros)*
* **Unit 17:** Mixin' It In *(Modules, `include`, `ancestors` & `super`)*
* **Unit 18:** Tazm's Cage *(Namespacing, Executables & Packaging a Ruby Gem)*

---

## Credits

The test-driven rhythm of red, green, refactor, and learning from the error messages, is inspired by [Learn Go with Tests](https://quii.gitbook.io/learn-go-with-tests) by Chris James. The order in which Ruby ideas are introduced, and the emphasis on blocks and on seeing how Ruby's "magic" is just Ruby, are inspired by the Ruby courses and tutorials from [The Pragmatic Studio](https://pragmaticstudio.com). All of the examples and code in this book are original. This book also has a sibling, *Peat-Bogs and Pythons*, which teaches Python in the same style.

The units were co-written (bulk-drafted) with [Claude](https://claude.ai) (an AI assistant made by Anthropic) and [Gemini](https://gemini.google.com) (an AI assistant made by Google), and refined, revised, tested, refactored, and edited by a human (Rhino Benedetti).
