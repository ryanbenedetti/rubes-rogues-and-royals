# Unit 16: The Bestiary

*Concepts: inheritance, `super` (and its three forms), overriding, relying on readers instead of instance variables, classes are objects, class-level macros, `define_method`, class-level instance variables, a miniature `describe`/`it`*

## The story so far

You tuck the writ into your pack and stand. The heat is stronger now. It's coming from an archway at the far end of the cavern, where the crystal runs hot orange, and from somewhere beyond it, you can hear something enormous breathing. Slow. Patient. Not angry.

You're not alone in the cavern, either. Things hang from the ceiling here, and they don't move like goblins. Something big sits in the passage beyond. The creatures of this castle are no longer just numbers on a stat line. Each *kind* has its own habits: bats that drink what they bite, brutes that get worse when they're hurt.

Right now your game has one `Monster` class, and every monster is the same shape with different numbers. It's time to give the castle a **bestiary**.

## The quest log

By the end of this unit, these specs will pass:

- [ ] A goblin is a monster with goblin stats
- [ ] A cave bat heals by the damage it deals
- [ ] An ogre hits harder once it's badly hurt
- [ ] Declaring a new kind of monster takes one line
- [ ] Kinds register themselves, and `Monster.spawn` makes a fresh one by name
- [ ] The world file names *kinds* of monster, and the bestiary says what they are

## Before you start

Run `bundle exec rake`. Everything from Units 1 through 15 should be green. All new code goes in `lib/` and `spec/`.

## Part 1: A goblin is a monster

You've been writing `Monster.new(name: "goblin", hit_points: 7, ...)` every time you need a goblin. That works, but a goblin isn't just a monster with certain numbers. It's a *kind* of monster. In object-oriented terms, a goblin **is a** monster. That relationship is called **inheritance**: a new class (the **subclass**) starts with everything an existing class (the **superclass**) has, and adds or changes what it needs.

### Write the spec first

Create `spec/bestiary_spec.rb`:

```ruby
require "bestiary"

RSpec.describe Goblin do
  let(:goblin) { Goblin.new }

  it "is a monster" do
    expect(goblin).to be_a(Monster)
    expect(Goblin.superclass).to be(Monster)
  end

  it "comes with goblin stats" do
    expect(goblin.name).to eq("goblin")
    expect(goblin.hit_points).to eq(7)
    expect(goblin.armor_class).to eq(12)
    expect(goblin.attack_bonus).to eq(4)
    expect(goblin.damage).to eq(3)
    expect(goblin.speed).to eq(12)
  end

  it "does everything a monster does" do
    goblin.take_damage(4)
    expect(goblin.hit_points).to eq(3)

    goblin.take_damage(10)
    expect(goblin).to be_defeated
  end
end
```

```
LoadError:
  cannot load such file -- bestiary
```

Create `lib/bestiary.rb`. A subclass is declared with `<`:

```ruby
require_relative "monster"

class Goblin < Monster
end
```

```
ArgumentError:
  missing keywords: :name, :hit_points, :armor_class, :attack_bonus, :damage
```

A `Goblin` inherits `Monster`'s `initialize`, which wants all the stats. The third spec (taking damage) will already work once the goblin exists, and that's the point: **a subclass inherits all the superclass's behavior**. But we want a goblin to know its *own* stats. Give it its own `initialize`, and call **`super`** to hand the real work up to `Monster`:

```ruby
class Goblin < Monster
  def initialize
    super(name: "goblin", hit_points: 7, armor_class: 12,
          attack_bonus: 4, damage: 3, speed: 12)
  end
end
```

`super` means "call the method with this same name in the superclass." Run `bundle exec rake`. Green.

You can ask Ruby about the family tree:

```ruby
Goblin.superclass              # => Monster
Goblin.ancestors               # => [Goblin, Monster, Object, Kernel, BasicObject]
Goblin.new.is_a?(Monster)      # => true
Goblin.new.instance_of?(Monster)  # => false
```

`is_a?` is true for the class *and* all its ancestors. `instance_of?` is true only for the exact class.

## Part 2: A bat that drinks

Inheritance gets interesting when a subclass **changes** what it inherits. A cave bat should heal itself by the damage it deals. Before that, monsters need to be able to heal. Add specs to `spec/monster_spec.rb`:

