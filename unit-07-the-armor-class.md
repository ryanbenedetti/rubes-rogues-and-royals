# Unit 7: The Armor Class

*Concepts: table-driven specs, generating examples with `each`, `product`, `rspec -e`, `select`, `reject`, `detect`, `any?`, `sum`, default values in `Data`*

## The story so far

The sentry stamps your writ without reading it. Down a short corridor, the captain of the guard, a stout woman named Brin, steps out of an alcove and blocks the way. Her nameplate is polished. Her boots are not.

"Papers are fine," she says. "But every new recruit gets sparred before they get a post." She pulls a thick book from her belt: the **Garrison Manual** of Castle Oom-Sattum. "Let's see how hard you are to hit."

She flips to a page full of tables: armor class by dexterity, hit chances by roll. The whole guard runs on rules like these, and rules like these are a gift to a tester, because they're already written as tables. Your specs should be, too.

## The quest log

By the end of this unit, these specs will pass:

- [ ] The Unit 1 specs collapse into a single table of ability scores and modifiers
- [ ] Armor class is 10 + the Dexterity modifier + any armor bonus
- [ ] Armor never makes a character easier to hit
- [ ] An attack hits when the roll plus the attack bonus reaches the target's armor class, except that a natural 20 always hits and a natural 1 always misses
- [ ] Armor in the backpack shows up on the character sheet

## Before you start

Run `bundle exec rake`. Everything from Units 1 through 6 should be green. All new code goes in `lib/` and `spec/`.

## Part 1: A table instead of a pile of specs

Open `spec/abilities_spec.rb`. Back in Unit 1 you wrote specs like this:

```ruby
it "gives an average score no modifier" do
  expect(ability_modifier(10)).to eq(0)
end

it "gives a strong score a bonus" do
  expect(ability_modifier(14)).to eq(2)
end
```

Each one has the same shape: pass a number in, check a number out. Unit 1's side quests asked for more cases (8, 7, 20, 1), and every new case would be another near-identical example. The *interesting* part of each spec is the data. The rest is noise.

Your first instinct might be a loop inside a single example:

```ruby
it "gives the right modifiers" do
  [[10, 0], [14, 2], [9, -1]].each do |score, expected|
    expect(ability_modifier(score)).to eq(expected)
  end
end
```

It works until something fails. The loop stops at the first bad row, so you can't see the rest, and the failure doesn't say *which* row broke. RSpec has a better way, and it's something you already know how to do.

### Generate the examples

A `describe` block is just Ruby code that runs when the file loads. That means you can put a loop *around* `it`, and every pass through the loop **defines a separate example**. Replace the contents of `spec/abilities_spec.rb`:

```ruby
require "abilities"

RSpec.describe "ability_modifier" do
  [
    ["the lowest score", 1, -5],
    ["a weak score", 8, -1],
    ["an odd score, rounded down", 9, -1],
    ["an average score", 10, 0],
    ["an odd score above average", 11, 0],
    ["a slightly strong score", 12, 1],
    ["a strong score", 14, 2],
    ["the highest score", 20, 5]
  ].each do |label, score, expected|
    it "gives #{label} (#{score}) a modifier of #{expected}" do
      expect(ability_modifier(score)).to eq(expected)
    end
  end

  it "gives a whole number, not a decimal" do
    expect(ability_modifier(14)).to eql(2)
  end
end
```

Here's how to read it:

- The array holds one row per case: a readable label, the input, and the expected answer.
- `.each do |label, score, expected|` unpacks each row into three block parameters.
- The text of each example is built with interpolation, so every row gets its own readable name.
- The loop runs once at load time and defines eight examples.

Run `bundle exec rake` and read the documentation output:

```
ability_modifier
  gives the lowest score (1) a modifier of -5
  gives a weak score (8) a modifier of -1
  gives an odd score, rounded down (9) a modifier of -1
  gives an average score (10) a modifier of 0
  ...
```

It reads like a rulebook, because that's what it is.

### Watch a table catch a bug

Remember the float trap from Unit 1? Temporarily reintroduce it in `lib/abilities.rb`:

```ruby
def ability_modifier(score)
  ((score - 10) / 2.0).to_i
end
```

Run `bundle exec rake`:

```
  gives the lowest score (1) a modifier of -5 (FAILED - 1)
  gives a weak score (8) a modifier of -1
  gives an odd score, rounded down (9) a modifier of -1 (FAILED - 2)
  ...
9 examples, 2 failures
```

Two rows failed and the rest passed. The names tell you exactly which rules broke: the lowest score and the odd-score-rounding rule. A loop inside one example could never tell you that. Now put the correct line back:

