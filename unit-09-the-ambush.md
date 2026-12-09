# Unit 9: The Ambush

*Concepts: state and behavior, objects that change, `self.` and setters, duck typing, sharing behavior with a method, `attr_accessor`, `nil` as "nothing here", a first fight*

## The story so far

The iron gate swings open on a screech of hinges. Beyond it the tunnel glitters: crystal walls throw your lantern light back at you from a hundred angles, and for a moment you can't tell where the walls end.

Then something drops from a ledge, and you hear it land.

It's small and green and quick, and it's holding a notched cleaver. Goblins have been let loose in the lower levels, and they don't care about writs. To fight one, you need more than functions. You need things that have **state** (hit points that go down) and **behavior** (attacks that land). You need your first monster.

## The quest log

By the end of this unit, these specs will pass:

- [ ] A monster knows its name, hit points, armor class, attack bonus, and damage
- [ ] Taking damage lowers a monster's hit points, but never below zero
- [ ] A monster that has run out of hit points is defeated
- [ ] A character has hit points, and takes damage the same way
- [ ] A character's armor class counts their armor
- [ ] A monster's attack hits or misses, using the dice it's handed
- [ ] The hero's attack does the same
- [ ] In the game, `attack` starts a round: you strike, then the monster strikes back
- [ ] Defeating the goblin clears it from the room, and losing all your hit points ends the game

## Before you start

Run `bundle exec rake`. Everything from Units 1 through 8 should be green. All new code goes in `lib/` and `spec/`.

## Part 1: A monster

A **class** is a factory for objects, and an object has two things: **state** (what it remembers) and **behavior** (what it can do). You made rooms in Unit 3, and they remember their exits. A monster remembers different things, like how much damage it can still take, and it does different things, like fighting back.

### Write the spec first

Create `spec/monster_spec.rb`:

```ruby
require "monster"

RSpec.describe Monster do
  let(:goblin) do
    Monster.new(name: "goblin", hit_points: 7, armor_class: 12, attack_bonus: 4, damage: 3)
  end

  it "knows its own stats" do
    expect(goblin.name).to eq("goblin")
    expect(goblin.hit_points).to eq(7)
    expect(goblin.armor_class).to eq(12)
    expect(goblin.attack_bonus).to eq(4)
    expect(goblin.damage).to eq(3)
  end
end
```

```
LoadError:
  cannot load such file -- monster
```

You know the steps by now. Create `lib/monster.rb` with an empty class, then follow the errors: first `ArgumentError: unknown keyword: :name`, then `NoMethodError: undefined method 'name'`. By the time you've fixed them, you have:

```ruby
class Monster
  attr_reader :name, :hit_points, :armor_class, :attack_bonus, :damage

  def initialize(name:, hit_points:, armor_class:, attack_bonus:, damage:)
    @name = name
    @hit_points = hit_points
    @armor_class = armor_class
    @attack_bonus = attack_bonus
    @damage = damage
  end
end
```

Green. The keyword arguments make a long list of stats readable. Compare `Monster.new("goblin", 7, 12, 4, 3)` to the call in the spec, and ask yourself which one you'd want to read in six months.

### State that changes

Now the part that makes it interesting. Add specs:

```ruby
  it "loses hit points when it takes damage" do
    goblin.take_damage(4)

    expect(goblin.hit_points).to eq(3)
  end

  it "never drops below zero hit points" do
    goblin.take_damage(100)

    expect(goblin.hit_points).to eq(0)
  end

  it "is defeated when it has no hit points left" do
    expect(goblin).not_to be_defeated

    goblin.take_damage(7)

    expect(goblin).to be_defeated
  end
```

(`be_defeated` becomes a call to `defeated?`.) Write the methods:

```ruby
  def take_damage(amount)
    @hit_points = [@hit_points - amount, 0].max
  end

  def defeated?
    @hit_points.zero?
  end
```

