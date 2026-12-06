# Unit 3: The Room

*Concepts: classes, `initialize`, instance variables, `attr_reader`, symbols, a first look at hashes, constants, `let`*

## The story so far

You slip into an alcove as a pair of guards cross the courtyard, lanterns swinging. When their footsteps fade, you take stock. The service gate is behind you. Ahead, the great hall. Somewhere beyond it, the stairs down to Tazm.

The problem is that so far the game only knows how to *describe* a room. It can't tell you what's connected to what. If you ask "what's north of here?" there's no answer, because a room isn't a thing yet. It's just a name and a list of strings.

A castle is a set of places joined by doorways, and each place needs to remember where it leads. That calls for a **class**.

## The quest log

By the end of this unit, these specs will pass:

- [ ] A room remembers its name
- [ ] A new room has no exits
- [ ] You can connect two rooms, and walking through the exit takes you to the other room
- [ ] Exits work both ways: go north, then south, and you're back
- [ ] Walking where there is no exit gives you `nil`, not a crash
- [ ] A room narrates itself using the narrator from Unit 2
- [ ] The game builds a small world: gate, courtyard, great hall

And `ruby bin/adventure` will take a short walk through that world.

## Before you start

Run `bundle exec rake`. Everything from Units 1 and 2 should be green. All new code goes in `lib/`, all new specs in `spec/`.

## Part 1: A room remembers its name

### Write the spec first

Create `spec/room_spec.rb`:

```ruby
require "room"

RSpec.describe Room do
  it "remembers its name" do
    expect(Room.new("courtyard").name).to eq("courtyard")
  end
end
```

Notice that this time `describe` gets a **class** (`Room`) instead of a string. RSpec accepts either. It's a habit worth keeping: when you're describing a class, name the class.

A **class** is a factory (a blueprint) for creating objects. You've been using classes all along: `"hello"` is an object made by the `String` class, and `[1, 2]` is an object made by the `Array` class. Now you'll make your own.

```bash
bundle exec rake
```

```
Failure/Error: require "room"

LoadError:
  cannot load such file -- room
```

Create `lib/room.rb` with an empty class. Class names always start with an uppercase letter:

```ruby
class Room
end
```

Run it again. This error is new:

```
Failure/Error: expect(Room.new("courtyard").name).to eq("courtyard")

ArgumentError:
  wrong number of arguments (given 1, expected 0)
```

We called `Room.new` with one argument, and a class with nothing in it takes none. To accept an argument, a class defines a special method called `initialize`. You never call it yourself. Ruby calls it automatically whenever you call `new`, and passes along whatever arguments `new` received.

```ruby
class Room
  def initialize(name)
    @name = name
  end
end
```

`@name` is an **instance variable**. The `@` sign means "this belongs to this particular object." Each room gets its own `@name`, and it lives as long as the room does. (A local variable like `name` disappears when the method ends.)

Run it:

```
NoMethodError:
  undefined method 'name' for an instance of Room
```

The room is storing its name, but nothing outside the room can read it. Instance variables are private to their object. To let the outside world read one, you define a method that returns it, called an **attribute reader**. Ruby has a one-line shortcut for that:

```ruby
class Room
  attr_reader :name

  def initialize(name)
    @name = name
  end
end
```

`attr_reader :name` writes `def name; @name; end` for you. Run `bundle exec rake`. Green.

