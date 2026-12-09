# Unit 10: Spoils

*Concepts: modules as containers, constants, `::`, module methods (`def self.`), `map`, `reduce`, `partition`, `freeze`*

## The story so far

The goblin falls with a clatter, and the tunnel goes quiet. Your lantern wobbles over the crystal, and something glints in the dead creature's fist. You pry the fingers open.

Goblins hoard shiny things, and this one was no exception. Look closer, and the whole floor of the tunnel is scattered with beads, coins, and fragments of things that were once expensive. Tazm's fire has been feeding this place for years, and the royals have been taking more than his flame.

Every fight should leave something behind. But *what* drops shouldn't be decided by the fight. It should be decided by a **table**, kept in one place, rolled on with a die. In this unit you build a treasure trove.

## The quest log

By the end of this unit, these specs will pass:

- [ ] A treasure remembers its name and value
- [ ] A loot table holds six treasures, from trinkets up to a dragon scale
- [ ] Rolling on the table (with dice you hand in) picks a treasure
- [ ] A hoard narrates as a list of treasures, with its total value
- [ ] The most valuable treasure can be picked out of a hoard
- [ ] A hoard can be split into valuables and trinkets
- [ ] Defeating a monster drops treasure into your hoard, and `hoard` shows it

## Before you start

Run `bundle exec rake`. Everything from Units 1 through 9 should be green. All new code goes in `lib/` and `spec/`.

## Part 1: A module for the loot

So far your code has been organized in two ways: top-level methods (`ability_modifier`) and classes (`Room`). A class is a factory for objects. But what about a group of related constants and methods that you *don't* want to make objects from? A loot table isn't a thing you create many copies of. There's just one.

For that, Ruby has **modules**. A module is like a class, but you can't make objects from it. It's a labeled container for constants and methods. You've already used built-in ones:

```ruby
Math::PI           # => 3.141592653589793
Math.sqrt(16)      # => 4.0
```

`Math` is a module. `PI` is a constant inside it, and you reach inside with the **scope resolution operator**, `::`. `sqrt` is a **module method**, which you call on the module itself. Try making an object from one:

```ruby
Math.new
# NoMethodError: undefined method 'new' for module Math
```

Modules can't be instantiated. They're just containers.

### Write the spec first

Create `spec/loot_spec.rb`:

```ruby
require "loot"

RSpec.describe Loot do
  describe "Treasure" do
    it "remembers its name and value" do
      ring = Loot::Treasure.new("silver ring", 25)

      expect(ring.name).to eq("silver ring")
      expect(ring.value).to eq(25)
    end
  end
end
```

Notice `Loot::Treasure`: the treasure lives *inside* the module. That keeps the name `Treasure` from colliding with anything else, which will matter more as the game grows.

```
LoadError:
  cannot load such file -- loot
```

Create `lib/loot.rb`. Module names, like class names, start with a capital letter:

```ruby
module Loot
  Treasure = Data.define(:name, :value)
end
```

Green. `Data` is just as at home in a module as at the top level.

### The table

Add specs for the table itself:

```ruby
  describe "TABLE" do
    it "holds six treasures" do
      expect(Loot::TABLE.size).to eq(6)
    end

    it "is ordered from the cheapest treasure to the most valuable" do
      values = Loot::TABLE.map(&:value)

      expect(values).to eq(values.sort)
    end

    it "can't be changed" do
      expect(Loot::TABLE).to be_frozen
    end
  end
```

