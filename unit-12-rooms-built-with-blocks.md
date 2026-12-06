# Unit 12: Rooms Built With Blocks

*Concepts: the block initializer (`yield self if block_given?`), `&block`, `instance_eval`, `self` inside a block, `||=`, building a small language (a DSL), `raise_error` (a preview)*

## The story so far

The last goblin falls, and the tunnel is quiet again. You stand breathing, surrounded by a hundred crystal copies of a tired hero. Ahead, the tunnel opens into a cavern, and the glitter fades into dark.

Your map is growing: a gate, a courtyard, a hall, a storeroom, an armory, a tunnel. Every room is a few lines of fiddly setup in `build_world`: create it, create the next one, connect them, hang a lock on a door, hope you spelled every variable the same way twice. Adding the cavern means yet another `Room.new` and yet another `connect`.

A game designer shouldn't have to write Ruby like that. A designer should be able to *describe* a map. In this unit you'll write a tiny language for exactly that, using blocks in a whole new way.

## The quest log

By the end of this unit, these specs will pass:

- [ ] A room can be set up with a block
- [ ] A world builder creates rooms by name, connects them, and locks exits
- [ ] A typo in a room name fails loudly
- [ ] The builder's block reads like a map, with no repeated receiver
- [ ] `build_world` is rewritten with the builder, and every old spec still passes
- [ ] There's a new room: the gem cavern

## Before you start

Run `bundle exec rake`. Everything from Units 1 through 11 should be green. All new code goes in `lib/` and `spec/`.

## Part 1: A room that sets itself up

You've been calling methods *with* blocks since Unit 0: `each`, `map`, `describe`. In Unit 11, you wrote methods that call blocks with `yield`. Now try a pattern with a block at its heart that turns up all over Ruby. It's easiest to see first:

```ruby
room = Room.new("storeroom") do |r|
  r.add_item("rope")
  r.add_item("torch")
  r.lock(:down, dc: 15)
end
```

The block receives **the room being created**, and uses it to finish setting it up. Everything that belongs to the room's setup sits together in one visible chunk. That's the **block initializer** pattern, sometimes called "yield self."

### Write the spec first

Add to `spec/room_spec.rb`:

```ruby
  it "can be set up with a block" do
    room = Room.new("storeroom") do |r|
      r.add_item("rope")
      r.add_item("torch")
      r.lock(:down, dc: 15)
    end

    expect(room.items).to eq(["rope", "torch"])
    expect(room.locked?(:down)).to be(true)
  end
```

Run it. A room ignores a block it's handed, so the room comes back empty:

```
       expected: ["rope", "torch"]
            got: []
```

### The one-line change

In `lib/room.rb`, add one line at the **end** of `initialize`:

```ruby
  def initialize(name, items: [], monsters: [])
    @name = name
    @items = items
    @encounter = Encounter.new(monsters)
    @exits = {}
    @locks = {}
    yield self if block_given?
  end
```

- `yield self` passes the room that's being built to the block.
- `block_given?` asks whether a block was attached. Without it, `Room.new("courtyard")` with no block would crash with a `LocalJumpError`, and every room you've written so far would break. The block must be **optional**.

Run `bundle exec rake`. Green, and every old room still works.

### Why "at the end"?

Try moving `yield self if block_given?` to the very top of `initialize` and run the spec:

```
NoMethodError:
  undefined method '<<' for nil
```

The block called `r.add_item`, which uses `@items`, and `@items` didn't exist yet. The room hadn't finished being built. A block initializer should always yield **last**, after the object is in a good, usable state. Put the line back at the bottom.

### In the wild

You've been using this pattern since Unit 0, and every Ruby project does:

```ruby
RSpec.configure do |config|
  config.include DiceHelpers
end
```

`RSpec.configure` yields its configuration object to your block, which is how you set it up. You'll see the same shape in other places:

- `Gem::Specification.new do |spec| ... end`, which you'll write in Unit 18, builds the description of your gem
- `Rake::TestTask.new do |task| ... end` configures a task
- Libraries like OptionParser and Faraday build their objects the same way

## Part 2: A world builder

Rooms can set themselves up now, but you still wire them together by hand. Imagine instead describing a map like this:

```ruby
world = WorldBuilder.build do |w|
  w.room :attic, "attic"
  w.room :balcony, "balcony"
  w.connect :attic, :north, :balcony
end
```

