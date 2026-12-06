# Unit 6: The Character Sheet

*Concepts: hashes in depth, `fetch`, `Hash.new(0)`, the shared-default trap, `map` on a hash, `Data`, `Struct`, `respond_to`*

## The story so far

The spiral stairs end at a guard post: a table, a lantern, and a bored sentry who looks you up and down. On the table lies a stack of blank forms headed **Writ of Service**. A note pinned above reads: *"New recruits arrive today. Check every writ. No writ, no passage."*

You see your chance. The guards think you're a harmless country rube, so give them a rube's paperwork: a name, a list of your talents, and an honest inventory of everything you carry.

But the writ wants *facts about you* in tidy columns, and your game doesn't have a tidy place for them yet. Your backpack knows what you're carrying, but not what any of it weighs. Your hero has no abilities at all. In this unit, you build the character sheet.

## The quest log

By the end of this unit, these specs will pass:

- [ ] A set of abilities is narrated one per line
- [ ] An item remembers its name and weight together, and can't be altered
- [ ] You can add up the weight of everything you carry
- [ ] A character holds a name, abilities, and a backpack, and no two characters share a backpack
- [ ] A character's writ narrates as a full sheet
- [ ] `sheet` shows the hero's writ in the game

## Before you start

Run `bundle exec rake`. Everything from Units 1 through 5 should be green. All new code goes in `lib/` and `spec/`.

## Part 1: Play with a hash

You met hashes in Unit 3, where a room used one to remember its exits. They're one of the two data structures you'll use in nearly every Ruby program (the other is the array), so spend a few minutes getting comfortable. Open `irb` (`bundle exec irb -Ilib`) and try these. Guess before you press Enter.

```ruby
stats = { strength: 8, dexterity: 14 }

stats[:dexterity]          # => 14
stats[:wits]               # => nil
```

Asking for a key that isn't there returns `nil`, quietly. That's convenient, until it hides a typo. Compare:

```ruby
stats.fetch(:dexterity)    # => 14
stats.fetch(:wits)         # KeyError: key not found: :wits
stats.fetch(:wits, 10)     # => 10    (a default, if it's missing)
```

`fetch` is the "I expect this to be here" version of `[]`. With a default as the second argument, it's also a tidy way to say "use 10 if there isn't one." Now change the hash and look around inside it:

```ruby
stats[:wits] = 12          # add a key
stats.key?(:wits)          # => true
stats.size                 # => 3
stats.keys                 # => [:strength, :dexterity, :wits]
stats.values               # => [8, 14, 12]
stats.delete(:wits)        # => 12    (removes it, and returns the value)
```

And `each` hands the block **two** parameters, the key and the value:

```ruby
stats.each { |name, score| puts "#{name}: #{score}" }
```

### Counting with a default

A hash can have a **default value** for missing keys. `Hash.new(0)` is a counting machine:

```ruby
counts = Hash.new(0)
%w[rope torch rope key rope].each { |name| counts[name] += 1 }
counts    # => {"rope" => 3, "torch" => 1, "key" => 1}
```

Without the `0`, `counts[name] += 1` would try to add 1 to `nil`. With it, every missing key starts at zero.

### The shared-default trap

So, if `Hash.new(0)` is useful, why not `Hash.new([])` for a hash that collects lists? Try it:

```ruby
loot = Hash.new([])
loot[:cellar] << "rope"
loot[:attic] << "key"

loot             # => {}
loot[:garden]    # => ["rope", "key"]
```

