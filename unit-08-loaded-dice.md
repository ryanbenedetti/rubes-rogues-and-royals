# Unit 8: Loaded Dice

*Concepts: testing randomness, flaky specs, dependency injection, lambdas and `call`, `Method` objects, closures, shared spec helpers, `before`, results as `Data`*

## The story so far

Captain Brin lets you pass, and you take the spiral stairs down by lantern light. At the bottom, the stair ends in a wall of iron bars, and a heavy lock hangs from them: old, black, and clever.

This is the lock you've been walking toward since the service gate. Picking it means a real roll against a real difficulty. And that raises a problem you've been quietly avoiding. A game full of dice sounds impossible to test. How can you write a spec for something that comes out differently every time?

The answer is to make sure the code never rolls the dice itself.

## The quest log

By the end of this unit, these specs will pass:

- [ ] A die only ever shows faces it actually has, and every face comes up
- [ ] An ability check takes its roll from dice it's **handed**, so specs can load them
- [ ] A check succeeds exactly when the roll plus the modifier meets the difficulty
- [ ] With real dice, a check still produces a roll between 1 and 20
- [ ] A locked exit blocks `go`, and `pick` tries to open it
- [ ] A failed pick leaves the lock closed, and a good one opens it

## Before you start

Run `bundle exec rake`. Everything from Units 1 through 7 should be green. All new code goes in `lib/` and `spec/`.

## Part 1: Real dice

Start with the dice themselves. How do you test randomness? You can't predict *which* number comes up, but you can state facts that must always be true.

Create `spec/dice_spec.rb`:

```ruby
require "dice"

RSpec.describe "roll_die" do
  it "stays within the faces of the die" do
    1000.times do
      expect(roll_die(6)).to be_between(1, 6)
    end
  end
end
```

(A loop inside a spec is fine here. We want one check that must hold for *every* roll.)

```
LoadError:
  cannot load such file -- dice
```

Create `lib/dice.rb` with the least that passes:

```ruby
def roll_die(sides)
  1
end
```

Green. A die that always shows 1 stays within its faces, so we need a spec that catches the cheat:

```ruby
  it "shows every face eventually" do
    seen = Array.new(1000) { roll_die(6) }.uniq.sort

    expect(seen).to eq([1, 2, 3, 4, 5, 6])
  end
```

`Array.new(1000) { ... }` builds an array by running the block 1000 times. `uniq` removes duplicates, and `sort` puts them in order. After a thousand rolls, we should have seen all six faces.

```
       expected: [1, 2, 3, 4, 5, 6]
            got: [1]
```

Ruby's `rand` does the real work:

```ruby
def roll_die(sides)
  rand(1..sides)
end
```

`rand(1..sides)` picks a whole number from 1 up to and **including** `sides`. Run `bundle exec rake`. Green.

### Could that spec ever fail by bad luck?

It's a fair worry. A spec that fails once in a while for no reason is called **flaky**, and flaky specs are poison: people learn to ignore red. So do the math. The chance that a particular face *never* shows up in 1000 rolls is (5/6) to the power of 1000, and across six faces the chance of failure is about 4 in 10^79. That's far less likely than a cosmic ray flipping a bit in your computer's memory during the run. For practical purposes it's deterministic, and it's the right way to test randomness directly: assert only facts that are true for *every* run, or false with astronomically small probability.

## Part 2: The lock problem

But randomness creates a bigger problem. Imagine the ability check rolled its own dice:

```ruby
def ability_check(character, ability, dc:)
  roll = rand(1..20)
  # ...
end
```

How would you write "Wren picks the lock"? Whatever you assert, the dice might disagree, and your spec passes about half the time. That's the worst kind of flaky.

There are three common ways out:

1. **Seed the generator.** `srand(42)` or `Random.new(42)` makes the sequence repeatable. But the spec now depends on the exact numbers Ruby's generator produces, which aren't guaranteed to stay the same across Ruby versions. And *why* a roll of 7 is expected is a mystery to the next reader. Change the order of two rolls, and every spec breaks.
2. **Stub `rand`.** RSpec can replace `rand` for the duration of a spec (`allow(...).to receive(:rand)`). It works, but your spec is now welded to the *internals* of the code: rewrite how the check rolls, and the spec breaks even though nothing is wrong.
3. **Don't roll inside the code at all.** Make the dice something the code is **handed**.

