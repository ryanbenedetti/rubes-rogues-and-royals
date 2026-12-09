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
      room :attic, "attic" do |room|
        room.add_item("rope")
        room.add_item("key")
      end
    end

    expect(start.items).to eq(["rope", "key"])
  end
```

Run `bundle exec rake`. All five examples pass.

### A warning about `instance_eval`

`instance_eval` changes what `self` means inside the block, which is why `room` reaches the builder. That comes with a catch: **inside the block, `self` is no longer the object where you wrote it.** If you wrote this inside a class that has a helper method `default_monsters`, calling `default_monsters` inside `WorldBuilder.build do ... end` would look for it on the builder, not on your class, and fail. Local variables (`goblin = Monster.new(...)`) still work fine, because closures capture local variables, not `self`.

That's the tradeoff between the two styles you just wrote:

- **`yield builder`** (`do |world| world.room ... end`): `self` doesn't change, nothing is surprising, and you write `world.` on each line.
- **`instance_eval`** (`do room ... end`): reads like its own tiny language, and `self` inside the block is the builder.

Notice we used `yield self` for `Room.new` (where there are only two or three lines) and `instance_eval` for `WorldBuilder.build` (where a map might have dozens). Use each where it earns its keep.

## Part 4: Rebuild the world

Now put the new language to work. Add a spec for the new room to `spec/world_spec.rb`:

```ruby
  it "leads from the crystal tunnel east into the gem cavern" do
    tunnel = build_world.go(:north).go(:east).go(:down)
    cavern = tunnel.go(:east)

    expect(cavern.name).to eq("gem cavern")
  end
```

```
NoMethodError:
  undefined method 'name' for nil
```

Rewrite `lib/world.rb` with `WorldBuilder.build`:

```ruby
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
    room :cavern, "gem cavern"

    connect :gate, :north, :courtyard
    connect :courtyard, :north, :hall
    connect :hall, :west, :armory
    connect :courtyard, :east, :storeroom
    connect :storeroom, :down, :tunnel
    connect :tunnel, :east, :cavern

    lock :storeroom, :down, dc: 15
  end
end
```

Run `bundle exec rake`. Every spec in the project—including every old world spec and every walkthrough—is green. Look at `lib/world.rb`: you can see the whole map at a glance, and adding a room is two lines.

## Run the game

```bash
ruby bin/adventure
```

```
> go north
You stand in the Courtyard. Exits: south, north, east.
> go east
You stand in the Storeroom. Exits: west, down.
You see: rope, torch, key.
> pick down
You roll 16 +2 = 18 against 15. Click! The lock gives way.
> go down
You stand in the Crystal Tunnel. Exits: up, east.
A goblin and a giant rat lurk here.
> go east
You stand in the Gem Cavern. Exit: west.
```

## Final code

`lib/world_builder.rb`:

```ruby
require_relative "room"

# Builds a connected map of rooms from a declarative description.
class WorldBuilder
  # Runs the block against a fresh builder and returns the first room declared.
  #
  # @return [Room, nil]
  def self.build(&block)
    builder = new
    builder.instance_eval(&block)
    builder.start_room
  end

  attr_reader :start_room

  def initialize
    @rooms = {}
    @start_room = nil
  end

  # Declares a room under a short key. Any block is passed to Room.new.
  def room(key, name, items: [], monsters: [], &block)
    built = Room.new(name, items: items, monsters: monsters, &block)
    @rooms[key] = built
    @start_room ||= built
    built
  end

  # Connects two declared rooms, in both directions.
  def connect(from, direction, to)
    @rooms.fetch(from).connect(direction, @rooms.fetch(to))
  end

  # Locks an exit on a declared room.
  def lock(key, direction, dc:)
    @rooms.fetch(key).lock(direction, dc: dc)
  end
end
```

`lib/room.rb` is unchanged from Unit 11 except for `yield self if block_given?` at the end of `initialize`.

## In the wild

- A small language built inside Ruby for a specific job has a name: a **DSL** (domain-specific language). Ruby is famous for them, because blocks, optional parentheses, and symbols make Ruby code read like prose.
- **You have been writing in two DSLs since Unit 0.** RSpec (`describe`, `it`, `expect`) and Bundler's `Gemfile` (`source`, `gem`) are both Ruby DSLs built with the exact tools in this unit: blocks, `instance_eval`, and methods that record declarations.
- **Sinatra** (`get "/hello" do ... end`), **Rake** (`task :default => :spec`), and Rails' **`routes.rb`** (`resources :rooms`) all work the same way. Once you see `instance_eval` and `yield self`, the "magic" in every Ruby framework turns into ordinary methods.

## Loot (what you learned)

- The **block initializer** (`yield self if block_given?`) lets callers configure a new object in a block
- Always yield *last* in `initialize`, after the object is completely built
- `block_given?` keeps the block optional
- `&block` captures a block as an object so you can forward it to another method
- `instance_eval(&block)` runs a block with `self` set to the receiver, so method calls inside it go to that object
- `yield self` leaves `self` alone; `instance_eval` changes `self` to make a DSL read cleanly
- `@start_room ||= built` assigns only if the variable is currently `nil` (or `false`)
- Using `fetch` on a builder's lookup hash turns a typo in a room name into a clear error at build time

## Side quests

- **Duplicate keys.** Right now, declaring `:attic` twice silently overwrites the first room. Make `room` raise an `ArgumentError` if the key has already been used. Write the spec first.
- **Empty world.** What does `WorldBuilder.build { }` return? Write a spec for it. Is `nil` what you want, or should an empty world fail?
- **One-way doors.** Add `one_way :cavern, :down, :abyss` to `WorldBuilder` using `Room#add_exit`. Write the spec first.
- **Add a guard post.** Use the DSL to add the guard post and a barracks to `build_world`, with a locked door and some loot. Notice how little code it takes now.
- **Explore `instance_eval` with a string.** In `irb`, try `"hello".instance_eval { upcase }`. What is `self` inside that block?
- **A monster DSL.** Build a small `Encounter.build do ... end` with the same pattern, so you can write `add "goblin", hit_points: 7, ...` instead of constructing each `Monster` by hand. (Unit 16 will go even further.)

## Next quest

The crystal tunnel ends, and you step into a vast cavern. The walls are shot through with veins of dull quartz that catch your torchlight and throw nothing back. It is pitch dark—not the shadow of a corridor, but the real underground dark where you cannot see your own hand, and where things that live without eyes know every stone by sound.

You have a torch in your pack. Lighting it makes you see. Letting it burn out leaves you blind again—and if something goes wrong in the middle of a search, a careless program might leave the torch burning forever, or fail to put it back in your pack. In **Unit 13**, you'll learn Ruby's **execute-around** pattern, `ensure`, and how to guarantee cleanup even when the unexpected happens.

## Save your progress

When all specs are green, commit and tag it:

```bash
git add .
git commit -m "Add unit 12"
git tag unit-12-done
```

---

*Co-drafted with Claude, an AI assistant made by Anthropic. Edited, revised, and improved with natural, human intelligence.*