(By the way, that `:name` is a **symbol**. We'll look at symbols in a moment.)

## Part 2: Exits

### Faking it first

Add a spec for a new room with no exits:

```ruby
  it "starts with no exits" do
    expect(Room.new("cellar").exits).to eq([])
  end
```

```
NoMethodError:
  undefined method 'exits' for an instance of Room
```

Cheat first, as always:

```ruby
  def exits
    []
  end
```

Green. Now we need the real thing, and the real thing needs a way to remember which room is in which direction. That's a job for a **hash**.

### A quick look at hashes

A hash stores values under keys, written as `key: value` pairs inside curly braces:

```ruby
{ north: courtyard, east: storeroom }
```

You look things up by key: `exits[:north]` gives the courtyard. Where an array asks "what's at position 2?", a hash asks "what's stored under this name?" Try these in `ruby bin/console`:

```ruby
exits = { north: "the hall" }
exits[:north]          # => "the hall"
exits[:south]          # => nil
exits[:south] = "the cellar"
exits.keys             # => [:north, :south]
```

Notice that asking for a key that isn't there gives `nil`, not an error. We'll get a lot of mileage out of that, and we'll look at its dark side in Unit 6. For now, a hash is exactly what a room needs: direction in, room out.

### Symbols

Those keys, `:north` and `:south`, are **symbols**. A symbol starts with a colon, and you can think of it as a *name*: a lightweight label that's the same everywhere it appears. Try this in the console:

```ruby
:north.class                # => Symbol
:north.object_id            # => 1234588
:north.object_id            # => 1234588   (the same number, every time)

"north".object_id           # => 8040
"north".object_id           # => 8060      (a new string each time)

:north == "north"           # => false
"north".to_sym              # => :north
:north.to_s                 # => "north"
```

(Your numbers will differ. What matters is that the symbol keeps its identity and the string doesn't.)

A symbol and a string are different objects, so `:north == "north"` is false. Use a symbol when you just want to *name* something (a direction, a status, an option). Use a string when you want text you can manipulate. When we start reading commands the player types (which are strings), `to_sym` will convert them. You've seen symbols already: `attr_reader :name` takes one.

### Connect two rooms

Now the spec that forces the real code:

```ruby
  it "leads to another room through an exit" do
    courtyard = Room.new("courtyard")
    hall = Room.new("great hall")

    courtyard.connect(:north, hall)

    expect(courtyard.exits).to eq([:north])
    expect(courtyard.go(:north)).to be(hall)
  end
```

`be(hall)` is stricter than `eq(hall)`. It passes only if the result is **the very same object**, not just an equal-looking one. Here that's what we want: walking north should take you to *that* room.

```
NoMethodError:
  undefined method 'connect' for an instance of Room
```

Write `connect` and `go`, and give each room a hash to remember its exits in:

```ruby
class Room
  attr_reader :name

  def initialize(name)
    @name = name
    @exits = {}
  end

  def exits
    []
  end

  def connect(direction, room)
    @exits[direction] = room
  end

  def go(direction)
    @exits[direction]
  end
end
```

Run `bundle exec rake`:

```
       expected: [:north]
            got: []
```

There's the cheat catching up with us. Replace it with the real thing. A hash's `keys` method returns an array of its keys:

```ruby
  def exits
    @exits.keys
  end
```

Green.

### Doorways go both ways

Walk north into the great hall and you'd expect south to take you back. Add the spec:

```ruby
  it "lets you walk back the way you came" do
    courtyard = Room.new("courtyard")
    hall = Room.new("great hall")

    courtyard.connect(:north, hall)

    expect(hall.go(:south)).to be(courtyard)
  end
```

```
       expected #<Room:0x000... @name="courtyard", @exits={...}> => ...
            got: nil
```

To connect both ways, `connect` has to know that the opposite of north is south. Put that in a **constant**: a name that starts with a capital letter and holds a value that shouldn't change.

```ruby
class Room
  OPPOSITES = {
    north: :south, south: :north,
    east: :west, west: :east,
    up: :down, down: :up
  }.freeze

  # ...

  def connect(direction, room)
    add_exit(direction, room)
    room.add_exit(OPPOSITES.fetch(direction), self)
  end

  def add_exit(direction, room)
    @exits[direction] = room
  end
end
```

Three new things:

- `.freeze` makes the hash unchangeable, so nobody can accidentally scramble the compass.
- `fetch` is like `[]`, but it **raises an error** if the key isn't there. If someone connects a room in the direction `:sideways`, we want to hear about it instead of silently getting `nil`.
- `self` is the room that `connect` was called on. In `courtyard.connect(:north, hall)`, `self` is the courtyard, so the hall learns "south leads to the courtyard."

Run `bundle exec rake`. Green.

### The way that isn't there

Add one more:

```ruby
  it "gives you nothing when there is no exit that way" do
    expect(Room.new("courtyard").go(:west)).to be_nil
  end
```

It passes immediately, because a hash returns `nil` for a missing key. That's fine. A spec that passes on its first run still earns its place if it pins down behavior you care about, and later units will lean on it.

## Part 3: The room describes itself

In Unit 2 you wrote `describe_room(name, exits)`. Now that a room *has* a name and exits, it can call that method itself. Add the spec:

```ruby
  it "describes itself using its exits" do
    gate = Room.new("castle gate")
    courtyard = Room.new("courtyard")
    gate.connect(:north, courtyard)

    expect(courtyard.describe).to eq("You stand in the Courtyard. Exit: south.")
  end
```

```
NoMethodError:
  undefined method 'describe' for an instance of Room
```

At the top of `lib/room.rb` add `require_relative "narrator"`, and then add the method:

```ruby
  def describe
    describe_room(@name, exits)
  end
```

Symbols work fine here: `[:south].join(", ")` produces `"south"`. Run `bundle exec rake`. Green. (If a room with no exits narrates oddly, that's the "no way out" side quest from Unit 2 waiting for you.)

## Refactor the spec

Look at your spec file. Several examples create the same rooms. RSpec has a tool for sharing that setup: `let`. It defines a name whose value is built **fresh for each example, the first time you use it**:

```ruby
require "room"

RSpec.describe Room do
  let(:gate) { Room.new("castle gate") }
  let(:courtyard) { Room.new("courtyard") }
  let(:hall) { Room.new("great hall") }

  it "remembers its name" do
    expect(courtyard.name).to eq("courtyard")
  end

  it "starts with no exits" do
    expect(courtyard.exits).to eq([])
  end

  it "leads to another room through an exit" do
    courtyard.connect(:north, hall)

    expect(courtyard.exits).to eq([:north])
    expect(courtyard.go(:north)).to be(hall)
  end

  it "lets you walk back the way you came" do
    courtyard.connect(:north, hall)

    expect(hall.go(:south)).to be(courtyard)
  end

  it "gives you nothing when there is no exit that way" do
    expect(courtyard.go(:west)).to be_nil
  end

  it "describes itself using its exits" do
    gate.connect(:north, courtyard)

    expect(courtyard.describe).to eq("You stand in the Courtyard. Exit: south.")
  end
end
```

The `let` values are built new for every example, so one example's `connect` can't leak into the next. Run `bundle exec rake` to confirm nothing changed. Refactoring specs is allowed, as long as they stay green.

## Part 4: Build the world

Rooms are useful once they're wired together. Create `spec/world_spec.rb`:

```ruby
require "world"

RSpec.describe "build_world" do
  it "starts the hero at the castle gate" do
    expect(build_world.name).to eq("castle gate")
  end

  it "leads from the gate north into the courtyard" do
    courtyard = build_world.go(:north)

    expect(courtyard.name).to eq("courtyard")
  end
end
```

```
Failure/Error: require "world"

LoadError:
  cannot load such file -- world
```

Create `lib/world.rb`:

```ruby
require_relative "room"

def build_world
  gate = Room.new("castle gate")
  courtyard = Room.new("courtyard")
  hall = Room.new("great hall")

  gate.connect(:north, courtyard)
  courtyard.connect(:north, hall)

  gate
end
```

The method returns the starting room (the last expression). From there, you can reach every other room through its exits. Run `bundle exec rake`. Green.

## Run the game

Replace `bin/adventure` with a short tour of the world:

```ruby
#!/usr/bin/env ruby

require_relative "../lib/world"

room = build_world
puts room.describe

room = room.go(:north)
puts room.describe

room = room.go(:north)
puts room.describe
```

```bash
ruby bin/adventure
```

```
You stand in the Castle Gate. Exit: north.
You stand in the Courtyard. Exits: south, north.
You stand in the Great Hall. Exit: south.
```

You're walking through a world of connected rooms. It isn't interactive yet, because you hardcoded the path. In Unit 4, the player will choose.

Try it in the console too (`ruby bin/console`, then `require_relative "../lib/world"` if it isn't loaded). `room = build_world`, then `room.go(:north).go(:north).describe`. The `_` variable holds the last result.

## Final code

`lib/room.rb`:

```ruby
require_relative "narrator"

# A place in the castle. Rooms know their name and where their exits lead.
class Room
  # Which way you face when you come back through a doorway.
  OPPOSITES = {
    north: :south, south: :north,
    east: :west, west: :east,
    up: :down, down: :up
  }.freeze

  # @return [String] the room's name, in lowercase
  attr_reader :name

  # @param name [String]
  def initialize(name)
    @name = name
    @exits = {}
  end

  # @return [Array<Symbol>] the directions you can leave by
  def exits
    @exits.keys
  end

  # Connects this room to another, in both directions.
  #
  # @param direction [Symbol] one of the keys of OPPOSITES
  # @param room [Room] the room on the other side
  # @raise [KeyError] if the direction isn't a known one
  def connect(direction, room)
    add_exit(direction, room)
    room.add_exit(OPPOSITES.fetch(direction), self)
  end

  # @return [Room, nil] the room through that exit, or nil if there isn't one
  def go(direction)
    @exits[direction]
  end

  # @return [String] a sentence describing where the hero is standing
  def describe
    describe_room(@name, exits)
  end

  # Adds a one-way exit. Most callers want #connect instead.
  def add_exit(direction, room)
    @exits[direction] = room
  end
end
```

## In the wild

- `attr_reader` isn't a keyword. It's an ordinary method that writes other methods for you, which is why it can take a symbol. In Unit 16, you'll write one of your own.
- In Rails, `class Movie < ApplicationRecord` gets attribute readers for every column in the database for free, using exactly this idea.
- Hashes with symbol keys are everywhere in Ruby: options like `name: "Wren"`, configuration, and web request parameters.

## Loot (what you learned)

- A class is a blueprint, and `Room.new` makes an object from it
- `initialize` runs automatically when you call `new`
- Instance variables (`@name`) belong to one object, and `attr_reader` lets outsiders read them
- Symbols name things (`:north`), and a symbol is not the same as a string
- A hash stores values under keys: `[]`, `keys`, and `nil` for a missing key
- `fetch` raises an error where `[]` quietly returns `nil`
- Constants start with a capital letter, and `freeze` locks a value
- `self` is the object a method was called on
- `be` checks for the *same object*, and `eq` checks for an *equal value*
- `let` shares fresh setup between examples

## Side quests

- **Break the compass.** Write a spec that `courtyard.connect(:sideways, hall)` fails. (RSpec's `raise_error` matcher is covered in Unit 14. Look ahead if you're curious: `expect { ... }.to raise_error(KeyError)`.)
- **Put a name to it.** Define `to_s` on `Room` so that `puts room` prints the room's description. Write the spec first.
- **A bigger castle.** Add a stairwell and a dungeon to `build_world`. Connect them with `:down`. Does the great hall describe itself correctly with two exits?
- **Who can call what?** `add_exit` is public because other rooms need to call it. Try calling `courtyard.add_exit(:north, hall)` from the console, and think about why that's less safe than `connect`. (In Unit 4, you'll meet `private`.)
- **A typo.** Call `courtyard.go(:nroth)`. What do you get? Does it feel like a bug waiting to happen?

## Next quest

The great hall is lit by hundreds of candles. A guard captain steps out from behind a pillar, and he's looking straight at you. You can't just walk through a hardcoded path anymore. You need to act on **commands**: look, go, quit. In **Unit 4**, the player types and the game responds. And you'll learn how to test a program that reads from the keyboard without touching the keyboard.

## Save your progress

When all specs are green, commit and tag it:

```bash
git add .
git commit -m "Add unit 3"
git tag unit-03-done
```

---

*Co-drafted with Claude, an AI assistant made by Anthropic. Edited, revised, and improved with natural, human intelligence.*