Rooms get a short **key** (`:attic`) that you use to refer to them, so you don't need a variable for every room. Write the spec first. Create `spec/world_builder_spec.rb`:

```ruby
require "world_builder"

RSpec.describe WorldBuilder do
  it "builds connected rooms, and returns the first one" do
    start = WorldBuilder.build do |world|
      world.room :attic, "attic"
      world.room :balcony, "balcony"
      world.connect :attic, :north, :balcony
    end

    expect(start.name).to eq("attic")
    expect(start.go(:north).name).to eq("balcony")
  end

  it "puts items in the rooms it builds" do
    start = WorldBuilder.build do |world|
      world.room :attic, "attic", items: ["rope"]
    end

    expect(start.items).to eq(["rope"])
  end

  it "locks exits" do
    start = WorldBuilder.build do |world|
      world.room :attic, "attic"
      world.room :cellar, "cellar"
      world.connect :attic, :down, :cellar
      world.lock :attic, :down, dc: 12
    end

    expect(start.locked?(:down)).to be(true)
  end

  it "sets a room up with a block" do
    start = WorldBuilder.build do |world|
      world.room :attic, "attic" do |room|
        room.add_item("rope")
        room.add_item("key")
      end
    end

    expect(start.items).to eq(["rope", "key"])
  end

  it "complains loudly about a room it doesn't know" do
    expect do
      WorldBuilder.build do |world|
        world.room :attic, "attic"
        world.connect :attic, :north, :balcny
      end
    end.to raise_error(KeyError, /balcny/)
  end
end
```

The last example uses a matcher you haven't met, `raise_error`. Read it as "running this block should fail with a `KeyError`, and the message should mention `balcny`." (Unit 14 covers errors properly.)

```
LoadError:
  cannot load such file -- world_builder
```

Create `lib/world_builder.rb`. The class method `build` makes a builder, hands it to your block, and returns the first room you declared:

```ruby
require_relative "room"

class WorldBuilder
  def self.build
    builder = new
    yield builder
    builder.start_room
  end

  attr_reader :start_room

  def initialize
    @rooms = {}
    @start_room = nil
  end

  def room(key, name, items: [], monsters: [], &block)
    built = Room.new(name, items: items, monsters: monsters, &block)
    @rooms[key] = built
    @start_room ||= built
    built
  end

  def connect(from, direction, to)
    @rooms.fetch(from).connect(direction, @rooms.fetch(to))
  end

  def lock(key, direction, dc:)
    @rooms.fetch(key).lock(direction, dc: dc)
  end
end
```

A few things worth a slow read:

- `def self.build` is a **class method**, just like the `def self.drop` module method you wrote in Unit 10. You call it on the class: `WorldBuilder.build`. Inside it, `new` means `WorldBuilder.new`.
- `&block` captures the block attached to `room` as an object, and `Room.new(..., &block)` passes that same block along. That's how a block on `world.room` reaches the room's block initializer.
- `@start_room ||= built` means "if `@start_room` is `nil`, set it to `built`." It's shorthand for `@start_room = @start_room || built`, so only the *first* room declared becomes the start.
- Rooms live in a hash, and `fetch` raises a `KeyError` for a missing key. That's why a typo like `:balcny` gets caught right away: with `[]` it would quietly return `nil`, and the crash would come much later and make no sense.

Run `bundle exec rake`. Green.

## Part 3: A block that talks to the builder

The code works, but look at that block. Every line begins with `world.`. A map should read like a map. Rewrite the spec the way you'd *like* to write it. In `spec/world_builder_spec.rb`, change the first example so it drops the block parameter and the `world.` prefixes:

```ruby
    start = WorldBuilder.build do
      room :attic, "attic"
      room :balcony, "balcony"
      connect :attic, :north, :balcony
    end
```

```
NoMethodError:
  undefined method 'room' for an instance of RSpec::ExampleGroups::WorldBuilder
```

Of course: when Ruby sees `room :attic, "attic"` with no receiver, it calls `room` on **`self`**, and `self` inside a block is whatever `self` was where the block was *written*. In a spec, that's the example. We need to run the block with `self` set to the builder instead. Ruby has a method for exactly that, **`instance_eval`**:

```ruby
  def self.build(&block)
    builder = new
    builder.instance_eval(&block)
    builder.start_room
  end
```