`[@hit_points - amount, 0].max` picks the larger of the two numbers, which keeps hit points from going negative. That's a handy way to write a floor. Run `bundle exec rake`. Green.

Look at what just happened. `take_damage` is a **method that changes the object's state**. The goblin's `@hit_points` is now a different number than it was a moment ago, and every other method sees the new value. That's what an object *is*: state that persists, and behavior that acts on it.

## Part 2: The hero has hit points, too

In Unit 6, the character was a `Struct` with a name, abilities, and a backpack. A hero who can be hurt needs hit points. Add specs to `spec/character_spec.rb`, in the `describe Character` block:

```ruby
  it "starts with 10 hit points" do
    expect(Character.new(name: "Wren").hit_points).to eq(10)
  end

  it "loses hit points when it takes damage" do
    wren = Character.new(name: "Wren", hit_points: 10)
    wren.take_damage(4)

    expect(wren.hit_points).to eq(6)
  end

  it "never drops below zero hit points" do
    wren = Character.new(name: "Wren", hit_points: 3)
    wren.take_damage(100)

    expect(wren.hit_points).to eq(0)
  end

  it "is alive until its hit points run out" do
    wren = Character.new(name: "Wren", hit_points: 3)
    expect(wren).to be_alive

    wren.take_damage(3)

    expect(wren).not_to be_alive
  end
```

```
NoMethodError:
  undefined method 'hit_points' for an instance of Character
```

Add the field to the `Struct` and give it a default of 10 in `initialize`:

```ruby
Character = Struct.new(:name, :abilities, :backpack, :hit_points, keyword_init: true) do
  def initialize(name:, abilities: {}, backpack: Backpack.new, hit_points: 10)
    super(name: name, abilities: abilities, backpack: backpack, hit_points: hit_points)
  end
end
```

The first spec passes. Now `take_damage`. A first instinct is to copy the monster's version, but a `Struct` has no instance variables to point at. It has *attributes*, which you read by name. Try it the obvious way:

```ruby
  def take_damage(amount)
    hit_points = [hit_points - amount, 0].max
  end
```

```
NoMethodError:
  undefined method '-' for nil
```

That's a famously confusing error. When Ruby sees `hit_points = ...`, it creates a brand-new **local variable** named `hit_points`, and on the right-hand side that variable is still `nil`. It's not the attribute at all. To change an attribute, you have to say **`self.`** so Ruby knows you mean the setter method:

```ruby
  def take_damage(amount)
    self.hit_points = [hit_points - amount, 0].max
  end

  def alive?
    hit_points.positive?
  end
```

Reading doesn't need `self.` (`hit_points - amount` finds the getter), but *assigning* does. Run `bundle exec rake`. Green. Remember this one. It bites everybody once.

### Armor class on the character

Now that hit points are on the character, the character can also know its own **armor class**. Add a spec:

```ruby
  it "has an armor class based on its dexterity and its armor" do
    wren = Character.new(name: "Wren", abilities: { dexterity: 14 })
    expect(wren.armor_class).to eq(12)

    wren.backpack.add("leather armor")
    expect(wren.armor_class).to eq(14)
  end
```

```ruby
  def armor_class
    dexterity = abilities.fetch(:dexterity, 10)
    armor_class_for(dexterity, armor_bonus: total_armor_bonus(backpack.items))
  end
```

(This is why we named the Unit 7 method `armor_class_for`. A method called `armor_class` that calls a method called `armor_class` would only call itself.)

The sheet can now use it, and show hit points. **Change the spec first.** Update the first example in `describe "describe_sheet"` in `spec/character_spec.rb`:

```ruby
    expect(describe_sheet(wren)).to eq(
      [
        "Wren",
        "Strength 8 (-1)",
        "Dexterity 14 (+2)",
        "Hit points: 10.",
        "You carry: rope.",
        "Weight carried: 3.",
        "Armor class: 12."
      ].join("\n")
    )
```

And update `describe_sheet`:

```ruby
def describe_sheet(character)
  names = character.backpack.items

  lines = [
    character.name,
    describe_abilities(character.abilities),
    "Hit points: #{character.hit_points}.",
    character.backpack.describe,
    "Weight carried: #{character.backpack.weight}."
  ]
  lines << "Armor worn: #{armor_pieces(names).join(", ")}." if armored?(names)
  lines << "Armor class: #{character.armor_class}."
  lines.join("\n")
end
```

Run `bundle exec rake`. Green.

## Part 3: Attacks

A fight needs an **attack**. In Unit 7, you wrote `attack_hits`, which answers "does this roll hit?" Now we need something that rolls, checks, and *does damage*. And since you wrote Unit 8, you know the dice have to be **handed in**.

The result of an attack is a value: what was rolled, and how much damage was done. That's a job for `Data`, which you've used twice now. Add this spec to `spec/combat_spec.rb`:

```ruby
RSpec.describe AttackResult do
  it "is a hit when it did damage" do
    expect(AttackResult.new(roll: 15, damage: 4)).to be_hit
  end

  it "is a miss when it did none" do
    expect(AttackResult.new(roll: 3, damage: 0)).not_to be_hit
  end
end
```

```
NameError:
  uninitialized constant AttackResult
```

Add it to `lib/combat.rb`:

```ruby
AttackResult = Data.define(:roll, :damage) do
  def hit?
    damage.positive?
  end
end
```

### One attack, many attackers

Monsters and heroes both attack. They roll a d20, add a bonus, compare with the target's armor class, and on a hit, hurt the target. The only differences are the bonus and the damage. Rather than write that logic twice, write it once as a method that both can call. We'll test it through the monster first. Add `require "character"` at the top of `spec/monster_spec.rb`, and add:

```ruby
  describe "attacking" do
    let(:wren) do
      Character.new(name: "Wren", abilities: { strength: 8, dexterity: 14 }, hit_points: 10)
    end

    it "hurts the hero on a hit" do
      result = goblin.attack(wren, roller: loaded_dice(8))

      expect(result).to be_hit
      expect(result.damage).to eq(3)
      expect(wren.hit_points).to eq(7)
    end

    it "leaves the hero unharmed on a miss" do
      result = goblin.attack(wren, roller: loaded_dice(7))

      expect(result).not_to be_hit
      expect(wren.hit_points).to eq(10)
    end
  end
```

Wren's armor class is 12. The goblin's bonus is +4, so a roll of 8 totals 12 and ties, which hits. A roll of 7 totals 11 and misses.

```
NoMethodError:
  undefined method 'attack' for an instance of Monster
```

Now the shared method. Require `dice` at the top of `lib/combat.rb`, and add `make_attack`:

```ruby
require_relative "abilities"
require_relative "dice"

# ...

# Rolls to attack, and applies the damage on a hit.
#
# @param attack_bonus [Integer]
# @param damage [Integer] the damage done on a hit
# @param target [#armor_class, #take_damage] anything that can be hit
# @param roller [#call] given a number of sides, returns a roll
# @return [AttackResult]
def make_attack(attack_bonus:, damage:, target:, roller: method(:roll_die))
  roll = roller.call(20)
  hit = attack_hits(roll: roll, attack_bonus: attack_bonus, target_ac: target.armor_class)
  return AttackResult.new(roll: roll, damage: 0) unless hit

  target.take_damage(damage)
  AttackResult.new(roll: roll, damage: damage)
end
```

Notice what the `target` has to be: *anything* that answers `armor_class` and `take_damage`. It doesn't matter whether it's a `Monster` or a `Character`. Ruby doesn't check the class, it only cares whether the object responds to the method. This is called **duck typing**, from the saying "if it walks like a duck and quacks like a duck, it's a duck."

Then require `combat` at the top of `lib/monster.rb`, and add `attack`:

```ruby
require_relative "combat"

class Monster
  # ...

  def attack(target, roller: method(:roll_die))
    make_attack(attack_bonus: @attack_bonus, damage: @damage, target: target, roller: roller)
  end
end
```