```ruby
  it "heals, but never beyond its starting hit points" do
    goblin.take_damage(5)
    goblin.heal(2)

    expect(goblin.hit_points).to eq(4)

    goblin.heal(100)

    expect(goblin.hit_points).to eq(7)
  end
```

```
NoMethodError:
  undefined method 'heal' for an instance of Monster
```

In `lib/monster.rb`, remember the starting hit points, expose them, and add the method:

```ruby
  attr_reader :name, :hit_points, :max_hit_points, :armor_class, :attack_bonus, :damage, :speed

  def initialize(name:, hit_points:, armor_class:, attack_bonus:, damage:, speed: 10)
    @name = name
    @hit_points = hit_points
    @max_hit_points = hit_points
    # ...
  end

  def heal(amount)
    @hit_points = [@hit_points + amount, max_hit_points].min
  end
```

Green. Now the bat. Add to `spec/bestiary_spec.rb`:

```ruby
RSpec.describe CaveBat do
  let(:bat) { CaveBat.new }
  let(:wren) { Character.new(name: "Wren", abilities: { dexterity: 14 }) }

  before { bat.take_damage(3) }

  it "heals by the damage it deals" do
    result = bat.attack(wren, roller: loaded_dice(15))

    expect(result.damage).to eq(2)
    expect(wren.hit_points).to eq(8)
    expect(bat.hit_points).to eq(3)
  end

  it "doesn't heal when it misses" do
    bat.attack(wren, roller: loaded_dice(2))

    expect(bat.hit_points).to eq(1)
  end

  it "can't heal beyond its starting hit points" do
    healthy = CaveBat.new

    healthy.attack(wren, roller: loaded_dice(15))

    expect(healthy.hit_points).to eq(4)
  end
end
```

(Add `require "character"` to the top of the file.) A bat has 4 hit points and does 2 damage, and `before` has already hurt this one for 3. A roll of 15 hits Wren, and a 2 misses.

```
NameError:
  uninitialized constant CaveBat
```

Define the bat like the goblin, and then **override** `attack`. Overriding means defining a method with the same name as one in the superclass, so that the subclass's version is used. The trick is to call `super` to get the original behavior, and then add to it:

```ruby
class CaveBat < Monster
  def initialize
    super(name: "cave bat", hit_points: 4, armor_class: 13,
          attack_bonus: 3, damage: 2, speed: 16)
  end

  def attack(target, roller: method(:roll_die))
    result = super
    heal(result.damage)
    result
  end
end
```

`super` can be called **anywhere** in a method, not just at the top, and it's used here in the middle: do the normal attack, then heal. And there are three forms:

- `super` (bare) passes along **the same arguments** this method received. Here, `target` and `roller`.
- `super(a, b)` passes exactly the arguments you give.
- `super()` passes **none**.

Run `bundle exec rake`. Green.

## Part 3: An ogre that gets angry

An ogre hits harder once it's badly hurt: when it's down to half its hit points or fewer, its damage goes up by 2. The natural way is to override `damage`. Add to `spec/bestiary_spec.rb`:

```ruby
RSpec.describe Ogre do
  let(:ogre) { Ogre.new }
  let(:wren) { Character.new(name: "Wren", abilities: { dexterity: 14 }, hit_points: 20) }

  it "hits for 5 when it's healthy" do
    expect(ogre.damage).to eq(5)
    expect(ogre).not_to be_enraged
  end

  it "is enraged at half its hit points or fewer, and hits harder" do
    ogre.take_damage(10)

    expect(ogre).to be_enraged
    expect(ogre.damage).to eq(7)
  end

  it "hits harder in a real attack once it's enraged" do
    ogre.take_damage(10)

    result = ogre.attack(wren, roller: loaded_dice(15))

    expect(result.damage).to eq(7)
    expect(wren.hit_points).to eq(13)
  end
end
```

```
NameError:
  uninitialized constant Ogre
```

```ruby
class Ogre < Monster
  def initialize
    super(name: "ogre", hit_points: 20, armor_class: 11,
          attack_bonus: 5, damage: 5, speed: 8)
  end

  def damage
    enraged? ? super + 2 : super
  end

  def enraged?
    hit_points * 2 <= max_hit_points
  end
end
```