That's not a typo. `loot` is *empty*, and a room you never touched contains the loot from two others. The `[]` was created **once**, and every missing key hands out that same single array. `<<` changes the array without ever storing a key. This is one of Ruby's classic traps. (Default *arguments*, which you met in Unit 5, don't have this problem, because they're evaluated fresh on each call. Hash defaults aren't.)

The fix is to give `Hash.new` a **block**, which runs for each missing key and builds a fresh array:

```ruby
loot = Hash.new { |hash, room| hash[room] = [] }
loot[:cellar] << "rope"
loot[:attic] << "key"

loot    # => {cellar: ["rope"], attic: ["key"]}
```

Rule of thumb: `Hash.new(0)` is safe for numbers, which can't be changed in place. For arrays or hashes, use the block form.

## Part 2: Abilities as a hash

Abilities are a natural fit for a hash: each score belongs to a name. Add a spec to `spec/narrator_spec.rb`:

```ruby
RSpec.describe "describe_abilities" do
  it "puts one ability on each line" do
    abilities = { strength: 8, dexterity: 14 }

    expect(describe_abilities(abilities))
      .to eq("Strength 8 (-1)\nDexterity 14 (+2)")
  end
end
```

`\n` is the newline character, so that's two lines of text.

```
NoMethodError:
  undefined method 'describe_abilities' for an instance of RSpec::ExampleGroups::DescribeAbilities
```

You can reuse `describe_ability` from Unit 2, which is the payoff of building in small tested pieces. The keys are symbols, but `describe_ability` wants a capitalized string, so convert with `to_s` and `capitalize`:

```ruby
def describe_abilities(abilities)
  lines = []
  abilities.each do |name, score|
    lines << describe_ability(name.to_s.capitalize, score)
  end
  lines.join("\n")
end
```

Green. Now refactor. `each` with an array you fill in yourself is a pattern Ruby has a method for. **`map`** runs a block on every element and collects the results into a new array. On a hash, the block gets the key and value:

```ruby
def describe_abilities(abilities)
  abilities.map { |name, score| describe_ability(name.to_s.capitalize, score) }.join("\n")
end
```

Run `bundle exec rake`. Still green, so the swap was safe. (Hashes remember the order you inserted things, so the lines come out as `Strength`, then `Dexterity`.)

## Part 3: Items as data

Your backpack holds names: `"rope"`, `"torch"`. Now the writ wants to know what everything *weighs*. Where should the weight live?

Your first instinct might be to describe each item with a hash:

```ruby
rope = { name: "rope", weight: 3 }
rope[:weight]    # => 3
```

It works until someone misspells a key:

```ruby
rope[:wieght]                          # => nil
[rope].sum { |item| item[:wieght] }
# TypeError: nil can't be coerced into Integer
```

The typo doesn't fail where you made it. It returns `nil`, and the program blows up later somewhere that looks unrelated. Your editor can't spot it, and in a big game, a typo in a rarely used code path could hide for weeks. (`rope.fetch(:wieght)` would raise immediately, but you have to remember to use it every time.)

What we want is a **record**: a named, fixed set of fields where a misspelled name fails instantly. Ruby's **`Data`** class (introduced in Ruby 3.2 and standard in Ruby 4) does exactly that.

### Write the spec first

Create `spec/items_spec.rb`:

```ruby
require "items"

RSpec.describe Item do
  let(:rope) { Item.new("rope", 3) }

  it "remembers its name and weight" do
    expect(rope.name).to eq("rope")
    expect(rope.weight).to eq(3)
  end

  it "equals another item with the same fields" do
    expect(rope).to eq(Item.new("rope", 3))
  end

  it "cannot be changed once it exists" do
    expect(rope).not_to respond_to(:weight=)
  end
end
```

`respond_to(:weight=)` asks whether the object has a method by that name. A `Data` object has readers but no writers.

```
LoadError:
  cannot load such file -- items
```

Create `lib/items.rb`:

```ruby
Item = Data.define(:name, :weight)
```

That one line creates a whole class with two fields. Run `bundle exec rake`. Green. Take a look at what you got for free:

```ruby
rope = Item.new("rope", 3)
rope                   # => #<data Item name="rope", weight=3>
rope.weight            # => 3
rope.wieght            # NoMethodError: undefined method 'wieght' for an instance of Item
Item.new("rope")       # ArgumentError: missing keyword: :weight
Item.new(name: "rope", weight: 3) == rope   # => true
rope.with(weight: 5)   # => #<data Item name="rope", weight=5>
```

- A **typo fails immediately and loudly**, at the line that has it.
- You can create one with positional or keyword arguments.
- Two items with the same fields are equal.
- It's **immutable**: there's no `weight=`. `with` gives you a modified *copy*.

Use `Data` for anything that's a *value*: something you describe once and never change.

### Where do the weights live?

Rooms and backpacks pass around item *names* (`"rope"`), because that's what the player types. We need one place that knows what a rope *is*. A hash is perfect: a **catalog** that maps each name to its item. Add the specs:

```ruby
RSpec.describe "carried_weight" do
  it "adds up the weight of everything carried" do
    expect(carried_weight(%w[rope torch key])).to eq(5)
  end

  it "is zero when nothing is carried" do
    expect(carried_weight([])).to eq(0)
  end
end
```

```
NoMethodError:
  undefined method 'carried_weight' for an instance of RSpec::ExampleGroups::CarriedWeight
```

```ruby
Item = Data.define(:name, :weight)

ITEMS = {
  "rope" => Item.new("rope", 3),
  "torch" => Item.new("torch", 1),
  "key" => Item.new("key", 1)
}.freeze

def carried_weight(names)
  names.sum { |name| ITEMS.fetch(name).weight }
end
```

`sum` with a block adds up whatever the block returns for each element. And notice `fetch`: an item that isn't in the catalog raises a `KeyError`, instead of quietly becoming `nil` and breaking something later. We *want* to hear about that.

Run `bundle exec rake`. Green.

### Let the backpack weigh itself

Add to `spec/backpack_spec.rb`:

```ruby
  it "knows how much it weighs" do
    pack.add("rope")
    pack.add("torch")

    expect(pack.weight).to eq(4)
  end
```

Require `items` at the top of `lib/backpack.rb`, and add `weight`:

```ruby
require_relative "items"

class Backpack
  # ...

  def weight
    carried_weight(@items)
  end
end
```

Run it. Green.

## Part 4: The character

Now the writ itself. A character has a name, a set of abilities, and a backpack. We'll build it as a **`Struct`**, which is `Data`'s mutable sibling: also a named set of fields, but you can change them. (A hero's name might change. A rope's weight shouldn't.)

Create `spec/character_spec.rb`:

```ruby
require "character"

RSpec.describe Character do
  it "starts with an empty backpack" do
    expect(Character.new(name: "Wren").backpack.items).to eq([])
  end

  it "does not share its backpack with other characters" do
    first = Character.new(name: "Wren")
    second = Character.new(name: "Corin")

    first.backpack.add("rope")

    expect(second.backpack.items).to eq([])
  end

  it "can be renamed" do
    wren = Character.new(name: "Wren")
    wren.name = "Wren the Bold"

    expect(wren.name).to eq("Wren the Bold")
  end
end

RSpec.describe "describe_sheet" do
  it "lists the name, abilities, and what is carried" do
    wren = Character.new(name: "Wren", abilities: { strength: 8, dexterity: 14 })
    wren.backpack.add("rope")

    expect(describe_sheet(wren)).to eq(
      [
        "Wren",
        "Strength 8 (-1)",
        "Dexterity 14 (+2)",
        "You carry: rope.",
        "Weight carried: 3."
      ].join("\n")
    )
  end
end
```

```
LoadError:
  cannot load such file -- character
```

Create `lib/character.rb`. A `Struct` takes the field names, and `keyword_init: true` means you create one with names, like `Character.new(name: "Wren")`:

```ruby
Character = Struct.new(:name, :abilities, :backpack, keyword_init: true)
```

Run the specs:

```
       expected: []
            got: nil
```

A plain `Struct` fills missing fields with `nil`, so a new character has no backpack at all. We want each character to get a **fresh** backpack and an empty set of abilities by default. Give the struct its own `initialize` in a block, and defaults:

```ruby
require_relative "backpack"
require_relative "narrator"

Character = Struct.new(:name, :abilities, :backpack, keyword_init: true) do
  def initialize(name:, abilities: {}, backpack: Backpack.new)
    super(name: name, abilities: abilities, backpack: backpack)
  end
end
```

`super` calls the original `Struct#initialize` with the finished values. And because default arguments are evaluated fresh on each call (Unit 5), every character gets its own `{}` and its own `Backpack`. That's why `does not share its backpack` passes the moment the code is right. Tests that guard against a bug you *might* have written earn their keep even if they never fail.

Now the sheet:

```ruby
def describe_sheet(character)
  [
    character.name,
    describe_abilities(character.abilities),
    character.backpack.describe,
    "Weight carried: #{character.backpack.weight}."
  ].join("\n")
end
```

Run `bundle exec rake`. Green. You've forged the writ.

## Part 5: Put the hero in the game

The game should have a hero, and the hero's backpack should be the one `take` and `drop` use. Add a spec to `spec/game_spec.rb`, in the top-level `describe Game`:

```ruby
  it "shows the hero's sheet" do
    wren = Character.new(name: "Wren", abilities: { strength: 8, dexterity: 14 })
    game = Game.new(build_world, hero: wren)

    expect(game.handle("sheet")).to start_with("Wren\nStrength 8 (-1)\nDexterity 14 (+2)")
  end
```

```
ArgumentError:
  unknown keyword: :hero
```

In `lib/game.rb`, replace `require_relative "backpack"` with `require_relative "character"` (since `character` already loads `backpack`), and give the game a hero with Wren as the default:

```ruby
require_relative "character"

class Game
  DEFAULT_ABILITIES = { strength: 8, dexterity: 14, wits: 12 }.freeze

  def initialize(start_room,
                 hero: Character.new(name: "Wren", abilities: DEFAULT_ABILITIES),
                 input: $stdin, output: $stdout)
    @room = start_room
    @hero = hero
    @input = input
    @output = output
    @finished = false
  end
```

Remove the `@backpack = Backpack.new` line, and replace every `@backpack` in `take`, `drop`, and `take_all` and the `inventory` branch with `@hero.backpack`. Then add a branch to `handle`:

```ruby
    when "sheet"
      describe_sheet(@hero)
```

Run `bundle exec rake`. All green, including every backpack spec from Unit 5. That's the safety net doing its job: you rewired where the backpack lives, and the old specs told you nothing broke.

Add a line to your walkthrough spec for good measure:

```ruby
  it "shows the sheet after gathering supplies" do
    input = StringIO.new("go north\ngo east\ntake all\nsheet\nquit\n")
    output = StringIO.new

    Game.new(build_world, input: input, output: output).run

    expect(output.string).to include("Weight carried: 5.")
  end
```

## Run the game

```bash
ruby bin/adventure
```

```
You stand in the Castle Gate. Exit: north.
> go north
You stand in the Courtyard. Exits: south, north, east.
> go east
You stand in the Storeroom. Exit: west.
You see: rope, torch, key.
> take all
You take: rope, torch, key.
> sheet
Wren
Strength 8 (-1)
Dexterity 14 (+2)
Wits 12 (+1)
You carry: rope, torch, key.
Weight carried: 5.
> quit
Farewell, hero.
```

## Final code

`lib/items.rb`:

```ruby
# A thing you can carry. Immutable: describe it once, never change it.
Item = Data.define(:name, :weight)

# Every item in the game, by name.
ITEMS = {
  "rope" => Item.new("rope", 3),
  "torch" => Item.new("torch", 1),
  "key" => Item.new("key", 1)
}.freeze

# @param names [Array<String>] names of items, each of which must be in ITEMS
# @return [Integer] the combined weight
# @raise [KeyError] if a name isn't in the catalog
def carried_weight(names)
  names.sum { |name| ITEMS.fetch(name).weight }
end
```

`lib/character.rb`:

```ruby
require_relative "backpack"
require_relative "narrator"

# The hero. Unlike an Item, a character changes over the course of the game.
Character = Struct.new(:name, :abilities, :backpack, keyword_init: true) do
  def initialize(name:, abilities: {}, backpack: Backpack.new)
    super(name: name, abilities: abilities, backpack: backpack)
  end
end

# @param character [Character]
# @return [String] the character's writ, one line per fact
def describe_sheet(character)
  [
    character.name,
    describe_abilities(character.abilities),
    character.backpack.describe,
    "Weight carried: #{character.backpack.weight}."
  ].join("\n")
end
```

## In the wild

- Hashes with symbol keys are how Ruby passes options: `Item.new(name: "rope", weight: 3)` is a hash of arguments in disguise, and Rails passes web request parameters around as a hash.
- `Hash#fetch` is everywhere in configuration code, because a missing setting should be an error and not a silent `nil`.
- `Struct` has been in Ruby since the beginning, and many gems use it for small records. `Data` is the immutable version, which is often what you really want.
- YAML and JSON files turn into hashes when you read them, which is exactly how Unit 15 will load the game world.

## Loot (what you learned)

- Hashes: `[]`, `[]=`, `fetch`, `key?`, `keys`, `values`, `delete`, `each` with two block parameters
- `[]` returns `nil` for a missing key, and `fetch` raises (or returns the default you give it)
- `Hash.new(0)` is a counter, and `Hash.new([])` is a trap: use `Hash.new { |hash, key| hash[key] = [] }`
- `map` transforms every element and returns a new array
- `Data.define` makes an immutable record where a typo fails immediately
- `Struct.new` makes a mutable record, and its `initialize` can be overridden for defaults
- A catalog hash is a single source of truth keyed by name
- `respond_to` checks whether an object has a method
- Changing code under green specs is safe, and that's what the specs are for

## Side quests

- **An empty sheet.** `describe_sheet(Character.new(name: "Wren"))` leaves a blank line where the abilities should be. Write a spec that expects no blank line, then fix it. (Hint: a line you don't want can be left out of the array.)
- **Carrying capacity.** Add `carry_limit(character)`, which returns the Strength score times 5. Write the spec first. Then make `take` refuse an item that would put the hero over the limit.
- **Count the duplicates.** Make `inventory` say `2 torch` when you carry two torches. Hint: `Hash.new(0)` or `tally`.
- **One source of truth.** The catalog repeats each item's name (`"rope" => Item.new("rope", 3)`). Build `ITEMS` from a list of items, so the name is written only once. Hint: `to_h` with a block.
- **Break the catalog.** Add `"sword"` to a room's items in a spec but not to `ITEMS`, then ask for the sheet. What error do you get? Is it a good one? (In Unit 14, you'll write a spec for it with `raise_error`.)
- **Locked in place.** Try `rope.instance_variable_set(:@weight, 99)`. Does it work on a `Data` object? Why might a game want its items to be unchangeable?

## Next quest

The sentry stamps your writ without reading it. Down a short corridor, the captain of the guard, a stout woman named Brin, steps out and blocks the way. "Papers are fine," she says. "But every new recruit gets sparred before they get a post. Let's see how hard you are to hit."

She pulls a thick book from her belt: the **Garrison Manual**. The whole guard runs on rules like the ones inside it, and rules like those are already written as tables. Your specs should be, too. In **Unit 7**, you'll turn a wall of near-identical specs into tidy tables, build armor class and the attack roll, and put some enumerable methods to work.

## Save your progress

When all specs are green, commit and tag it:

```bash
git add .
git commit -m "Add unit 6"
git tag unit-06-done
```

---

*Co-drafted with Claude, an AI assistant made by Anthropic. Edited, revised, and improved with natural, human intelligence.*