Run `bundle exec rake`. Green.

### The hero strikes back

The hero's attack bonus comes from Strength, plus 2 for training, and their sword does 4 damage. Add `require "monster"` at the top of `spec/character_spec.rb`, and add:

```ruby
  describe "attacking" do
    let(:goblin) do
      Monster.new(name: "goblin", hit_points: 7, armor_class: 12, attack_bonus: 4, damage: 3)
    end

    it "has an attack bonus of its strength modifier plus 2" do
      expect(Character.new(name: "Wren", abilities: { strength: 8 }).attack_bonus).to eq(1)
      expect(Character.new(name: "Corin", abilities: { strength: 14 }).attack_bonus).to eq(4)
    end

    it "hurts a monster on a hit" do
      corin = Character.new(name: "Corin", abilities: { strength: 14 })

      result = corin.attack(goblin, roller: loaded_dice(8))

      expect(result).to be_hit
      expect(goblin.hit_points).to eq(3)
    end

    it "leaves a monster unharmed on a miss" do
      corin = Character.new(name: "Corin", abilities: { strength: 14 })

      corin.attack(goblin, roller: loaded_dice(7))

      expect(goblin.hit_points).to eq(7)
    end
  end
```

With +4 to attack, a roll of 8 totals 12 and hits, and a roll of 7 totals 11 and misses. Require `abilities` at the top of `lib/character.rb`, and add the methods:

```ruby
require_relative "abilities"
require_relative "backpack"
require_relative "combat"
require_relative "items"
require_relative "narrator"

# ...

  def attack_bonus
    ability_modifier(abilities.fetch(:strength, 10)) + 2
  end

  def damage
    4
  end

  def attack(target, roller: method(:roll_die))
    make_attack(attack_bonus: attack_bonus, damage: damage, target: target, roller: roller)
  end
```

Run `bundle exec rake`. Green.

You can see the shape of the design: the *rule* for an attack lives in exactly one place (`make_attack`), and each kind of fighter supplies its own numbers. (`Monster` and `Character` also both define `take_damage`. Unit 16 and Unit 17 will show two ways to remove that duplication.)

## Part 4: The fight, in the game

Rooms can now hold a monster. Add `require "monster"` at the top of `spec/room_spec.rb`, and add:

```ruby
  it "has no monster unless one is placed in it" do
    expect(courtyard.monster).to be_nil
  end

  it "can hold a monster, and lose it" do
    goblin = Monster.new(name: "goblin", hit_points: 7, armor_class: 12, attack_bonus: 4, damage: 3)
    room = Room.new("crystal tunnel", monster: goblin)

    expect(room.monster).to be(goblin)

    room.monster = nil

    expect(room.monster).to be_nil
  end
```

In `lib/room.rb`, accept a keyword, and make the monster something you can both read *and* write. That's what `attr_accessor` is for: a reader and a writer in one line:

```ruby
  attr_reader :name, :items
  attr_accessor :monster

  def initialize(name, items: [], monster: nil)
    @name = name
    @items = items
    @monster = monster
    @exits = {}
    @locks = {}
  end
```

(`nil` is the natural way to say "there's no monster here.") Green.

### Narrating an attack

Add `require "combat"` at the top of `spec/narrator_spec.rb`, and add:

```ruby
RSpec.describe "describe_attack" do
  it "narrates a hit" do
    result = AttackResult.new(roll: 15, damage: 4)

    expect(describe_attack("Wren", result)).to eq("Wren rolls 15 and hits for 4.")
  end

  it "narrates a miss" do
    result = AttackResult.new(roll: 3, damage: 0)

    expect(describe_attack("Wren", result)).to eq("Wren rolls 3 and misses.")
  end
end
```

```ruby
def describe_attack(name, result)
  return "#{name} rolls #{result.roll} and misses." unless result.hit?

  "#{name} rolls #{result.roll} and hits for #{result.damage}."
end
```