```ruby
def ability_modifier(score)
  (score - 10) / 2
end
```

## Part 2: Armor class

Captain Brin's manual says: **armor class = 10 + Dexterity modifier + armor bonus.** The higher the number, the harder you are to hit. This rule is a table, so start with the table.

Create `spec/combat_spec.rb`:

```ruby
require "combat"

RSpec.describe "armor_class_for" do
  [
    ["an average, unarmored hero", 10, 0, 10],
    ["a nimble hero", 14, 0, 12],
    ["a clumsy hero", 8, 0, 9],
    ["a nimble hero in armor", 14, 3, 15],
    ["the best case", 20, 5, 20]
  ].each do |label, dexterity, armor_bonus, expected|
    it "gives #{label} an armor class of #{expected}" do
      expect(armor_class_for(dexterity, armor_bonus: armor_bonus)).to eq(expected)
    end
  end
end
```

(We're calling it `armor_class_for` so that, in Unit 9, a character can have a method called `armor_class` without the two tripping over each other.)

```
LoadError:
  cannot load such file -- combat
```

Create `lib/combat.rb` with the smallest thing that passes *one* row:

```ruby
def armor_class_for(dexterity, armor_bonus:)
  10
end
```

Run `bundle exec rake`:

```
  gives an average, unarmored hero an armor class of 10
  gives a nimble hero an armor class of 12 (FAILED - 1)
  gives a clumsy hero an armor class of 9 (FAILED - 2)
  gives a nimble hero in armor an armor class of 15 (FAILED - 3)
  gives the best case an armor class of 20 (FAILED - 4)
5 examples, 4 failures
```

One row is green and four are red, and the report shows how far you are from done. Now reuse your Unit 1 method:

```ruby
require_relative "abilities"

def armor_class_for(dexterity, armor_bonus:)
  10 + ability_modifier(dexterity)
end
```

The `nimble` and `clumsy` rows turn green, and the two armored rows are still red. Add the armor:

```ruby
require_relative "abilities"

def armor_class_for(dexterity, armor_bonus:)
  10 + ability_modifier(dexterity) + armor_bonus
end
```

All five rows pass.

### Combining tables

Some rules aren't about one specific answer. They're about **everything**. Here's one: *armor never makes you easier to hit.* Add this to the file:

```ruby
RSpec.describe "armor and armor class" do
  [8, 14].product([0, 2, 5]).each do |dexterity, armor_bonus|
    it "never makes dexterity #{dexterity} easier to hit with +#{armor_bonus} armor" do
      with_armor = armor_class_for(dexterity, armor_bonus: armor_bonus)
      without_armor = armor_class_for(dexterity)

      expect(with_armor).to be >= without_armor
    end
  end
end
```

Two new things. First, `[8, 14].product([0, 2, 5])` produces **every combination**: `[[8, 0], [8, 2], [8, 5], [14, 0], [14, 2], [14, 5]]`. When a rule should hold for all inputs, `product` lets you cover a whole grid with almost no code. Second, `be >= without_armor` is a matcher that reads like the sentence it checks.

And the spec calls `armor_class_for(dexterity)` with *no* armor bonus, so run it:

```
ArgumentError:
  missing keyword: :armor_bonus
```

Give the keyword a default, as you did with `limit` in Unit 5:

```ruby
def armor_class_for(dexterity, armor_bonus: 0)
```

Six more green examples.

## Part 3: Does the attack hit?

Brin's second table is the hit rule. An attacker rolls a d20 (a twenty-sided die). Add the attacker's bonus. If the total reaches the target's armor class, it's a hit. Ties go to the attacker.

There are two exceptions you'll discover as we go. Add this to `spec/combat_spec.rb`, starting with just three rows:

```ruby
RSpec.describe "attack_hits" do
  [
    ["a tie hits", 10, 2, 12, true],
    ["one short misses", 10, 1, 12, false],
    ["a high roll hits", 15, 0, 12, true]
  ].each do |label, roll, attack_bonus, target_ac, expected|
    it label do
      result = attack_hits(roll: roll, attack_bonus: attack_bonus, target_ac: target_ac)

      expect(result).to be(expected)
    end
  end
end
```

Then add the method to `lib/combat.rb`:

```ruby
def attack_hits(roll:, attack_bonus:, target_ac:)
  roll + attack_bonus >= target_ac
end
```

Green. Now the captain flips the page. "One more thing," she says. "A natural twenty always hits, no matter the armor." Add a row to the table:

```ruby
    ["a natural 20 always hits", 20, -5, 30, true],
```

```
  a natural 20 always hits (FAILED - 1)
```

The total is 20 - 5 = 15, far below 30, so the plain rule says miss. Fix it:

```ruby
def attack_hits(roll:, attack_bonus:, target_ac:)
  return true if roll == 20

  roll + attack_bonus >= target_ac
end
```

"And a natural one *always* misses." One more row:

```ruby
    ["a natural 1 always misses", 1, 10, 5, false],
```

A roll of 1 plus 10 is 11, which beats armor class 5, so the plain rule says hit. Add the rule:

```ruby
def attack_hits(roll:, attack_bonus:, target_ac:)
  return false if roll == 1
  return true if roll == 20

  roll + attack_bonus >= target_ac
end
```

All green. Notice what the table did for you: every new rule from the captain became **one new line of data**, and the table is now an executable copy of the rulebook. When the rules change, you change a row.

### Run just part of the suite

As the suite grows, you'll want to run a slice. RSpec's `-e` option runs only the examples whose names contain some text:

```bash
bundle exec rspec -e natural
```

```
2 examples, 0 failures
```

That's why readable names matter: they double as search terms.

## Part 4: Armor on the sheet

Captain Brin eyes your gear. "No armor? Then you'd better find some." An armory sits off the great hall. Let's put armor in the game, and answer some questions about what the hero carries.

### Questions about a collection

Before writing code, try the questions Ruby's collections can answer. Open `irb` (`bundle exec irb -Ilib`) and make some rolls:

```ruby
rolls = [14, 3, 20, 9, 17, 1]

rolls.select { |roll| roll >= 10 }     # => [14, 20, 17]
rolls.reject { |roll| roll >= 10 }     # => [3, 9, 1]
rolls.any? { |roll| roll == 20 }       # => true
rolls.all? { |roll| roll > 0 }         # => true
rolls.detect { |roll| roll < 5 }       # => 3     (the first match, or nil)
rolls.count { |roll| roll.even? }      # => 2
rolls.sum { |roll| roll * 2 }          # => 128
rolls.max_by { |roll| -roll }          # => 1
```

Every one of these takes a **block** and asks it a question about each element:

- `select` keeps the elements for which the block says yes. `reject` keeps the rest.
- `any?` and `all?` ask whether *some* or *every* element passes.
- `detect` (also called `find`) returns the *first* element that passes.
- `count` counts the ones that pass, and `sum` adds up whatever the block returns.

These live in a module called `Enumerable`, which arrays and hashes both use. On a hash, the block gets the key and value:

```ruby
abilities = { strength: 8, dexterity: 14, wits: 12 }
abilities.select { |_name, score| score >= 12 }    # => {dexterity: 14, wits: 12}
```

(A leading underscore, like `_name`, tells readers a parameter is deliberately unused.)

### Give items an armor bonus

Armor is just an item with a bonus. Add specs to `spec/items_spec.rb`, inside `RSpec.describe Item`:

```ruby
  it "has no armor bonus unless it is armor" do
    expect(rope.armor_bonus).to eq(0)
  end

  it "can be armor" do
    expect(Item.new("leather armor", 6, 2).armor_bonus).to eq(2)
  end
```

```
ArgumentError:
  wrong number of arguments (given 3, expected 0..2)
```

Add the field to the `Data` definition in `lib/items.rb`:

```ruby
Item = Data.define(:name, :weight, :armor_bonus)
```

Now the *old* items break:

```
ArgumentError:
  missing keyword: :armor_bonus
```

Most items aren't armor. Give `armor_bonus` a default by overriding `initialize` in a block, the same way you did for `Character`:

```ruby
Item = Data.define(:name, :weight, :armor_bonus) do
  def initialize(name:, weight:, armor_bonus: 0)
    super(name: name, weight: weight, armor_bonus: armor_bonus)
  end
end
```

`Item.new("rope", 3)` still works because `Data` turns positional arguments into keywords before it calls `initialize`. Run `bundle exec rake`. Green. Now add two pieces of armor to the catalog:

```ruby
ITEMS = {
  "rope" => Item.new("rope", 3),
  "torch" => Item.new("torch", 1),
  "key" => Item.new("key", 1),
  "leather armor" => Item.new("leather armor", 6, 2),
  "wooden shield" => Item.new("wooden shield", 4, 1)
}.freeze
```

### Ask questions about what's carried

Add specs for three helper methods. Armor counts as worn if it's in the backpack (a simplification we can improve later):

```ruby
RSpec.describe "armor in the backpack" do
  let(:gear) { ["rope", "leather armor", "torch", "wooden shield"] }

  it "adds up the armor bonus of everything carried" do
    expect(total_armor_bonus(gear)).to eq(3)
  end

  it "picks out the armor pieces" do
    expect(armor_pieces(gear)).to eq(["leather armor", "wooden shield"])
  end

  it "knows whether any armor is carried" do
    expect(armored?(gear)).to be(true)
    expect(armored?(["rope", "torch"])).to be(false)
  end
end
```

```
NoMethodError:
  undefined method 'total_armor_bonus' for an instance of RSpec::ExampleGroups::ArmorInTheBackpack
```

Each one is a single question from `irb`, applied to names:

```ruby
def total_armor_bonus(names)
  names.sum { |name| ITEMS.fetch(name).armor_bonus }
end

def armor_pieces(names)
  names.select { |name| ITEMS.fetch(name).armor_bonus.positive? }
end

def armored?(names)
  names.any? { |name| ITEMS.fetch(name).armor_bonus.positive? }
end
```

(`positive?` asks whether a number is greater than zero.) Run `bundle exec rake`. Green.

### Show it on the sheet

Update the sheet spec in `spec/character_spec.rb`. The old expectation now needs an armor class line, and we'll add a new example for armored characters. **Change the spec first**:

```ruby
RSpec.describe "describe_sheet" do
  let(:wren) { Character.new(name: "Wren", abilities: { strength: 8, dexterity: 14 }) }

  it "lists the name, abilities, what is carried, and armor class" do
    wren.backpack.add("rope")

    expect(describe_sheet(wren)).to eq(
      [
        "Wren",
        "Strength 8 (-1)",
        "Dexterity 14 (+2)",
        "You carry: rope.",
        "Weight carried: 3.",
        "Armor class: 12."
      ].join("\n")
    )
  end

  it "lists the armor being worn" do
    wren.backpack.add("leather armor")
    sheet = describe_sheet(wren)

    expect(sheet).to include("Armor worn: leather armor.")
    expect(sheet).to include("Armor class: 14.")
  end
end
```

```
       expected: "Wren\nStrength 8 (-1)\nDexterity 14 (+2)\nYou carry: rope.\nWeight carried: 3.\nArmor class: 12."
            got: "Wren\nStrength 8 (-1)\nDexterity 14 (+2)\nYou carry: rope.\nWeight carried: 3."
```

Require `combat` and `items` at the top of `lib/character.rb`, and update `describe_sheet`:

```ruby
require_relative "backpack"
require_relative "combat"
require_relative "items"
require_relative "narrator"

# ...

def describe_sheet(character)
  names = character.backpack.items
  dexterity = character.abilities.fetch(:dexterity, 10)

  lines = [
    character.name,
    describe_abilities(character.abilities),
    character.backpack.describe,
    "Weight carried: #{character.backpack.weight}."
  ]
  lines << "Armor worn: #{armor_pieces(names).join(", ")}." if armored?(names)
  lines << "Armor class: #{armor_class_for(dexterity, armor_bonus: total_armor_bonus(names))}."
  lines.join("\n")
end
```

Run `bundle exec rake`. Green. And because the first example in the old spec had no armor line, you can see exactly what changed.

### The armory

Add a room to `lib/world.rb`, west of the great hall:

```ruby
  armory = Room.new("armory", items: ["leather armor", "wooden shield"])
  hall.connect(:west, armory)
```

And a walkthrough, so the whole path stays covered. Add to `spec/walkthrough_spec.rb`:

```ruby
  it "arms the hero in the armory" do
    input = StringIO.new("go north\ngo north\ngo west\ntake all\nsheet\nquit\n")
    output = StringIO.new

    Game.new(build_world, input: input, output: output).run

    expect(output.string).to include("Armor worn: leather armor, wooden shield.")
    expect(output.string).to include("Armor class: 15.")
  end
```

Notice that `take leather armor` works even though the name has a space in it. That's why Unit 4's `split(/\s+/, 2)` kept everything after the verb together. Run `bundle exec rake`. All green.

## Run the game

```bash
ruby bin/adventure
```

```
> go north
You stand in the Courtyard. Exits: south, north, east.
> go north
You stand in the Great Hall. Exits: south, west.
> go west
You stand in the Armory. Exit: east.
You see: leather armor, wooden shield.
> take all
You take: leather armor, wooden shield.
> sheet
Wren
Strength 8 (-1)
Dexterity 14 (+2)
Wits 12 (+1)
You carry: leather armor, wooden shield.
Weight carried: 10.
Armor worn: leather armor, wooden shield.
Armor class: 15.
```

The combat rules aren't wired into a fight yet. `attack_hits` is waiting for something to attack. We'll get there.

## Final code

`lib/combat.rb`:

```ruby
require_relative "abilities"

# How hard a character is to hit.
#
# @param dexterity [Integer] the Dexterity score
# @param armor_bonus [Integer] the total bonus from armor
# @return [Integer]
# @example
#   armor_class_for(14, armor_bonus: 3) # => 15
def armor_class_for(dexterity, armor_bonus: 0)
  10 + ability_modifier(dexterity) + armor_bonus
end

# Whether an attack roll beats the target's armor class.
# A natural 20 always hits and a natural 1 always misses.
#
# @param roll [Integer] the d20 roll
# @param attack_bonus [Integer]
# @param target_ac [Integer] the target's armor class
# @return [Boolean]
def attack_hits(roll:, attack_bonus:, target_ac:)
  return false if roll == 1
  return true if roll == 20

  roll + attack_bonus >= target_ac
end
```

`lib/items.rb`:

```ruby
# A thing you can carry. Immutable: describe it once, never change it.
Item = Data.define(:name, :weight, :armor_bonus) do
  def initialize(name:, weight:, armor_bonus: 0)
    super(name: name, weight: weight, armor_bonus: armor_bonus)
  end
end

# Every item in the game, by name.
ITEMS = {
  "rope" => Item.new("rope", 3),
  "torch" => Item.new("torch", 1),
  "key" => Item.new("key", 1),
  "leather armor" => Item.new("leather armor", 6, 2),
  "wooden shield" => Item.new("wooden shield", 4, 1)
}.freeze

# @param names [Array<String>] names of items, each of which must be in ITEMS
# @return [Integer] the combined weight
def carried_weight(names)
  names.sum { |name| ITEMS.fetch(name).weight }
end

# @return [Integer] the combined armor bonus
def total_armor_bonus(names)
  names.sum { |name| ITEMS.fetch(name).armor_bonus }
end

# @return [Array<String>] just the names that are armor
def armor_pieces(names)
  names.select { |name| ITEMS.fetch(name).armor_bonus.positive? }
end

# @return [Boolean] whether any of the names is armor
def armored?(names)
  names.any? { |name| ITEMS.fetch(name).armor_bonus.positive? }
end
```

## In the wild

- **Table-driven tests** are everywhere in Ruby gems. A loop around `it` is how many libraries test every case of a parser, a formatter, or a date calculation.
- `select`, `reject`, `map`, `any?`, and `sum` are the daily bread of Ruby. In Rails, you'll often use them on the results of a database query.
- The idea that **a table is the specification** goes back to a lot of old and respected testing practices. When rules are data, adding a rule is a one-line change.

## Loot (what you learned)

- A loop around `it` defines one example per row, and the label can be built with interpolation
- A table reports *every* failing row by name, but a loop inside one example stops at the first failure
- `product` makes every combination of two arrays
- `be >=` and its friends read like the rule they check
- `bundle exec rspec -e word` runs just the examples whose names match
- Edge cases (ties, natural 1 and 20) deserve their own named rows
- `select`, `reject`, `detect`, `any?`, `all?`, `count`, and `sum` each ask a question of every element with a block
- A `Data` class can have default values if you override `initialize`
- Changing the spec first tells you exactly what the code needs to do next

## Side quests

- **Parametrize the narrator.** Rewrite the room and ability specs from Unit 2 as tables. Which rows would you add?
- **Every score at once.** Write an example that checks `ability_modifier` returns a value between -5 and 5 for every score from 1 to 20. Hint: `(1..20).each`.
- **Shields.** Rework `armor_class_for` to take a separate `shield_bonus`. Add table rows first.
- **Advantage.** Write `roll_with_advantage(first, second)`, which returns the higher of two rolls. Add a `roll_with_disadvantage` that returns the lower. Table-test both.
- **Get dressed properly.** Right now, carrying armor counts as wearing it. Add `wear` and `remove` commands that move armor between the backpack and a `worn` list. Which specs change? (Hint: change the specs first.)
- **Which is heaviest?** Use `max_by` to tell the player which item in the pack is heaviest.

## Next quest

Captain Brin snaps the manual shut. "You'll do. Go on down." You start to breathe again. Then something skitters in the dark below, and her face changes.

At the bottom of the stairs, the way is barred by an iron gate. The lock is old and wicked. Picking it means a real roll against a real difficulty. But a game full of dice sounds impossible to test: how can you write a spec for something that comes out differently every time? In **Unit 8**, you'll learn the answer: make sure the code never rolls the dice itself.

## Save your progress

When all specs are green, commit and tag it:

```bash
git add .
git commit -m "Add unit 7"
git tag unit-07-done
```

---

*Co-drafted with Claude, an AI assistant made by Anthropic. Edited, revised, and improved with natural, human intelligence.*