`instance_eval(&block)` runs the block as though it were written *inside* the builder, so `room` means `builder.room`. Run `bundle exec rake`. The first example passes. Now update the other examples in the file the same way: drop the `|world|` parameter and the `world.` prefixes. (In the "sets a room up with a block" example, keep the inner `|room|` parameter, because *that* block is a block initializer and still receives the room.)

```ruby
  it "sets a room up with a block" do
    start = WorldBuilder.build do
      room :attic, "attic" do |r|
        r.add_item("rope")
        r.add_item("key")
      end
    end

    expect(start.items).to eq(["rope", "key"])
  end
```

(We renamed the inner parameter to `r` so it doesn't look like the builder's `room` method.) Green.

You've just built a **domain-specific language**, or DSL: a tiny language for one job, made from nothing but methods, blocks, and `self`. There's no magic. This is exactly how a Rails `routes.rb` file works, how Bundler reads your `Gemfile`, and how `describe` and `it` can be called without a receiver in your specs.

### A gotcha

`instance_eval` changes `self`, which has a side effect. Inside the block you can still read **local variables** from around it. But you can't call the *spec's* own methods (`let` values, helpers like `loaded_dice`), because `self` is now the builder, not the example. If you need one, copy it into a local variable before the block:

```ruby
rolls = loaded_dice(20)
WorldBuilder.build do
  # rolls works here, but loaded_dice(20) wouldn't
end
```

## Part 4: Rewrite the world

Here's the payoff. You have specs for the world (`world_spec.rb`) and for the whole game (`walkthrough_spec.rb`), and they don't care *how* the world is built. So the rewrite is safe. First, add one new spec to `spec/world_spec.rb`, for the cavern beneath the tunnel:

```ruby
  it "has a gem cavern deep beneath the crystal tunnel" do
    tunnel = build_world.go(:north).go(:east).go(:down)
    cavern = tunnel.go(:down)

    expect(cavern.name).to eq("gem cavern")
    expect(cavern.go(:up)).to be(tunnel)
  end
```