### The attack command

Now the game. Add `require "monster"` to the top of `spec/game_spec.rb`, and add a nested group:

```ruby
  describe "a fight" do
    let(:goblin) do
      Monster.new(name: "goblin", hit_points: 7, armor_class: 12, attack_bonus: 4, damage: 3)
    end
    let(:tunnel) { Room.new("crystal tunnel", monster: goblin) }
    let(:wren) { Character.new(name: "Wren", abilities: { strength: 8, dexterity: 14 }) }
    let(:rolls) { [] }
    let(:game) { Game.new(tunnel, hero: wren, roller: loaded_dice(*rolls)) }

    it "mentions the monster when you look" do
      expect(game.handle("look")).to include("A goblin lurks here.")
    end

    it "lets you strike, and then the monster strikes back" do
      rolls.push(15, 3)

      expect(game.handle("attack")).to eq(
        "Wren rolls 15 and hits for 4.\nThe goblin rolls 3 and misses."
      )
      expect(goblin.hit_points).to eq(3)
    end

    it "hurts you when the monster hits" do
      rolls.push(2, 10)

      expect(game.handle("attack")).to eq(
        "Wren rolls 2 and misses.\nThe goblin rolls 10 and hits for 3."
      )
      expect(wren.hit_points).to eq(7)
    end

    it "defeats the monster and clears it from the room" do
      rolls.push(15, 3, 15)

      game.handle("attack")

      expect(game.handle("attack")).to eq(
        "Wren rolls 15 and hits for 4.\nThe goblin is defeated!"
      )
      expect(game.handle("look")).not_to include("goblin")
    end

    it "ends the game if you fall" do
      hurt_wren = Character.new(name: "Wren", abilities: { strength: 8, dexterity: 14 }, hit_points: 3)
      rolls.push(1, 20)
      doomed = Game.new(tunnel, hero: hurt_wren, roller: loaded_dice(*rolls))

      reply = doomed.handle("attack")

      expect(reply).to end_with("You collapse in the glittering dark. Game over.")
      expect(doomed).to be_finished
    end

    it "has nothing to fight in a quiet room" do
      quiet = Game.new(Room.new("courtyard"), hero: wren)

      expect(quiet.handle("attack")).to eq("There is nothing to fight here.")
    end

    it "doesn't attack something that isn't there" do
      expect(game.handle("attack dragon")).to eq("You don't see dragon here.")
    end
  end
```

Notice the loaded dice again. The sequence in the second example is *hero roll, monster roll*, and the whole fight is exactly predictable. That's Unit 8 paying off.

```
NoMethodError:
  undefined method 'monster' for ...
```

(Or `I don't understand 'attack'.` — follow the errors.) Require `monster` at the top of `lib/game.rb`, update `look` so a monster announces itself, add a branch to `handle`, and add the method:

```ruby
require_relative "character"
require_relative "checks"
require_relative "monster"

class Game
  # ...

  private

  def look
    text = @room.describe
    text += "\nYou see: #{@room.items.join(", ")}." unless @room.items.empty?
    text += "\nA #{@room.monster.name} lurks here." if @room.monster
    text
  end
```

```ruby
    when "attack"
      attack(noun)
```

```ruby
  def attack(target_name)
    monster = @room.monster
    return "There is nothing to fight here." if monster.nil?
    return "You don't see #{target_name} here." if target_name && target_name != monster.name

    lines = [describe_attack(@hero.name, @hero.attack(monster, roller: @roller))]

    if monster.defeated?
      @room.monster = nil
      lines << "The #{monster.name} is defeated!"
    else
      lines << describe_attack("The #{monster.name}", monster.attack(@hero, roller: @roller))
      unless @hero.alive?
        @finished = true
        lines << "You collapse in the glittering dark. Game over."
      end
    end

    lines.join("\n")
  end
```