`map(&:value)` asks every treasure for its value, and gives you an array of the answers. (We'll look at both `map` and that `&:value` shorthand in a moment.)

```
NameError:
  uninitialized constant Loot::TABLE
```

Add it:

```ruby
module Loot
  Treasure = Data.define(:name, :value)

  TABLE = [
    Treasure.new("copper coin", 2),
    Treasure.new("glass bead", 5),
    Treasure.new("silver ring", 25),
    Treasure.new("jade idol", 40),
    Treasure.new("ruby shard", 75),
    Treasure.new("dragon scale", 100)
  ].freeze
end
```

`.freeze` locks the array, so nobody can add to it or reorder it while the game is running. Run `bundle exec rake`. Green. (A frozen array still holds the same `Treasure` objects, and those are already unchangeable because they're `Data`. Between the two, the table is solid.)

### Rolling on the table

Now a **module method**: something you call on `Loot` itself. You'll hand it dice, just like in Unit 8. Add:

```ruby
  describe ".drop" do
    it "picks the treasure the dice point to" do
      expect(Loot.drop(roller: loaded_dice(1)).name).to eq("copper coin")
      expect(Loot.drop(roller: loaded_dice(4)).name).to eq("jade idol")
      expect(Loot.drop(roller: loaded_dice(6)).name).to eq("dragon scale")
    end

    it "always picks something from the table when it rolls real dice" do
      100.times do
        expect(Loot::TABLE).to include(Loot.drop)
      end
    end
  end
```

```
NoMethodError:
  undefined method 'drop' for module Loot
```

Define a method on the module itself using `def self.name`. Inside a module definition, `self` is the module being defined, so `def self.drop` creates a method you call as `Loot.drop`:

```ruby
require_relative "dice"

module Loot
  # ...

  def self.drop(roller: method(:roll_die))
    TABLE.fetch(roller.call(TABLE.size) - 1)
  end
end
```

The roller is asked for a die with `TABLE.size` sides (six). Because arrays count from zero, a roll of 1 becomes index 0. `fetch` raises an error if a bad roll somehow gets through. Run `bundle exec rake`. Green.

The table is data, and the rule for rolling on it is code, and both live in one tidy module.

## Part 2: Play with map, reduce, and partition

Before you work with a hoard of treasure, try three of Ruby's most useful collection methods. In `irb` (`bundle exec irb -Ilib`), make an array of values:

```ruby
values = [2, 25, 100, 5]
```

### map: transform every element

```ruby
values.map { |value| value * 2 }     # => [4, 50, 200, 10]
values                               # => [2, 25, 100, 5]   (unchanged)
```

`map` runs the block on every element and collects the results into a **new array** of the same length. The original is untouched. (There's a `map!` that changes the array in place. Methods that end in `!` are the dangerous ones. Be wary.)

And remember `map(&:capitalize)` from Unit 2 and `map(&:value)` just now? When a block just calls a single method with no arguments on each element, `&` turns a symbol into a block that calls that method:

```ruby
values.map { |value| value.even? }   # => [true, false, true, false]
values.map(&:even?)                  # => [true, false, true, false]
```

### reduce: boil a collection down to one thing

```ruby
values.reduce(0) { |sum, value| sum + value }     # => 132
```

`reduce` walks through the collection carrying a running result. The block takes two things: the result so far (`sum`) and the next element (`value`). Whatever the block returns becomes the running result for the next element. The `0` is where the running result starts. Leave it off, and the first element is used instead:

```ruby
values.reduce { |biggest, value| value > biggest ? value : biggest }   # => 100
values.reduce(:+)                                                      # => 132   (a shorthand)
[].reduce { |a, b| a + b }                                             # => nil   (nothing to start from)
```

(`sum`, which you used in Unit 6, is just `reduce` for the most common case.)

### partition: split in two

```ruby
big, small = values.partition { |value| value >= 25 }
big      # => [25, 100]
small    # => [2, 5]
```

`partition` returns **two arrays**: first the elements for which the block was true, then the rest. You can pick them apart with multiple assignment, just as you did with `verb, noun` in Unit 4.

Spend a few minutes experimenting. Try `map` on a hash. Try `reduce` to multiply. Try `partition` with `even?`. Then put them to work.

## Part 3: The hoard

A **hoard** is the treasure the hero has collected: an array of `Treasure` objects. Three questions come up right away: how much is it worth, what's the best thing in it, and which pieces are real valuables? Add specs to `spec/loot_spec.rb`:

```ruby
  describe "questions about a hoard" do
    let(:coin) { Loot::TABLE[0] }
    let(:ring) { Loot::TABLE[2] }
    let(:scale) { Loot::TABLE[5] }
    let(:hoard) { [coin, ring, scale] }

    it "adds up the value" do
      expect(Loot.total_value(hoard)).to eq(127)
      expect(Loot.total_value([])).to eq(0)
    end

    it "finds the most valuable treasure" do
      expect(Loot.most_valuable(hoard)).to be(scale)
    end

    it "has no most valuable treasure when the hoard is empty" do
      expect(Loot.most_valuable([])).to be_nil
    end

    it "sorts valuables from trinkets" do
      valuables, trinkets = Loot.sort_out(hoard)

      expect(valuables).to eq([ring, scale])
      expect(trinkets).to eq([coin])
    end
  end
```

```
NoMethodError:
  undefined method 'total_value' for module Loot
```

Each is one of the tools you just played with. Add a constant to name the dividing line between a valuable and a trinket, and the three methods:

```ruby
  VALUABLE_AT = 25

  def self.total_value(treasures)
    treasures.reduce(0) { |sum, treasure| sum + treasure.value }
  end

  def self.most_valuable(treasures)
    treasures.reduce { |best, treasure| treasure.value > best.value ? treasure : best }
  end

  def self.sort_out(treasures)
    treasures.partition { |treasure| treasure.value >= VALUABLE_AT }
  end
```

Run `bundle exec rake`. Green, including the empty hoard: `reduce(0)` starts at zero so the answer is `0`, and the version without a starting value returns `nil`, which is what the spec expects. (`max_by` would also do the job for `most_valuable`. Try it as a side quest.)

### Narrating a hoard

Now a sentence for the player. Add `require "loot"` at the top of `spec/narrator_spec.rb`, and add:

```ruby
RSpec.describe "describe_hoard" do
  it "lists each treasure, the total, and the split" do
    hoard = [Loot::TABLE[0], Loot::TABLE[2]]

    expect(describe_hoard(hoard)).to eq(
      [
        "Your hoard:",
        "  copper coin (worth 2)",
        "  silver ring (worth 25)",
        "Total value: 27.",
        "Valuables: 1, trinkets: 1."
      ].join("\n")
    )
  end

  it "says so when nothing has been found" do
    expect(describe_hoard([])).to eq("You haven't found any treasure yet.")
  end
end
```

Require `loot` at the top of `lib/narrator.rb`, and add `describe_hoard`:

```ruby
require_relative "abilities"
require_relative "loot"

# ...

def describe_hoard(treasures)
  return "You haven't found any treasure yet." if treasures.empty?

  valuables, trinkets = Loot.sort_out(treasures)
  entries = treasures.map { |treasure| "  #{treasure.name} (worth #{treasure.value})" }
  summary = [
    "Total value: #{Loot.total_value(treasures)}.",
    "Valuables: #{valuables.size}, trinkets: #{trinkets.size}."
  ]

  (["Your hoard:"] + entries + summary).join("\n")
end
```

Run `bundle exec rake`. Green. That's a good moment to notice: in the span of a few lines, you used `partition`, `map`, `reduce` (inside `total_value`), and `join`, and each does one clear thing.

## Part 4: The hero's hoard

The hero needs somewhere to keep what's found. Add `require "loot"` at the top of `spec/character_spec.rb`, and add:

```ruby
  it "starts with no treasure" do
    expect(Character.new(name: "Wren").treasures).to eq([])
  end

  it "does not share its treasure with other characters" do
    first = Character.new(name: "Wren")
    second = Character.new(name: "Corin")

    first.treasures << Loot::TABLE[0]

    expect(second.treasures).to eq([])
  end
```

Add the field and a default of a fresh array in `lib/character.rb`:

```ruby
Character = Struct.new(:name, :abilities, :backpack, :hit_points, :treasures,
                       keyword_init: true) do
  def initialize(name:, abilities: {}, backpack: Backpack.new, hit_points: 10, treasures: [])
    super(name: name, abilities: abilities, backpack: backpack,
          hit_points: hit_points, treasures: treasures)
  end
```

(The rest of the block stays as it was.) Both specs pass, because default arguments are fresh each time. Green.

### Dropping loot when a monster dies

Now the game. This changes behavior you already specified in Unit 9, so **change the specs first**. In `spec/game_spec.rb`, in the `describe "a fight"` group, update the "defeats the monster" example. A defeated monster now rolls on the loot table, which uses one more roll from the dice:

```ruby
    it "defeats the monster, clears it from the room, and takes its loot" do
      rolls.push(15, 3, 15, 4)

      game.handle("attack")

      expect(game.handle("attack")).to eq(
        "Wren rolls 15 and hits for 4.\n" \
        "The goblin is defeated!\n" \
        "It drops a jade idol (worth 40)."
      )
      expect(game.handle("look")).not_to include("goblin")
      expect(game.handle("hoard")).to include("jade idol (worth 40)")
    end

    it "says you have found nothing before you've found anything" do
      expect(game.handle("hoard")).to eq("You haven't found any treasure yet.")
    end
```

(The backslash at the end of a line continues a string literal on the next line.) The fourth roll, a 4, picks the fourth treasure: a jade idol.

Update the walkthrough spec too. The fight now needs one more loaded roll, a 6, for the loot:

```ruby
    game = Game.new(build_world, roller: loaded_dice(20, 15, 3, 15, 6), input: input, output: output)
    ...
    expect(output.string).to include("It drops a dragon scale (worth 100).")
```

Run the specs:

```
       expected: "Wren rolls 15 and hits for 4.\nThe goblin is defeated!\nIt drops a jade idol (worth 40)."
            got: "Wren rolls 15 and hits for 4.\nThe goblin is defeated!"
```

Require `loot` at the top of `lib/game.rb`, update the defeat branch of `attack`, and add a branch to `handle`:

```ruby
require_relative "character"
require_relative "checks"
require_relative "loot"
require_relative "monster"

# ...

    when "hoard"
      describe_hoard(@hero.treasures)

# ...

    if monster.defeated?
      @room.monster = nil
      treasure = Loot.drop(roller: @roller)
      @hero.treasures << treasure
      lines << "The #{monster.name} is defeated!"
      lines << "It drops a #{treasure.name} (worth #{treasure.value})."
    else
```

Run `bundle exec rake`. All green.

## Run the game

```bash
ruby bin/adventure
```

```
> go down
You stand in the Crystal Tunnel. Exit: up.
A goblin lurks here.
> attack
Wren rolls 14 and hits for 4.
The goblin rolls 6 and misses.
> attack
Wren rolls 18 and hits for 4.
The goblin is defeated!
It drops a ruby shard (worth 75).
> hoard
Your hoard:
  ruby shard (worth 75)
Total value: 75.
Valuables: 1, trinkets: 0.
```

## Final code

`lib/loot.rb`:

```ruby
require_relative "dice"

# Everything about treasure: what exists, how it's found, and what a hoard is worth.
module Loot
  # A single piece of treasure.
  Treasure = Data.define(:name, :value)

  # A treasure worth at least this much counts as a valuable. Anything less is a trinket.
  VALUABLE_AT = 25

  # Everything that can be found, from cheapest to most valuable.
  TABLE = [
    Treasure.new("copper coin", 2),
    Treasure.new("glass bead", 5),
    Treasure.new("silver ring", 25),
    Treasure.new("jade idol", 40),
    Treasure.new("ruby shard", 75),
    Treasure.new("dragon scale", 100)
  ].freeze

  # Rolls on the table.
  #
  # @param roller [#call] given a number of sides, returns a roll
  # @return [Treasure]
  def self.drop(roller: method(:roll_die))
    TABLE.fetch(roller.call(TABLE.size) - 1)
  end

  # @param treasures [Array<Treasure>]
  # @return [Integer] their combined value
  def self.total_value(treasures)
    treasures.reduce(0) { |sum, treasure| sum + treasure.value }
  end

  # @return [Treasure, nil] the most valuable one, or nil if there are none
  def self.most_valuable(treasures)
    treasures.reduce { |best, treasure| treasure.value > best.value ? treasure : best }
  end

  # @return [Array(Array<Treasure>, Array<Treasure>)] the valuables, then the trinkets
  def self.sort_out(treasures)
    treasures.partition { |treasure| treasure.value >= VALUABLE_AT }
  end
end
```

## In the wild

- **Modules are everywhere.** `Math`, `Kernel`, `Comparable`, `Enumerable`, and `File::Constants` are all modules. Almost every gem puts its code inside a module named after itself, so its classes and constants can't collide with yours. In Unit 18, you'll do the same to this game.
- **`map` and friends are Ruby's loops.** Experienced Rubyists reach for `each` far less than you might expect. Most of the time they want `map`, `select`, `reduce`, or `partition`, and those are shorter and say what they mean.
- **Constants that are frozen tables** are how many libraries store things like HTTP status codes, country lists, and file extensions. A rule you can read at a glance is easier to trust.

## Loot (what you learned)

- A module is a container for constants and methods, and you can't make objects from it
- `::` reaches inside a module: `Loot::TABLE`
- `def self.name` defines a method you call on the module itself: `Loot.drop`
- Constants start with a capital letter, and `freeze` locks a collection
- `map` makes a new array of the same size, and the original is unchanged
- `&:method` turns a symbol into a block that calls that method on each element
- `reduce` boils a collection down to a single value, carrying a running result
- Without a starting value, `reduce` begins with the first element, and gives `nil` for an empty collection
- `partition` returns two arrays: the elements that passed, then the rest
- Specs that change expected behavior should be changed *first*, so you can watch them fail for the right reason
- Hand the dice in, and every drop is predictable

## Side quests

- **A better most-valuable.** Rewrite `most_valuable` using `max_by`. Do the specs still pass? What does `max_by` return for an empty array?
- **Sort the hoard.** Show the hoard from most to least valuable. Hint: `sort_by { |treasure| -treasure.value }`.
- **Count the duplicates.** If you find two glass beads, show `glass bead x2`. Hint: `tally`.
- **A second table.** Make a bigger table for tougher monsters, and let each monster choose which table it rolls on. Where would you put that choice?
- **Hunt the typo.** Call `Loot::TABEL` in `irb`. What error do you get? Compare with `Loot.drop(roller: ->(sides) { 9 })`. Which failures are loud, and which are quiet?
- **Tidy the top level.** Right now `carried_weight`, `armor_pieces`, and friends are loose methods at the top level. Move them into a module called `Gear`. What has to change in the code that calls them? (You'll do this properly for the whole game in Unit 18.)

## Next quest

You scoop up what you can and creep deeper into the tunnel. The crystal throws your lantern light back at you from every side, so for a moment you can't tell how many of the shapes ahead of you are goblins and how many are reflections.

It turns out to be both. Goblins don't live alone. A cluster of them, plus a giant rat that bolts around their ankles, share the next stretch of tunnel. And now the question isn't *whether* you can fight. It's *who strikes first*. In **Unit 11**, you teach the game to handle a whole group at once. You'll write your own `each`, include `Enumerable`, and sort out the **turn order**.

## Save your progress

When all specs are green, commit and tag it:

```bash
git add .
git commit -m "Add unit 10"
git tag unit-10-done
```

---

*Co-drafted with Claude, an AI assistant made by Anthropic. Edited, revised, and improved with natural, human intelligence.*