(`super + 2` calls `Monster#damage` and adds 2. A bare `super` in a method with no arguments just calls the superclass's version.) Run `bundle exec rake`:

```
  hits for 5 when it's healthy
  is enraged at half its hit points or fewer, and hits harder
  hits harder in a real attack once it's enraged (FAILED - 1)

       expected: 7
            got: 5
```

Interesting. The ogre *says* its damage is 7, but when it actually attacks, the damage is 5. Look at `Monster#attack`:

```ruby
  def attack(target, roller: method(:roll_die))
    make_attack(attack_bonus: @attack_bonus, damage: @damage, target: target, roller: roller)
  end
```

It reads the instance variable `@damage` directly, which never goes through the ogre's overridden `damage` method. **An override only takes effect when something calls the method.** The fix is to rely on the readers, which a subclass can change, instead of the instance variables:

```ruby
  def attack(target, roller: method(:roll_die))
    make_attack(attack_bonus: attack_bonus, damage: damage, target: target, roller: roller)
  end
```

Run `bundle exec rake`. Green. This is a real design rule: **inside a class, prefer calling your own readers over reading `@variables`**, so that subclasses (and later you) can change how a value is worked out.

## Part 4: A macro

Look at what you've written:

```ruby
class Goblin < Monster
  def initialize
    super(name: "goblin", hit_points: 7, armor_class: 12, attack_bonus: 4, damage: 3, speed: 12)
  end
end

class CaveBat < Monster
  def initialize
    super(name: "cave bat", hit_points: 4, armor_class: 13, attack_bonus: 3, damage: 2, speed: 16)
  end
  # ...
end

class Ogre < Monster
  def initialize
    super(name: "ogre", hit_points: 20, armor_class: 11, attack_bonus: 5, damage: 5, speed: 8)
  end
  # ...
end
```

Three nearly identical `initialize` methods. The *interesting* part of each is the numbers, and the rest is noise. What we'd like to write is:

```ruby
class Goblin < Monster
  kind "goblin", hit_points: 7, armor_class: 12, attack_bonus: 4, damage: 3, speed: 12
end
```

That looks like a built-in declaration, like `attr_reader :name`. But there's no magic in `attr_reader`, and there's none here. It's just a method that's called while the class is being defined, and it's called a **macro**. To write one, you need to understand three things about Ruby.

### 1. Classes are objects

Every class is an object, created from the class `Class`. Try it:

```ruby
Goblin.class      # => Class
Goblin.object_id  # => some number, because it's an object like any other
```

And since a class is an object, it can have **methods of its own**. You've written some already: `def self.drop` in `Loot`, and `def self.build` in `WorldBuilder`. Those are methods you call *on the class*.

### 2. A class body is executable code

The body of a class isn't a list of declarations. It's code, and it runs as Ruby reads it. Try this:

```ruby
class Demo
  puts "I'm running inside the class body"
  puts "and self here is #{self}"
end
```

```
I'm running inside the class body
and self here is Demo
```

### 3. `self` in a class body is the class

Look at that last line. Inside a class body, `self` is **the class itself**. So if the class has a method of its own, you can call it right there, with no receiver, just like `attr_reader :name`:

```ruby
class Demo
  def self.shout(text)
    puts text.upcase
  end

  shout "hello"       # runs as the class is defined
end
```

That's the whole trick. `attr_reader`, `has_many` in Rails, and `describe` in RSpec are all methods called from inside a class body.

### Write the macro

A macro for `kind` has two jobs: write an `initialize` for the subclass that calls `super` with the right stats, and (soon) register the kind by name. The first job needs a new tool: **`define_method`**, which defines an instance method at runtime, using a block as its body. In `lib/monster.rb`:

```ruby
class Monster
  def self.kind(label, **stats)
    define_method(:initialize) do
      super(name: label, **stats)
    end
  end

  # ...
end
```

When `kind "goblin", hit_points: 7, ...` runs inside `class Goblin`, `self` is `Goblin`, so `define_method` adds an `initialize` to Goblin. The block (a closure, like the lambda in Unit 8) remembers `label` and `stats`, and passes them to `Monster#initialize` with `super`. One gotcha: inside `define_method`, a bare `super` isn't allowed, so you must pass the arguments explicitly, as above.

Now rewrite the classes in `lib/bestiary.rb`:

```ruby
require_relative "monster"

class Goblin < Monster
  kind "goblin", hit_points: 7, armor_class: 12, attack_bonus: 4, damage: 3, speed: 12
end

class GiantRat < Monster
  kind "giant rat", hit_points: 3, armor_class: 10, attack_bonus: 2, damage: 2, speed: 14
end

class CaveBat < Monster
  kind "cave bat", hit_points: 4, armor_class: 13, attack_bonus: 3, damage: 2, speed: 16

  def attack(target, roller: method(:roll_die))
    result = super
    heal(result.damage)
    result
  end
end

class Ogre < Monster
  kind "ogre", hit_points: 20, armor_class: 11, attack_bonus: 5, damage: 5, speed: 8

  def damage
    enraged? ? super + 2 : super
  end

  def enraged?
    hit_points * 2 <= max_hit_points
  end
end
```

Run `bundle exec rake`. **Every spec you wrote in Parts 1 through 3 still passes.** You changed how the classes are built, and not what they do. The stat line is now the first thing you see in each class, and a new monster is a one-line change.

## Part 5: The bestiary

The `kind` macro already knows each monster's label. It can also **register** the class under that name, so the game can ask for "a goblin" by name. Write the spec first:

```ruby
RSpec.describe Monster do
  describe ".kinds" do
    it "knows every kind of monster by name" do
      expect(Monster.kinds.keys).to contain_exactly("goblin", "giant rat", "cave bat", "ogre")
    end
  end

  describe ".spawn" do
    it "makes a fresh monster of the named kind" do
      first = Monster.spawn("goblin")
      second = Monster.spawn("goblin")

      expect(first).to be_a(Goblin)
      expect(first).not_to be(second)
    end

    it "complains about a kind it doesn't know" do
      expect { Monster.spawn("unicorn") }.to raise_error(UnknownMonsterError, /unicorn/)
    end
  end
end
```

```
NoMethodError:
  undefined method 'kinds' for class Monster
```

First, the error, in the family from Unit 14. Add a spec to `spec/errors_spec.rb`:

```ruby
RSpec.describe UnknownMonsterError do
  it "is a kind of GameError, and names the monster" do
    error = UnknownMonsterError.new("unicorn")

    expect(error).to be_a(GameError)
    expect(error.message).to eq("There is no monster called unicorn.")
  end
end
```

```ruby
# Raised when something asks for a kind of monster that isn't in the bestiary.
class UnknownMonsterError < GameError
  def initialize(name)
    super("There is no monster called #{name}.")
  end
end
```

Now the registry. It's a hash that belongs to the `Monster` class itself, kept in a **class-level instance variable**: an `@variable` set in the class body, where `self` is the class, so the variable belongs to the class object. Update `lib/monster.rb` (and add `require_relative "errors"` at the top):

```ruby
class Monster
  @kinds = {}

  def self.kinds
    @kinds
  end

  def self.kind(label, **stats)
    Monster.kinds[label] = self
    define_method(:initialize) do
      super(name: label, **stats)
    end
  end

  def self.spawn(label)
    kinds.fetch(label) { raise UnknownMonsterError, label }.new
  end

  # ...
end
```

Note `Monster.kinds[label] = self` in `kind`: when this runs, `self` is the subclass (`Goblin`), and we want to store it in *Monster's* registry. Writing `Monster.kinds` is explicit about that. (Ruby also has `@@class_variables`, which are shared between a class and all its subclasses. They have surprising behavior, and most Rubyists avoid them. A class-level `@variable` is the safer tool.)

Run `bundle exec rake`. Green. Now let the world use it.

### The world file names kinds

Until now, `data/world.yml` carried the stats of every monster, repeated whenever a room used one. Stats are a property of the **kind**, so they belong in the bestiary, not the map. Delete the whole `monsters:` section from `data/world.yml`. The rooms still say which kinds live in them (`monsters: [goblin, giant rat]`). Then update `load_world` in `lib/world.rb`: require the bestiary, drop the `stats` line, and spawn monsters by kind:

```ruby
require_relative "bestiary"

def load_world(path)
  data = DataFiles.read_yaml(path, "world file", symbolize_names: true)

  WorldBuilder.build do
    data.fetch(:rooms).each do |key, attrs|
      monsters = attrs.fetch(:monsters, []).map { |kind| Monster.spawn(kind) }
      # ...
```

Run `bundle exec rake`. Everything is still green, including every walkthrough, because `Monster.spawn("goblin")` produces exactly the goblin the old stats did. Now add the new creatures to `data/world.yml`: a bat in the cavern, and a new room beyond it with an ogre:

```yaml
  cavern:
    name: gem cavern
    dark: true
    monsters: [cave bat]
  archway:
    name: scorched archway
    monsters: [ogre]
```

```yaml
  - [cavern, down, archway]
```

Run `bundle exec rake`. Green. A designer can now add a goblin to any room by writing its name.

## Part 6: How RSpec's `describe` and `it` work

You've been writing `describe` and `it` since Unit 0, and in Unit 12 you saw how a block can change `self`. You now know enough to see how a test framework works. Put the game down for a minute and make a scratch file, `scratch/mini_spec.rb`:

```ruby
class MiniSpec
  def self.examples
    @examples ||= {}
  end

  def self.it(description, &block)
    examples[description] = block
  end

  def self.run
    examples.each do |description, block|
      new.instance_eval(&block)
      puts "ok      #{description}"
    rescue StandardError => error
      puts "FAILED  #{description} (#{error.message})"
    end
  end

  def expect_equal(actual, expected)
    raise "expected #{expected.inspect}, got #{actual.inspect}" unless actual == expected
  end
end

class MathSpec < MiniSpec
  it "adds" do
    expect_equal 1 + 1, 2
  end

  it "multiplies, badly" do
    expect_equal 2 * 2, 5
  end
end

MathSpec.run
```

```bash
ruby scratch/mini_spec.rb
```

```
ok      adds
FAILED  multiplies, badly (expected 5, got 4)
```

Twenty lines, and it works like a real test framework. How?

- `it` is a **macro**: a class method called from inside the class body. It doesn't run the test. It just stores the block, with its description, in a hash.
- That hash is a class-level instance variable (`@examples`), so each subclass keeps its own list.
- `run` goes through the stored blocks, makes a **fresh object** for each, and runs the block with `instance_eval`, so `self` inside the block is that object, and `expect_equal` is available as a bare method call.
- A failure is just an exception, and `rescue` turns it into a report.

RSpec does the same things at a much larger scale: `describe` creates a class, `it` is a macro that stores blocks, `let` uses `define_method`, and `expect` is mixed into each example. There's no magic. It's the same Ruby you've been writing.

## Run the game

```bash
ruby bin/adventure
```

Find the cave bat in the cavern, search by torchlight, and try your luck.

```
> search
You stand in the Gem Cavern. Exits: up, down.
A cave bat lurks here.
> attack
Wren rolls 12 and hits for 4.
The cave bat is defeated!
It drops a glass bead (worth 5).
```

And beyond it, the scorched archway, where something very large is waiting. Leather armor from the armory is strongly recommended.

## Final code

`lib/monster.rb`:

```ruby
require_relative "combat"
require_relative "errors"

# Something the hero can fight. Subclasses declare their kind with the `kind` macro.
class Monster
  @kinds = {}

  # @return [Hash{String => Class}] every kind of monster, by name
  def self.kinds
    @kinds
  end

  # Declares a kind of monster: registers it by name, and gives it its starting stats.
  #
  # @example
  #   class Goblin < Monster
  #     kind "goblin", hit_points: 7, armor_class: 12, attack_bonus: 4, damage: 3
  #   end
  def self.kind(label, **stats)
    Monster.kinds[label] = self
    define_method(:initialize) do
      super(name: label, **stats)
    end
  end

  # @return [Monster] a brand-new monster of the named kind
  # @raise [UnknownMonsterError] if there is no such kind
  def self.spawn(label)
    kinds.fetch(label) { raise UnknownMonsterError, label }.new
  end

  attr_reader :name, :hit_points, :max_hit_points, :armor_class, :attack_bonus, :damage, :speed

  def initialize(name:, hit_points:, armor_class:, attack_bonus:, damage:, speed: 10)
    @name = name
    @hit_points = hit_points
    @max_hit_points = hit_points
    @armor_class = armor_class
    @attack_bonus = attack_bonus
    @damage = damage
    @speed = speed
  end

  def take_damage(amount)
    @hit_points = [@hit_points - amount, 0].max
  end

  def heal(amount)
    @hit_points = [@hit_points + amount, max_hit_points].min
  end

  def defeated?
    @hit_points.zero?
  end

  # @return [AttackResult]
  def attack(target, roller: method(:roll_die))
    make_attack(attack_bonus: attack_bonus, damage: damage, target: target, roller: roller)
  end
end
```

`lib/bestiary.rb` is shown in Part 4.

## In the wild

- **`attr_reader` and friends are macros.** So are `include` and `private`. They're methods on `Module`, called from inside a class body.
- **Rails models are full of macros:** `has_many :reviews`, `belongs_to :team`, `validates :name, presence: true`. Each one is a class-level method that uses `define_method` and the registry idea to add behavior to the class.
- **RSpec's `describe`, `it`, `let`, and `before`** are all class-level macros, as you just saw.
- **Gems with plugin systems** often keep a registry of the classes that call their macro, exactly like `Monster.kinds`. Ruby even has an `inherited` hook that runs whenever a class is subclassed, which is how some libraries register things without a macro at all.
- **Deep inheritance trees are a smell.** A good rule: use inheritance for true "is-a" relationships, keep the tree shallow, and reach for something else (modules, which come next) when a class would need *two* parents.

## Loot (what you learned)

- A subclass (`class Goblin < Monster`) inherits all of its superclass's behavior
- `super` calls the same-named method in the superclass: bare (same arguments), `super(a, b)` (these arguments), or `super()` (none)
- You can call `super` anywhere in a method, which lets a subclass do something before, after, or around the original
- An override only takes effect when something *calls* the method, so inside a class, prefer your own readers over `@variables`
- `is_a?` includes ancestors, and `instance_of?` doesn't
- Classes are objects, and they can have methods of their own (`def self.name`)
- A class body is executable code, and inside it `self` is the class
- A macro is just a class method called from a class body (`attr_reader`, `has_many`, `it`)
- `define_method` defines an instance method at runtime from a block, and it needs an explicit `super(...)`
- A class-level `@variable` belongs to the class itself, which makes it a good home for a registry
- Prefer class-level `@variables` over `@@class_variables`
- A test framework is just macros, blocks, and `instance_eval`

## Side quests

- **A slime that splits.** Make a `Slime` that, when it takes damage and survives, spawns a smaller slime into the encounter. Where does the new slime go, and what does the slime need to know about its surroundings? (This one is a design puzzle.)
- **Register without a macro.** Use Ruby's `inherited` hook (`def self.inherited(subclass)` in `Monster`) to record every subclass automatically. What name would you register it under?
- **See the chain.** Call `Ogre.instance_method(:damage).owner` and `Ogre.instance_method(:take_damage).owner`. Why do they give different answers? Try `super_method` on a method object.
- **A macro of your own.** Write a `stat :speed, 12` macro that defines a method returning a fixed value (`define_method(name) { value }`), and use it in a small class.
- **Class variables.** Replace `@kinds` with `@@kinds` and add a second base class with its own registry. What goes wrong? (Hint: subclasses and a shared `@@variable`.)
- **Shallow is good.** Write down what `Goblin` and `Ogre` share and what they don't. Is a deeper hierarchy (say, `Humanoid < Monster`) worth it?
- **Extend MiniSpec.** Add a `before` macro, and a `let` macro that uses `define_method`. How close does it come to RSpec?

## Next quest

The bat drops, and the cavern is quiet again. In the silence, you notice something you'd missed. Your `Monster` class has a `take_damage` method. So does your `Character`. Monsters can be defeated. Characters can be knocked out. Both of them make attacks, and both of them can be hit. Same behavior, two different classes, and no way to share it, because a `Character` is a `Struct` and a class only gets one parent.

Inheritance isn't the only way to share code. In **Unit 17**, you'll meet the other one: **mixins**, and you'll finally clean up that duplication.

## Save your progress

When all specs are green, commit and tag it:

```bash
git add .
git commit -m "Add unit 16"
git tag unit-16-done
```

---

*Co-drafted with Claude, an AI assistant made by Anthropic. Edited, revised, and improved with natural, human intelligence.*