One round means: you strike; if the monster survives, it strikes back; and if that was too much for you, the game ends. Run `bundle exec rake`. All green.

### The ambush

Put a goblin in the tunnel. Require `monster` at the top of `lib/world.rb`, and change the tunnel:

```ruby
require_relative "monster"
require_relative "room"

def build_world
  # ...
  goblin = Monster.new(name: "goblin", hit_points: 7, armor_class: 12, attack_bonus: 4, damage: 3)
  tunnel = Room.new("crystal tunnel", monster: goblin)
```

And add a walkthrough, with loaded dice (the first roll opens the lock, then the fight):

```ruby
  it "fights the goblin in the crystal tunnel" do
    input = StringIO.new("go north\ngo east\npick down\ngo down\nattack\nattack\nquit\n")
    output = StringIO.new
    game = Game.new(build_world, roller: loaded_dice(20, 15, 3, 15), input: input, output: output)

    game.run

    expect(output.string).to include("A goblin lurks here.")
    expect(output.string).to include("The goblin is defeated!")
  end
```

Run `bundle exec rake`, then play it for real:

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
Wren rolls 3 and misses.
The goblin rolls 15 and hits for 3.
> sheet
Wren
Strength 8 (-1)
Dexterity 14 (+2)
Wits 12 (+1)
Hit points: 7.
You carry: ...
```

Win a few, lose a few. Wren has a sword arm of +1 and an armor class of 12, so a trip to the armory first is a smart idea. (Armor class 15 makes the goblin miss far more often.)

## Vocabulary quiz

Learning about classes introduces a lot of new words, and some of them have synonyms. Fill in the blanks, and then check yourself.

A _________ is a factory that makes _________.

Objects have their own _________ and a shared set of _________.

An object's state lives in _________ variables, which start with an _________ sign.

To change an attribute inside a `Struct`, you must write `self.` because otherwise Ruby thinks you're making a _________.

A method that works on anything that answers `armor_class` and `take_damage`, whatever its class, is using _________ typing.

**Answers:** A *class* is a factory that makes *objects*. Objects have their own *state* and a shared set of *methods* (or *behavior*). An object's state lives in *instance* variables, which start with an *@* sign. Without `self.`, Ruby thinks you're making a *local variable*. That's *duck* typing.

## Final code

`lib/monster.rb`:

```ruby
require_relative "combat"

# Something the hero can fight.
class Monster
  attr_reader :name, :hit_points, :armor_class, :attack_bonus, :damage

  def initialize(name:, hit_points:, armor_class:, attack_bonus:, damage:)
    @name = name
    @hit_points = hit_points
    @armor_class = armor_class
    @attack_bonus = attack_bonus
    @damage = damage
  end

  # Loses hit points, but never goes below zero.
  def take_damage(amount)
    @hit_points = [@hit_points - amount, 0].max
  end

  def defeated?
    @hit_points.zero?
  end

  # @param target [#armor_class, #take_damage]
  # @return [AttackResult]
  def attack(target, roller: method(:roll_die))
    make_attack(attack_bonus: @attack_bonus, damage: @damage, target: target, roller: roller)
  end
end
```

`lib/character.rb`:

```ruby
require_relative "abilities"
require_relative "backpack"
require_relative "combat"
require_relative "items"
require_relative "narrator"

# The hero. Unlike an Item, a character changes over the course of the game.
Character = Struct.new(:name, :abilities, :backpack, :hit_points, keyword_init: true) do
  def initialize(name:, abilities: {}, backpack: Backpack.new, hit_points: 10)
    super(name: name, abilities: abilities, backpack: backpack, hit_points: hit_points)
  end

  def take_damage(amount)
    self.hit_points = [hit_points - amount, 0].max
  end

  def alive?
    hit_points.positive?
  end

  # How hard the hero is to hit, counting any armor carried.
  def armor_class
    dexterity = abilities.fetch(:dexterity, 10)
    armor_class_for(dexterity, armor_bonus: total_armor_bonus(backpack.items))
  end

  def attack_bonus
    ability_modifier(abilities.fetch(:strength, 10)) + 2
  end

  def damage
    4
  end

  def attack(target, roller: method(:roll_die))
    make_attack(attack_bonus: attack_bonus, damage: damage, target: target, roller: roller)
  end