The third option is called **dependency injection**. You've already used it. In Unit 4, you handed the game a keyboard and a screen instead of letting it grab `$stdin`. It's a fancy name for a simple habit: instead of reaching out and grabbing a dependency (here, the dice), a method takes it as a parameter. Real code passes real dice, and specs pass **loaded** dice.

## Part 3: Handing in the dice

What does it mean to "hand in dice"? We need something that can answer the question "roll a die with this many sides." In Ruby, that's just a **callable**: an object you can call. The simplest one is a **lambda**:

```ruby
roll_eight = ->(sides) { 8 }

roll_eight.call(20)    # => 8
roll_eight.(20)        # => 8   (a shortcut for call)
```

`->(sides) { 8 }` means "a function that takes a number of sides, ignores it, and always returns 8." That's a loaded die. And a lambda is an object, so you can store it in a variable, pass it to a method, or return it from one. In Ruby, **functions can be values**.

(A lambda is a kind of `Proc`. The difference that matters: a lambda checks the number of arguments you give it, and complains if it's wrong.)

### Method objects

Your real die is a method, `roll_die`. Ruby can turn *any* method into a callable object with `method`:

```ruby
roller = method(:roll_die)

roller.call(6)               # => 4
roller.source_location       # => ["/.../lib/dice.rb", 1]
```

The result is a `Method` object. It works exactly like the lambda: call it with `call`. (And `source_location` should look familiar from Unit 2's "scrying" section.)

So a "way to roll" is anything that responds to `call` with a number of sides and returns a number. A lambda, a `Method`, or something you invent. A method can take one as a keyword argument, with the real thing as its default.

## Part 4: A box of loaded dice

A fight or a check might need several rolls, in a specific order. We want dice that return a **sequence** of values we choose. Every spec file will want this, so it belongs somewhere shared.

Create a folder `spec/support/` and a file `spec/support/dice_helpers.rb`:

```ruby
module DiceHelpers
  # Builds a roller that returns the given values, one per roll, in order.
  def loaded_dice(*values)
    results = values.each
    ->(sides) { results.next }
  end
end

RSpec.configure do |config|
  config.include DiceHelpers
end
```

There's a lot packed in here, so go slowly:

- A **module** is a named bundle of methods. (Unit 10 introduces modules properly.) `config.include DiceHelpers` tells RSpec to mix those methods into every example, so `loaded_dice` is available everywhere without any `require`.
- `*values` collects all the arguments into an array, so `loaded_dice(8, 3, 15)` gives `values` of `[8, 3, 15]`.
- `values.each` with no block gives you an **enumerator**, an object that hands out one value at a time. `next` fetches the next one.
- The lambda **remembers** `results` between calls, even though `loaded_dice` has finished running. That's called a **closure**: a block of code that carries its surroundings with it. Each call to the lambda returns the next loaded number.

Now load it. Open `spec/spec_helper.rb` and add this line near the bottom:

```ruby
require_relative "support/dice_helpers"
```

And add a spec so you trust your own tool. Add to `spec/dice_spec.rb`:

```ruby
RSpec.describe "loaded_dice" do
  it "hands out its values in order" do
    dice = loaded_dice(8, 3, 15)

    expect(dice.call(20)).to eq(8)
    expect(dice.call(20)).to eq(3)
    expect(dice.call(6)).to eq(15)
  end
end
```

Run `bundle exec rake`. Green.

## Part 5: The ability check

The lock is a DC 15 check (DC stands for **difficulty class**). You roll a d20, add the modifier for the right ability, and compare the total to the DC. Wren has Dexterity 14, a +2 modifier.

We want a check to tell the story of what happened: the roll, the modifier, and the total. A result like that is a **value**, so it's a job for `Data`.

Write the table first. Create `spec/checks_spec.rb`:

```ruby
require "character"
require "checks"

RSpec.describe "ability_check" do
  let(:wren) { Character.new(name: "Wren", abilities: { dexterity: 14 }) }

  [
    ["a roll that exactly meets the DC", 13, true],
    ["a roll one short", 12, false],
    ["a high roll", 20, true],
    ["a low roll", 1, false]
  ].each do |label, roll, expected|
    it "#{expected ? "succeeds" : "fails"} with #{label}" do
      result = ability_check(wren, :dexterity, dc: 15, roller: loaded_dice(roll))

      expect(result.success?).to be(expected)
    end
  end

  it "reports the roll, the modifier, and the total" do
    result = ability_check(wren, :dexterity, dc: 15, roller: loaded_dice(13))

    expect(result.roll).to eq(13)
    expect(result.modifier).to eq(2)
    expect(result.total).to eq(15)
  end

  it "rolls real dice when none are handed in" do
    200.times do
      result = ability_check(wren, :dexterity, dc: 15)

      expect(result.roll).to be_between(1, 20)
    end
  end
end
```

A roll of 13 plus 2 makes 15, which meets the DC. A roll of 12 makes 14, one short. And the last example is a **smoke test**: it can't check exact outcomes, but it proves the real wiring runs, and it can never flake.

```
LoadError:
  cannot load such file -- checks
```

Create `lib/checks.rb`:

```ruby
require_relative "abilities"
require_relative "dice"

# The outcome of an ability check.
CheckResult = Data.define(:roll, :modifier, :dc) do
  def total
    roll + modifier
  end

  def success?
    total >= dc
  end
end

# Rolls a d20, adds the ability modifier, and compares the total to the DC.
#
# @param character [Character]
# @param ability [Symbol] for example :dexterity
# @param dc [Integer] the difficulty class
# @param roller [#call] given a number of sides, returns a roll
# @return [CheckResult]
# @example
#   wren = Character.new(name: "Wren", abilities: { dexterity: 14 })
#   ability_check(wren, :dexterity, dc: 15, roller: ->(sides) { 13 }).success? # => true
def ability_check(character, ability, dc:, roller: method(:roll_die))
  modifier = ability_modifier(character.abilities.fetch(ability, 10))
  CheckResult.new(roll: roller.call(20), modifier: modifier, dc: dc)
end
```

Look at the default value: `roller: method(:roll_die)`. If nobody hands in dice, the check uses real ones, so game code stays simple (`ability_check(wren, :dexterity, dc: 15)`) while specs can swap in anything. And because a `Data` class can have methods, `CheckResult` knows how to compute its own total and whether it succeeded.

Run `bundle exec rake`. All of it passes. Three of your earlier pieces just worked together: `ability_modifier` from Unit 1, the character's abilities from Unit 6, and a table from Unit 7. The specs now read like a story: "load the dice with a 13, run the check, it succeeds."

## Part 6: A locked door

Now put the lock in the game. A room should be able to lock one of its exits. Add specs to `spec/room_spec.rb`:

```ruby
  it "can lock an exit" do
    courtyard.connect(:north, hall)
    courtyard.lock(:north, dc: 15)

    expect(courtyard.locked?(:north)).to be(true)
    expect(courtyard.lock_dc(:north)).to eq(15)
    expect(courtyard.locked?(:south)).to be(false)
  end

  it "can unlock an exit" do
    courtyard.connect(:north, hall)
    courtyard.lock(:north, dc: 15)
    courtyard.unlock(:north)

    expect(courtyard.locked?(:north)).to be(false)
  end
```

```
NoMethodError:
  undefined method 'lock' for an instance of Room
```

A hash from direction to difficulty does the job. In `lib/room.rb`, add `@locks = {}` to `initialize`, and these methods:

```ruby
  def initialize(name, items: [])
    @name = name
    @items = items
    @exits = {}
    @locks = {}
  end

  # ...

  def lock(direction, dc:)
    @locks[direction] = dc
  end

  def locked?(direction)
    @locks.key?(direction)
  end

  def lock_dc(direction)
    @locks.fetch(direction)
  end

  def unlock(direction)
    @locks.delete(direction)
  end
```

Run `bundle exec rake`. Green.

### Narrating a check

The game will tell the player what happened. Add a spec to `spec/narrator_spec.rb` (and `require "checks"` at the top of the file):

```ruby
RSpec.describe "describe_check" do
  it "shows the roll, the modifier, and the total against the DC" do
    result = CheckResult.new(roll: 13, modifier: 2, dc: 15)

    expect(describe_check(result)).to eq("You roll 13 +2 = 15 against 15.")
  end
end
```

```ruby
def describe_check(result)
  "You roll #{result.roll} #{format("%+d", result.modifier)} = #{result.total} against #{result.dc}."
end
```

(`format("%+d", ...)` again, from Unit 2.) Green.

### The game picks locks

Now the game. Add a nested group to `spec/game_spec.rb`:

```ruby
  describe "locked doors" do
    let(:cellar) { Room.new("cellar") }
    let(:storeroom) { Room.new("storeroom") }
    let(:rolls) { [] }
    let(:game) { Game.new(storeroom, roller: loaded_dice(*rolls)) }

    before do
      storeroom.connect(:down, cellar)
      storeroom.lock(:down, dc: 15)
    end

    it "won't let you walk through a locked exit" do
      expect(game.handle("go down")).to eq("The way down is locked.")
    end

    it "opens the lock when the roll is high enough" do
      rolls << 13

      expect(game.handle("pick down"))
        .to eq("You roll 13 +2 = 15 against 15. Click! The lock gives way.")
      expect(game.handle("go down")).to start_with("You stand in the Cellar.")
    end

    it "leaves the lock closed when the roll is too low" do
      rolls.push(12, 18)

      expect(game.handle("pick down"))
        .to eq("You roll 12 +2 = 14 against 15. The pick slips. Try again.")
      expect(game.handle("go down")).to eq("The way down is locked.")
      expect(game.handle("pick down")).to include("Click!")
    end

    it "has nothing to pick where nothing is locked" do
      expect(game.handle("pick north")).to eq("There is nothing to pick that way.")
    end

    it "asks what to pick when you don't say" do
      expect(game.handle("pick")).to eq("Pick what?")
    end
  end
```

Two new things in that spec: `before do ... end` runs its block before every example in the group (it's like `let`, but for setup that *does* something), and `let(:rolls)` hands an array to `loaded_dice(*rolls)` so each example can fill in just the dice it needs. The hero is the default Wren, with Dexterity 14.

```
ArgumentError:
  unknown keyword: :roller
```

Hand the game its dice, just like its input and output. Require `checks` at the top of `lib/game.rb`, and update `initialize`:

```ruby
require_relative "character"
require_relative "checks"

class Game
  DEFAULT_ABILITIES = { strength: 8, dexterity: 14, wits: 12 }.freeze

  def initialize(start_room,
                 hero: Character.new(name: "Wren", abilities: DEFAULT_ABILITIES),
                 roller: method(:roll_die),
                 input: $stdin, output: $stdout)
    @room = start_room
    @hero = hero
    @roller = roller
    @input = input
    @output = output
    @finished = false
  end
```

Add a branch to `handle`:

```ruby
    when "pick"
      pick(noun)
```

Update `go` so a locked exit blocks you, and add `pick`:

```ruby
  def go(direction)
    return "Go where?" if direction.nil?

    heading = direction.to_sym
    return "The way #{heading} is locked." if @room.locked?(heading)

    destination = @room.go(heading)
    return "You can't go that way." if destination.nil?

    @room = destination
    look
  end

  def pick(direction)
    return "Pick what?" if direction.nil?

    heading = direction.to_sym
    return "There is nothing to pick that way." unless @room.locked?(heading)

    result = ability_check(@hero, :dexterity, dc: @room.lock_dc(heading), roller: @roller)
    if result.success?
      @room.unlock(heading)
      "#{describe_check(result)} Click! The lock gives way."
    else
      "#{describe_check(result)} The pick slips. Try again."
    end
  end
```

Run `bundle exec rake`. Green.

### Wire it into the world

In `lib/world.rb`, add the crystal tunnel beyond the stair, and lock the way down:

```ruby
  tunnel = Room.new("crystal tunnel")
  storeroom.connect(:down, tunnel)
  storeroom.lock(:down, dc: 15)
```

And add a walkthrough, with loaded dice so it can never flake. In `spec/walkthrough_spec.rb`:

```ruby
  it "picks the lock and enters the crystal tunnel" do
    input = StringIO.new("go north\ngo east\npick down\ngo down\nquit\n")
    output = StringIO.new
    game = Game.new(build_world, roller: loaded_dice(20), input: input, output: output)

    game.run

    expect(output.string).to include("Click! The lock gives way.")
    expect(output.string).to include("You stand in the Crystal Tunnel.")
  end
```

Run everything:

```bash
bundle exec rake
```

Run it a few more times. It should pass every time.

## Run the game

```bash
ruby bin/adventure
```

This time the dice are real, so your luck will vary:

```
> go north
You stand in the Courtyard. Exits: south, north, east.
> go east
You stand in the Storeroom. Exits: west, down.
You see: rope, torch, key.
> go down
The way down is locked.
> pick down
You roll 6 +2 = 8 against 15. The pick slips. Try again.
> pick down
You roll 14 +2 = 16 against 15. Click! The lock gives way.
> go down
You stand in the Crystal Tunnel. Exit: up.
```

(You need a 13 or better on the d20—8 out of 20 faces, or 40 percent of tries.)

## Final code

`lib/dice.rb`:

```ruby
# Rolls one die.
#
# @param sides [Integer] the number of faces
# @return [Integer] a number from 1 to sides, inclusive
# @example
#   roll_die(6) # => 4
def roll_die(sides)
  rand(1..sides)
end
```

`lib/checks.rb` and `spec/support/dice_helpers.rb` are shown above.

## In the wild

- **Hand it in.** Rails offers `travel_to`, which replaces the clock for the duration of a block, so specs don't depend on the current time. It's the stubbing approach. Many Ruby libraries instead take a clock or a random-number generator as an argument. Both work, and now you know the tradeoff.
- `Random.new(seed)` creates a generator object you can hand around. It's seedable, and it works as a roller too: `->(sides) { generator.rand(1..sides) }`.
- RSpec itself is built from callable objects and blocks, which is why `describe` and `it` can take them.
- Callable objects show up everywhere in Ruby: `method(:name)`, lambdas, and Rails' route constraints.

## Loot (what you learned)

- Test randomness directly by asserting facts that are always true (a range, a complete set of faces)
- A spec that fails by bad luck is **flaky**, so design random specs so failure is astronomically unlikely
- **Dependency injection:** hand code the things it depends on instead of letting it grab them
- A lambda is a callable object: `->(sides) { 8 }` and `call`
- `method(:name)` turns a method into a callable `Method` object
- A closure remembers the variables around where it was created
- A default (`roller: method(:roll_die)`) keeps production code simple while specs substitute fakes
- `config.include` shares helper methods with every example
- `before` runs setup before each example, and `let` keeps test data lazy and fresh
- A `Data` class can carry methods, so a result can know how to judge itself
- A **smoke test** with real dice proves the default wiring works without asserting exact results

## Side quests

- **Honest dice.** `loaded_dice(8)` raises a confusing `StopIteration` if code rolls more times than you loaded. Make it fail with a clear message instead, so a spec that rolls too often tells you exactly what went wrong.
- **Checking the die size.** Right now a bug that rolls a d6 instead of a d20 would slip through. Make the loaded dice remember the `sides` they were asked for, and add a spec that a check asks for a d20.
- **Try the key.** If the hero is carrying the `key`, `go down` should open the lock without a roll. Write the specs first.
- **Wits and Strength.** Add a locked chest that's opened with a Strength check. What changes, and what doesn't?
- **A seeded experiment.** Just to see the difference, write a spec using `Random.new(1)`. What would you have to explain to the next reader?
- **Use a different callable.** Pass `Random.new(7).method(:rand)` as a roller. Why doesn't it work as-is? (Hint: its argument is a range, not a number of sides.) How would you adapt it?

## Next quest

The iron gate swings open on a screech of rusted hinges. Beyond it you can see crystal walls throwing back your lantern light, and a shape in the glittering dark. Something small and quick is in there with you.

You've got a sheet that lists your armor class and a die you can load. What you don't have is something to fight. In **Unit 9**, you build your first monster, learn how **state** (hit points that go down) and **behavior** (attacks that land) belong together in a class, and survive the ambush.

## Save your progress

When all specs are green, commit and tag it:

```bash
git add .
git commit -m "Add unit 8"
git tag unit-08-done
```

---

*Co-drafted with Claude, an AI assistant made by Anthropic. Edited, revised, and improved with natural, human intelligence.*
