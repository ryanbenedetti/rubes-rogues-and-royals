# Unit 16: The Bestiary

*Concepts: inheritance (`<`), `super`, overriding methods, class-level macros, `define_method`, metaprogramming*

## The story so far

The heavy iron door swings open into the Inner Vault. High above, chains of blackened bronze descend from the vaulted ceiling into a pit of glowing embers, where Tazm lies coiled—exhausted, chained, his scales dulled by years of royal siphoning.

Between you and the chains stand King Urik's elite vault guards: **Castle Knights** in plate armor, **Fire Wyverns** bred from Tazm's own stolen embers, and **Shadow Drakes** that strike from the dark. Each one is a monster—it has hit points, an armor class, and an attack—but each kind also has its own signature trait, and you're tired of typing out five keyword arguments every time you spawn one.

It's time to build a **Bestiary**: a taxonomy of creatures using inheritance, and a tiny class-level macro that lets you declare new monster species in a single readable line.

## The quest log

By the end of this unit, these specs will pass:

- [ ] Specific monster species inherit from `Monster` (`Knight < Monster`, `Wyvern < Monster`) and reuse its combat behavior
- [ ] Subclasses can override methods and call `super` to customize behavior (such as a `Knight` reducing incoming physical damage by 1)
- [ ] A class macro (`trait :flying`, `trait :fire_breathing`) uses `define_method` to generate predicate methods (`flying?`, `fire_breathing?`) automatically
- [ ] A `Bestiary` factory spawns configured creatures by species name (`Bestiary.spawn(:knight)`)
- [ ] The Inner Vault is added to the world with a Castle Knight guarding Tazm's chains

## Before you start

Run `bundle exec rake`. Everything from Units 1 through 15 should be green. All new code goes in `lib/` and `spec/`.

## Part 1: Inheritance and `super`

In Unit 14, you used inheritance to group exceptions (`class UnknownItemError < AdventureError`). Inheritance works for domain classes too: when a `Knight` **is a** specialized kind of `Monster`, `Knight` can inherit all of `Monster`'s attributes and methods, and only define what makes a knight different.

A Castle Knight wears heavy plate that shaves 1 point off every hit it takes (to a minimum of 1 damage on a hit, or 0 if 0 damage was dealt).

### Write the spec first

Create `spec/bestiary_spec.rb`:

```ruby
require "bestiary"

RSpec.describe "Bestiary monsters" do
  describe Knight do
    let(:knight) { Knight.new }

    it "is a kind of Monster with default knight stats" do
      expect(knight).to be_a(Monster)
      expect(knight.name).to eq("castle knight")
      expect(knight.hit_points).to eq(12)
      expect(knight.armor_class).to eq(15)
    end

    it "reduces incoming damage by 1 thanks to heavy plate" do
      knight.take_damage(4)

      expect(knight.hit_points).to eq(9)
    end

    it "still takes at least 1 damage from a positive hit" do
      knight.take_damage(1)

      expect(knight.hit_points).to eq(11)
    end
  end
end
```

```
LoadError:
  cannot load such file -- bestiary
```

Create `lib/bestiary.rb`:

```ruby
require_relative "monster"

# An armored guard of Castle Oom-Sattum.
class Knight < Monster
  def initialize(name: "castle knight", hit_points: 12, armor_class: 15,
                 attack_bonus: 5, damage: 4, speed: 9)
    super(
      name: name,
      hit_points: hit_points,
      armor_class: armor_class,
      attack_bonus: attack_bonus,
      damage: damage,
      speed: speed
    )
  end

  # Heavy plate reduces incoming damage by 1 (minimum 1 on a hit).
  def take_damage(amount)
    return if amount <= 0

    reduced = [amount - 1, 1].max
    super(reduced)
  end
end
```

Look closely at both uses of **`super`**:

1. In `Knight#initialize`, `super(...)` calls `Monster#initialize` with the knight's default stats. You don't duplicate `@name = name`, `@hit_points = hit_points`, or any of the instance variable setup.
2. In `Knight#take_damage`, `Knight` overrides `Monster#take_damage` to calculate the reduced damage, and then calls `super(reduced)` to let `Monster#take_damage` handle subtracting from `@hit_points` and clamping at `0`.

Run `bundle exec rake`. Green.

### Composition vs Inheritance: a quick sanity check

Why make `Knight` inherit from `Monster`, while `Character` *has a* `Backpack` (composition)? Use the **"is-a" vs "has-a"** test:

- A Knight **is a** Monster: anywhere the game expects a `Monster` (`Encounter`, `attack`, `describe_lurkers`), a `Knight` fits seamlessly.
- A Character **has a** Backpack: a character is *not* a kind of bag.

Reach for composition first, and save inheritance for genuine "is-a" specializations where subclasses share a common contract.

## Part 2: Class macros and `define_method`

Now suppose different monster species have special traits—a Wyvern is `flying?` and `fire_breathing?`, a Shadow Drake is `flying?` and `shadow_born?`, and a plain `Monster` is none of those (`false` by default).

You *could* write out methods by hand on every class:

```ruby
def flying?
  true
end

def fire_breathing?
  true
end
```

Or you can write a **class macro**: a class method on `Monster` that lets any subclass declare its traits cleanly at the top of the class, just like `attr_reader :name` does!

```ruby
class Wyvern < Monster
  trait :flying, :fire_breathing
  # ...
end
```

### How `attr_reader` actually works

Back in Unit 3, we noted that `attr_reader :name` isn't a special keyword—it's just a class method that writes `def name; @name; end` for you. In Ruby, you write methods dynamically inside another method using **`define_method`**:

```ruby
define_method(:flying?) do
  true
end
```

When Ruby runs `define_method(:flying?) { true }` inside a class body, it defines an instance method named `flying?` on that class, just as if you had typed `def flying?; true; end`.

### Write the spec first

Add to `spec/bestiary_spec.rb`:

```ruby
  describe "monster traits" do
    it "defaults to false on a base Monster" do
      goblin = Monster.new(name: "goblin", hit_points: 7, armor_class: 12,
                           attack_bonus: 4, damage: 3)

      expect(goblin).not_to be_flying
      expect(goblin).not_to be_fire_breathing
    end

    it "defines predicate methods for declared traits on subclasses" do
      wyvern = Wyvern.new

      expect(wyvern).to be_a(Monster)
      expect(wyvern).to be_flying
      expect(wyvern).to be_fire_breathing
      expect(wyvern).not_to be_shadow_born
    end
  end
```

Run it. `NoMethodError: undefined method 'flying?' for an instance of Monster`.

Open `lib/monster.rb` and add the `trait` class macro, plus default `false` predicates for the known traits (or a `TRAITS` list so every monster answers every trait question consistently):

```ruby
class Monster
  TRAITS = %i[flying fire_breathing shadow_born].freeze

  # Declares one or more boolean traits on a monster class.
  #
  # @example
  #   class Wyvern < Monster
  #     trait :flying, :fire_breathing
  #   end
  def self.trait(*names)
    names.each do |name|
      define_method(:"#{name}?") { true }
    end
  end

  TRAITS.each do |name|
    define_method(:"#{name}?") { false }
  end
```

Look at what happens when `lib/monster.rb` loads:

1. `TRAITS.each` calls `define_method(:"#{name}?") { false }` on `Monster`, so every `Monster` starts with `flying?`, `fire_breathing?`, and `shadow_born?` returning `false`.
2. When `Wyvern < Monster` runs `trait :flying, :fire_breathing`, `self` inside `def self.trait` is `Wyvern`! So `define_method` defines `flying?` and `fire_breathing?` directly on `Wyvern`, overriding `Monster`'s `false` with `true`—while `shadow_born?` still inherits `false` from `Monster`.

Now add `Wyvern` and `ShadowDrake` to `lib/bestiary.rb`:

```ruby
# A winged drake bred from Tazm's stolen embers.
class Wyvern < Monster
  trait :flying, :fire_breathing

  def initialize(name: "fire wyvern", hit_points: 14, armor_class: 13,
                 attack_bonus: 5, damage: 5, speed: 14)
    super(
      name: name,
      hit_points: hit_points,
      armor_class: armor_class,
      attack_bonus: attack_bonus,
      damage: damage,
      speed: speed
    )
  end
end

# A silent stalker of the deep vaults.
class ShadowDrake < Monster
  trait :flying, :shadow_born

  def initialize(name: "shadow drake", hit_points: 10, armor_class: 14,
                 attack_bonus: 6, damage: 4, speed: 15)
    super(
      name: name,
      hit_points: hit_points,
      armor_class: armor_class,
      attack_bonus: attack_bonus,
      damage: damage,
      speed: speed
    )
  end
end
```

Run `bundle exec rake`. Green!

## Part 3: A `Bestiary` factory

Now give the game (and `WorldBuilder`) a clean way to spawn monsters by species symbol (`Bestiary.spawn(:knight)`).

### Write the spec first

Add to `spec/bestiary_spec.rb`:

```ruby
  describe Bestiary do
    it "spawns a fresh monster for each known species" do
      first = Bestiary.spawn(:knight)
      second = Bestiary.spawn(:knight)

      expect(first).to be_a(Knight)
      expect(first).not_to be(second)
    end

    it "supports all registered species" do
      expect(Bestiary.spawn(:wyvern)).to be_a(Wyvern)
      expect(Bestiary.spawn(:shadow_drake)).to be_a(ShadowDrake)
    end

    it "raises AdventureError for an unknown species" do
      expect { Bestiary.spawn(:tarrasque) }
        .to raise_error(AdventureError, /Unknown monster species: :tarrasque/)
    end
  end
```

Require `errors` at the top of `lib/bestiary.rb`, and add the `Bestiary` module:

```ruby
require_relative "errors"
require_relative "monster"

# ... (Knight, Wyvern, ShadowDrake) ...

# Registry and factory for named monster species.
module Bestiary
  SPECIES = {
    knight: Knight,
    wyvern: Wyvern,
    shadow_drake: ShadowDrake
  }.freeze

  # Spawns a fresh instance of the requested monster species.
  #
  # @param species [Symbol]
  # @return [Monster]
  # @raise [AdventureError] if the species isn't registered
  def self.spawn(species)
    klass = SPECIES.fetch(species) do
      raise AdventureError, "Unknown monster species: #{species.inspect}"
    end
    klass.new
  end
end
```

Notice why `SPECIES` stores the **classes themselves** (`Knight`, `Wyvern`, `ShadowDrake`) rather than pre-built instances: in Ruby, classes are first-class objects! Storing the class in a hash and calling `klass.new` guarantees every spawn creates a brand-new monster with full hit points, never sharing state with an earlier fight.

Run `bundle exec rake`. Green.

## Part 4: Guarding the Inner Vault

Add the Inner Vault beyond the gem cavern in `lib/world.rb`, guarded by a `Knight` spawned from the `Bestiary`.

First, add a spec in `spec/world_spec.rb`:

```ruby
  it "leads from the gem cavern south into the inner vault guarded by a castle knight" do
    cavern = build_world.go(:north).go(:east).go(:down).go(:east)
    vault = cavern.go(:south)

    expect(vault.name).to eq("inner vault")
    expect(vault.encounter.first).to be_a(Knight)
  end
```

Update `lib/world.rb`:

```ruby
require_relative "bestiary"
require_relative "monster"
require_relative "world_builder"

def build_world
  goblin = Monster.new(name: "goblin", hit_points: 7, armor_class: 12,
                       attack_bonus: 4, damage: 3, speed: 12)
  rat = Monster.new(name: "giant rat", hit_points: 3, armor_class: 10,
                    attack_bonus: 2, damage: 2, speed: 14)

  WorldBuilder.build do
    room :gate, "castle gate"
    room :courtyard, "courtyard"
    room :hall, "great hall"
    room :armory, "armory", items: ["leather armor", "wooden shield"]
    room :storeroom, "storeroom", items: ["rope", "torch", "key"]
    room :tunnel, "crystal tunnel", monsters: [goblin, rat]
    room :cavern, "gem cavern", items: ["crystal shard"], dark: true
    room :vault, "inner vault", monsters: [Bestiary.spawn(:knight)]

    connect :gate, :north, :courtyard
    connect :courtyard, :north, :hall
    connect :hall, :west, :armory
    connect :courtyard, :east, :storeroom
    connect :storeroom, :down, :tunnel
    connect :tunnel, :east, :cavern
    connect :cavern, :south, :vault

    lock :storeroom, :down, dc: 15
  end
end
```

Run `bundle exec rake`. All green.

## Run the game

```bash
ruby bin/adventure
```

```
> go north
> go west
> take all
> go east
> go south
> go east
> take all
> pick down
> go down
> go east
> go south
You stand in the Inner Vault. Exit: north.
A castle knight lurks here.
> attack
Wren rolls 16 and hits for 4.
The castle knight rolls 8 and misses.
```

Notice that Wren's 4 damage only knocked the knight from 12 down to 9—the heavy plate absorbed 1 point!

## Final code

`lib/bestiary.rb`:

```ruby
require_relative "errors"
require_relative "monster"

# An armored guard of Castle Oom-Sattum.
class Knight < Monster
  def initialize(name: "castle knight", hit_points: 12, armor_class: 15,
                 attack_bonus: 5, damage: 4, speed: 9)
    super(
      name: name,
      hit_points: hit_points,
      armor_class: armor_class,
      attack_bonus: attack_bonus,
      damage: damage,
      speed: speed
    )
  end

  # Heavy plate reduces incoming damage by 1 (minimum 1 on a hit).
  def take_damage(amount)
    return if amount <= 0

    reduced = [amount - 1, 1].max
    super(reduced)
  end
end

# A winged drake bred from Tazm's stolen embers.
class Wyvern < Monster
  trait :flying, :fire_breathing

  def initialize(name: "fire wyvern", hit_points: 14, armor_class: 13,
                 attack_bonus: 5, damage: 5, speed: 14)
    super(
      name: name,
      hit_points: hit_points,
      armor_class: armor_class,
      attack_bonus: attack_bonus,
      damage: damage,
      speed: speed
    )
  end
end

# A silent stalker of the deep vaults.
class ShadowDrake < Monster
  trait :flying, :shadow_born

  def initialize(name: "shadow drake", hit_points: 10, armor_class: 14,
                 attack_bonus: 6, damage: 4, speed: 15)
    super(
      name: name,
      hit_points: hit_points,
      armor_class: armor_class,
      attack_bonus: attack_bonus,
      damage: damage,
      speed: speed
    )
  end
end

# Registry and factory for named monster species.
module Bestiary
  SPECIES = {
    knight: Knight,
    wyvern: Wyvern,
    shadow_drake: ShadowDrake
  }.freeze

  # Spawns a fresh instance of the requested monster species.
  #
  # @param species [Symbol]
  # @return [Monster]
  # @raise [AdventureError] if the species isn't registered
  def self.spawn(species)
    klass = SPECIES.fetch(species) do
      raise AdventureError, "Unknown monster species: #{species.inspect}"
    end
    klass.new
  end
end
```

## In the wild

- **Rails' `ActiveRecord::Base` macros** (`has_many :rooms`, `validates :name, presence: true`, `scope :active, -> { ... }`) are all class methods that use `define_method` under the hood to generate reader, writer, and query methods when your class file loads.
- **`attr_reader`, `attr_writer`, and `attr_accessor`** in Ruby's `Module` class are the original class macros.
- **Registry hashes mapping symbols to classes** (`SPECIES = { knight: Knight }`) are a classic Ruby pattern for factories, serializers, and plugin systems because classes are objects you can store and call `.new` on.

## Loot (what you learned)

- `class Knight < Monster` inherits attributes and methods from `Monster`
- `super` calls the parent class's implementation of the current method, letting subclasses customize inputs or wrap behavior
- A **class macro** (`def self.trait`) is a regular class method called inside a class definition
- `define_method(:name) { ... }` creates an instance method dynamically at load time
- Classes are first-class objects in Ruby, so a hash can map symbols to classes and call `.new` on demand
- Use inheritance for true "is-a" specializations, and composition for "has-a" relationships

## Side quests

- **Regenerating troll.** Add `Troll < Monster` with `trait :regenerating` that heals 1 hit point (up to its starting maximum) at the start of its counterattack unless it has already been defeated.
- **Bestiary in YAML.** Update `WorldBuilder.from_yaml` (Unit 15) so a monster entry can specify `species: knight` instead of spelling out every stat by hand.
- **Inspect the ancestors.** In `irb`, run `Knight.ancestors` and `Wyvern.instance_methods(false)`. See how Ruby looks up methods along the inheritance chain.
- **A macro with defaults.** Write a class macro `stats hit_points: 12, armor_class: 15, ...` on `Monster` that defines `initialize` defaults for a subclass so `Knight` and `Wyvern` don't even have to write `def initialize`!

## Next quest

The Castle Knight falls, his plate clattering across the vault floor. Ahead of you, coiled amid the dying embers, Tazm raises his massive, scarred head and looks at you with eyes like banked coals.

Look back at `Character` (Unit 9) and `Monster` (Unit 9/16): both have `hit_points`, both implement identical `take_damage` logic, and both can `attack`—yet `Character` is a `Struct` and `Monster` is a plain class, so they *cannot* share a parent class! Ruby only allows single inheritance. How do you share behavior across unrelated classes without copy-pasting? In **Unit 17**, you'll extract a **`Combatant` mixin** (`include Combatant`), explore Ruby's method lookup chain (`ancestors`), and prepare for the finale.

## Save your progress

When all specs are green, commit and tag it:

```bash
git add .
git commit -m "Add unit 16"
git tag unit-16-done
```

---

*Co-drafted with Claude, an AI assistant made by Anthropic. Edited, revised, and improved with natural, human intelligence.*