end

# @return [String] the character's writ, one line per fact
def describe_sheet(character)
  names = character.backpack.items

  lines = [
    character.name,
    describe_abilities(character.abilities),
    "Hit points: #{character.hit_points}.",
    character.backpack.describe,
    "Weight carried: #{character.backpack.weight}."
  ]
  lines << "Armor worn: #{armor_pieces(names).join(", ")}." if armored?(names)
  lines << "Armor class: #{character.armor_class}."
  lines.join("\n")
end
```

## In the wild

- **State and behavior together** is what object-oriented programming means. ActiveRecord models in Rails are exactly this: attributes (state) and methods like `save` and `valid?` (behavior).
- **Duck typing** is why Ruby code reads so flexibly. A method that calls `each` works with an array, a hash, a file, or your own collection, as long as it answers `each`. You'll write your own in Unit 11.
- **"Tell, don't ask."** `make_attack` *tells* the target to take damage. It doesn't reach into the target's hit points and change them. Code written this way is easier to change.
- A `nil` that means "no monster here" is simple and common, but it's also the source of many crashes. If you find yourself checking for `nil` in many places, it may be time for an object that stands for "nothing." (It's called the *null object* pattern.)

## Loot (what you learned)

- An object has **state** (instance variables) and **behavior** (methods that use and change it)
- `take_damage` changes state, and the floor `[x - amount, 0].max` keeps it from going negative
- Keyword arguments make long lists of values readable
- Inside a `Struct`, assigning an attribute needs `self.`, or you'll create a local variable by accident
- `attr_accessor` is a reader and a writer in one line
- **Duck typing:** code can work with any object that answers the right methods
- A rule that two kinds of object share can live in one method that both call
- `Data` is great for results (`AttackResult`) that never change
- Loaded dice make a whole fight predictable
- A `nil` can mean "nothing here," and `if @room.monster` reads naturally

## Side quests

- **A better goblin.** Give the goblin a name that can be capitalized properly in narration (`The goblin` vs `The Goblin`). Where would you put that logic?
- **Run away.** Add a `flee` command that leaves the fight by going back up. Does the goblin get a free attack as you go?
- **Spoils.** When the goblin is defeated, it drops an item into the room. Write the specs first. (You'll build proper loot tables in Unit 10.)
- **Healing.** Add a healing potion to the catalog, and a `drink` command. Remember that hit points should never go above a maximum.
- **A second monster.** Create a `giant rat` and put it in the tunnel too. What breaks? (A room currently holds only one monster. In Unit 11, you'll learn to fight many.)
- **Checking the die.** Write a spec that proves a monster's attack rolls a d20, by making your loaded dice record the number of sides they were asked for.
- **Spot the duplication.** `Monster` and `Character` have identical `take_damage` logic. Write them side by side. How might you share the code? Keep the answer. It's the topic of Unit 17.

## Next quest

The goblin falls with a clatter, and the tunnel goes quiet. In the silence, you notice something glinting in its hand. Goblins hoard shiny things. As you pry the fingers open, you realize the goblin isn't alone in having lived down here. The tunnel floor is littered with gems, coins, bits of broken crown. Tazm's dragon-fire has been feeding this place, and the royals have been taking more than his flame.

In **Unit 10**, you'll make a **treasure trove**: modules, constants, and a loot table that decides what you find. And you'll meet `map`, `reduce`, and `partition`.

## Save your progress

When all specs are green, commit and tag it:

```bash
git add .
git commit -m "Add unit 9"
git tag unit-09-done
```

---

*Co-drafted with Claude, an AI assistant made by Anthropic. Edited, revised, and improved with natural, human intelligence.*