(`Room#go` doesn't know about locks. The game enforces those, so a spec can walk straight through.) It fails, because there's no cavern yet. Now replace `lib/world.rb`:

```ruby
require_relative "monster"
require_relative "world_builder"

def build_world
  WorldBuilder.build do
    room :gate, "castle gate"
    room :courtyard, "courtyard"
    room :hall, "great hall"
    room :storeroom, "storeroom", items: ["rope", "torch", "key"]
    room :armory, "armory", items: ["leather armor", "wooden shield"]
    room :tunnel, "crystal tunnel", monsters: [
      Monster.new(name: "goblin", hit_points: 7, armor_class: 12,
                  attack_bonus: 4, damage: 3, speed: 12),
      Monster.new(name: "giant rat", hit_points: 3, armor_class: 10,
                  attack_bonus: 2, damage: 2, speed: 14)
    ]
    room :cavern, "gem cavern"

    connect :gate, :north, :courtyard
    connect :courtyard, :north, :hall
    connect :courtyard, :east, :storeroom
    connect :hall, :west, :armory
    connect :storeroom, :down, :tunnel
    connect :tunnel, :down, :cavern

    lock :storeroom, :down, dc: 15
  end
end
```

Read that aloud. It's a map. A designer who has never seen Ruby could add a room, move a door, or change a lock's difficulty. Run `bundle exec rake`. Everything is green: the old world specs, the walkthrough that picks the lock and fights the monsters, and the new cavern. **That's refactoring under green specs**, which is the whole point of everything you've been building.

## Run the game

```bash
ruby bin/adventure
```

```
> go north
> go east
> pick down
You roll 15 +2 = 17 against 15. Click! The lock gives way.
> go down
You stand in the Crystal Tunnel. Exits: up, down.
A goblin and a giant rat lurk here.
```

Beat the monsters (or sneak past them), and `go down` once more:

```
> go down
You stand in the Gem Cavern. Exit: up.
```

An empty room beyond a fight. The cavern is waiting for you to fill it.

## Final code

`lib/world_builder.rb`:

```ruby
require_relative "room"

# A tiny language for describing a map.
#
# @example
#   start = WorldBuilder.build do
#     room :attic, "attic"
#     room :balcony, "balcony", items: ["rope"]
#     connect :attic, :north, :balcony
#     lock :attic, :north, dc: 12
#   end
class WorldBuilder
  # Runs the block with `self` set to a new builder.
  #
  # @return [Room] the first room declared
  def self.build(&block)
    builder = new
    builder.instance_eval(&block)
    builder.start_room
  end

  # @return [Room, nil] the first room declared
  attr_reader :start_room

  def initialize
    @rooms = {}
    @start_room = nil
  end

  # Declares a room, and gives it a key to refer to it by.
  #
  # @param key [Symbol]
  # @param name [String]
  # @yieldparam room [Room] lets the block finish setting the room up
  def room(key, name, items: [], monsters: [], &block)
    built = Room.new(name, items: items, monsters: monsters, &block)
    @rooms[key] = built
    @start_room ||= built
    built
  end

  # Joins two rooms, in both directions.
  #
  # @raise [KeyError] if either key hasn't been declared
  def connect(from, direction, to)
    @rooms.fetch(from).connect(direction, @rooms.fetch(to))
  end

  # Locks one exit of a room.
  def lock(key, direction, dc:)
    @rooms.fetch(key).lock(direction, dc: dc)
  end
end
```

## In the wild

- **Your `Gemfile` is a DSL.** The lines `source "https://rubygems.org"` and `gem "rspec"` are method calls, and Bundler runs the file with `self` set to its own object, which is `instance_eval` doing its job. You wrote one in Unit 0 without knowing it.
- **`routes.rb` in Rails** looks like `Rails.application.routes.draw do ... resources :users ... end`, and it works the same way.
- **RSpec's own `describe` and `it`** are methods that run a block with a different `self`. In Unit 16, you'll write a miniature version to see how.
- **Block initializers** are the quiet workhorse: `RSpec.configure`, `Gem::Specification.new`, `Rake::TestTask.new`, and many more.

## Loot (what you learned)

- A block initializer: `yield self if block_given?` at the **end** of `initialize` lets a caller finish setting an object up
- A block must be optional: check `block_given?` or you'll break every caller that doesn't use one
- `&block` captures a block as an object, and `&block` on a call passes it along
- `self` inside a block is the `self` where the block was written
- `instance_eval(&block)` runs a block with `self` set to another object, so bare method calls go to it
- A small language of methods and blocks is called a DSL
- `||=` assigns only if the variable is `nil`
- `fetch` on a hash of rooms turns typos into loud, early errors
- A rewrite under green specs is safe: the specs don't care how the world gets built
- `raise_error(KeyError, /text/)` checks that a block fails with a given error (more in Unit 14)

## Side quests

- **A friendlier DSL.** Add `item "rope"` and `monster goblin` helpers inside a room's block, so you can write `room :storeroom, "storeroom" do item "rope"; item "torch" end`. What changes if the room's block should *also* use `instance_eval`?
- **No duplicates.** Make `room` raise an error if the same key is declared twice. Write the spec first. Which error class fits?
- **A named start.** Add `start :courtyard` to choose a starting room explicitly, instead of using the first one declared.
- **Show the map.** Add a `describe` method to `WorldBuilder` that returns a list of every room and its exits. Hint: you'll need a way to walk a hash of rooms.
- **Who is `self`?** Put `puts self.inspect` inside a `WorldBuilder.build do ... end` block, and again in the block of `Room.new("x") { |r| puts self.inspect }`. Why are they different?
- **A world-builder for monsters.** Build a `Bestiary` that works the same way, so `Monster.new(name: "goblin", ...)` becomes `monster :goblin, hit_points: 7, ...` in one place. (You'll build something like this with macros in Unit 16.)

## Next quest

You step down into the cavern, and the dark closes over you like water. Your lantern, which has served you all the way down, flickers in the thick air, and the gems in the walls refuse to catch its light. You can feel a slow heat rolling up from somewhere below. Somewhere down there is a cage, and the fire the royals have been feeding on.

You can't cross a dark cavern without light, and light is a thing that has to be turned on and, no matter what goes wrong, turned back off. In **Unit 13**, you'll light the **torch**: you'll learn how to wrap a piece of code in "before" and "after" steps that *always* run, even when something goes wrong.

## Save your progress

When all specs are green, commit and tag it:

```bash
git add .
git commit -m "Add unit 12"
git tag unit-12-done
```

---

*Co-drafted with Claude, an AI assistant made by Anthropic. Edited, revised, and improved with natural, human intelligence.*
