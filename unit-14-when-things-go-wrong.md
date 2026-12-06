# Unit 14: When Things Go Wrong

*Concepts: `raise`, `rescue`, custom exception classes, inheritance (`< StandardError`), `raise_error`, failing early, exceptions vs normal control flow*

## The story so far

The crystal shard in your pocket hums faintly against the iron door at the back of the gem cavern. Beyond it lies the lower vault—and Tazm.

As the game has grown, it has started to rely on data and rules coming from outside a single method: item catalogs, room builders, encounter lists, and soon, saved worlds read from files. Up to now, when something was missing, you mostly returned `nil` or a string like `"You can't go that way."`

That's fine when a player types a bad command. It's terrible when a *world* has a typo in an item name, or a save file has a monster with negative hit points. Returning `nil` lets the mistake travel silently through three methods before blowing up somewhere unrelated. In this unit, you learn to make mistakes fail **loudly, early, and with a name**.

## The quest log

By the end of this unit, these specs will pass:

- [ ] Custom game errors inherit from a shared `AdventureError < StandardError`
- [ ] Looking up an unknown item raises `UnknownItemError` with a clear message
- [ ] Building a room (either directly or with `WorldBuilder`) with an unknown item fails immediately, not later when you weigh the pack
- [ ] `Game#run` rescues `AdventureError` gracefully, prints the message, and keeps playing instead of crashing
- [ ] Programming bugs (`NoMethodError`, `TypeError`) are *not* swallowed by `rescue`

## Before you start

Run `bundle exec rake`. Everything from Units 1 through 13 should be green. All new code goes in `lib/` and `spec/`.

## Part 1: Designing an error hierarchy

Every error in Ruby is an object, and every error class inherits from `Exception`. The errors your own code should catch inherit from **`StandardError`** (which is a subclass of `Exception`).

Why make your own error classes instead of raising plain `RuntimeError` everywhere? Because callers can rescue **by class**:

```ruby
class AdventureError < StandardError; end
class UnknownItemError < AdventureError; end
class InvalidRoomError < AdventureError; end
```

Look at what that small hierarchy buys you:

- Code that cares specifically about a missing item can `rescue UnknownItemError`.
- Code at the top of the game loop can `rescue AdventureError` and catch *any* game-level error at once.
- Neither one catches `NoMethodError`, `SyntaxError`, or `SystemExit` (Ctrl+C), because those don't inherit from `AdventureError`. You never accidentally hide a real bug.

### Write the spec first

Create `spec/errors_spec.rb`:

```ruby
require "errors"

RSpec.describe AdventureError do
  it "is a StandardError" do
    expect(AdventureError.new).to be_a(StandardError)
  end

  it "groups specific game errors under one parent" do
    expect(UnknownItemError.new).to be_a(AdventureError)
    expect(InvalidRoomError.new).to be_a(AdventureError)
  end
end
```

`be_a` checks inheritance (`is_a?`).

```
LoadError:
  cannot load such file -- errors
```

Create `lib/errors.rb`:

```ruby
# Base class for all domain errors in Rubes, Rogues, and Royals.
class AdventureError < StandardError; end

# Raised when code asks for an item name that isn't in the catalog.
class UnknownItemError < AdventureError; end

# Raised when a room or map is configured inconsistently.
class InvalidRoomError < AdventureError; end
```

Run `bundle exec rake`. Green.

## Part 2: Raising with a helpful message

Back in Unit 6, `carried_weight` used `ITEMS.fetch(name)`. If a room held `"sword"`, `fetch` raised `KeyError: key not found: "sword"`. That's better than `nil`, but `KeyError` is a generic hash error—it doesn't say *what* catalog failed, and a caller rescuing `AdventureError` wouldn't catch it.

Let's give `lib/items.rb` a proper lookup method, `item_named(name)`, that raises `UnknownItemError` when the name isn't in `ITEMS`.

### Write the spec first

Add `require "errors"` at the top of `spec/items_spec.rb`, and add:

```ruby
RSpec.describe "item_named" do
  it "returns the item from the catalog" do
    expect(item_named("rope")).to eq(Item.new("rope", 3))
  end

  it "raises UnknownItemError for an unknown name" do
    expect { item_named("sword") }
      .to raise_error(UnknownItemError, /Unknown item: 'sword'/)
  end
end
```

Notice the curly braces on `expect { item_named("sword") }`. When you expect code to raise an error, you **must** pass a block so RSpec can run it inside a `begin ... rescue` and catch the exception. If you wrote `expect(item_named("sword"))`, Ruby would evaluate `item_named("sword")` *before* `expect` ever ran, and the spec would crash instead of passing.

```
NoMethodError:
  undefined method 'item_named' for an instance of RSpec::ExampleGroups::ItemNamed
```

Require `errors` at the top of `lib/items.rb`, add `item_named`, and use it in the four helpers so every catalog lookup shares the same clear error:

```ruby
require_relative "errors"

# ...

# Looks up an item by name, raising UnknownItemError if it isn't in ITEMS.
#
# @param name [String]
# @return [Item]
# @raise [UnknownItemError]
def item_named(name)
  ITEMS.fetch(name) { raise UnknownItemError, "Unknown item: '#{name}'" }
end

def carried_weight(names)
  names.sum { |name| item_named(name).weight }
end

def total_armor_bonus(names)
  names.sum { |name| item_named(name).armor_bonus }
end

def armor_pieces(names)
  names.select { |name| item_named(name).armor_bonus.positive? }
end

def armored?(names)
  names.any? { |name| item_named(name).armor_bonus.positive? }
end
```

Look at `ITEMS.fetch(name) { raise ... }`: when `Hash#fetch` is given a block, it runs that block instead of raising `KeyError`. One line turns a low-level `KeyError` into your own domain error. Run `bundle exec rake`. Green.

## Part 3: Fail early

Think about what happens if a map designer writes:

```ruby
room :storeroom, "storeroom", items: ["torhc"]
```

Right now, `Room.new` stores `["torhc"]` without checking it. The game starts fine. You walk to the courtyard, walk to the storeroom, pick up the `"torhc"`, and only when you type `sheet` does the game blow up—far away from the typo that caused it.

Good code **fails early**: it checks inputs at the boundary where they enter the system, while the culprit is still right in front of you. If `Room` validates item names in `initialize` and `add_item`, a bad item fails the instant the room is created (whether directly or via `WorldBuilder`), pointing straight at the line with the typo.

### Write the spec first

Add `require "errors"` to `spec/room_spec.rb` and `spec/world_builder_spec.rb`, and add specs to both:

In `spec/room_spec.rb`:

```ruby
  it "rejects unknown items when created or added" do
    expect { Room.new("storeroom", items: ["torhc"]) }
      .to raise_error(UnknownItemError, /torhc/)

    expect { courtyard.add_item("torhc") }
      .to raise_error(UnknownItemError, /torhc/)
  end
```

In `spec/world_builder_spec.rb`:

```ruby
  it "fails early when a room is given an unknown item" do
    expect do
      WorldBuilder.build do
        room :storeroom, "storeroom", items: ["torhc"]
      end
    end.to raise_error(UnknownItemError, /torhc/)
  end
```

Run `bundle exec rake`. Both fail because `Room` accepts anything. Now require `items` at the top of `lib/room.rb` and validate in `initialize` and `add_item`:

```ruby
require_relative "encounter"
require_relative "items"
require_relative "narrator"

class Room
  # ...

  def initialize(name, items: [], monsters: [], dark: false)
    items.each { |item| item_named(item) }
    @name = name
    @items = items.dup
    @encounter = Encounter.new(monsters)
    @exits = {}
    @locks = {}
    @dark = dark
    yield self if block_given?
  end

  # ...

  def add_item(item)
    item_named(item)
    @items << item
  end
```

Run `bundle exec rake`. Green! And notice: because `Room` validates items itself, `WorldBuilder` gets that protection automatically—even if someone calls `room.add_item("torhc")` inside a `WorldBuilder` block.

Also validate duplicate room keys in `WorldBuilder` (from Unit 12's side quest) using `InvalidRoomError`. Add to `spec/world_builder_spec.rb`:

```ruby
  it "raises InvalidRoomError when the same key is declared twice" do
    expect do
      WorldBuilder.build do
        room :attic, "attic"
        room :attic, "upper attic"
      end
    end.to raise_error(InvalidRoomError, /attic/)
  end
```

Require `errors` in `lib/world_builder.rb`, and check `@rooms.key?(key)` in `room`:

```ruby
require_relative "errors"
require_relative "room"

class WorldBuilder
  # ...

  def room(key, name, items: [], monsters: [], dark: false, &block)
    raise InvalidRoomError, "Duplicate room key: #{key.inspect}" if @rooms.key?(key)

    built = Room.new(name, items: items, monsters: monsters, dark: dark, &block)
    @rooms[key] = built
    @start_room ||= built
    built
  end
```

Run `bundle exec rake`. Green.

## Part 4: Rescuing at the boundary

Raising errors is only half the story. Where should they be **rescued**?

Not inside `item_named`, and not inside `Room#initialize`—those methods *don't know* whether they're being called during startup (where an error should halt the program) or during an interactive turn (where the player shouldn't lose their whole session).

The right place to rescue is the **outer boundary** of the interactive loop: `Game#run`. If an `AdventureError` happens during a turn, `Game#run` prints `"Error: ..."` and prompts for the next command instead of dumping a stack trace on the player. Meanwhile, a real programming bug (like `NoMethodError`) is *not* rescued, so it still crashes loudly during development and in specs.

### Write the spec first

Add `require "errors"` at the top of `spec/game_spec.rb`, and add:

```ruby
  describe "error handling in the loop" do
    it "reports AdventureError and keeps playing" do
      input = StringIO.new("boom\nlook\nquit\n")
      output = StringIO.new
      game = Game.new(Room.new("courtyard"), input: input, output: output)

      allow(game).to receive(:handle).and_call_original
      allow(game).to receive(:handle).with("boom\n").and_raise(AdventureError, "Something went awry.")

      game.run

      expect(output.string).to include("Error: Something went awry.")
      expect(output.string).to include("You stand in the Courtyard.")
      expect(output.string).to include("Farewell, hero.")
    end

    it "does not swallow unexpected programming bugs" do
      input = StringIO.new("bug\n")
      output = StringIO.new
      game = Game.new(Room.new("courtyard"), input: input, output: output)

      allow(game).to receive(:handle).with("bug\n").and_raise(NoMethodError, "undefined method 'foo'")

      expect { game.run }.to raise_error(NoMethodError)
    end
  end
```

(Here `allow(game).to receive(...)` is an RSpec stub—introduced briefly in Unit 8—used solely to simulate an unexpected exception mid-loop without planting a fake bug in `Game`.)

Run the specs:

```
AdventureError:
  Something went awry.
```

Update `Game#run` in `lib/game.rb`:

```ruby
  def run
    @output.puts look
    until finished?
      @output.print "> "
      line = @input.gets
      break if line.nil?

      begin
        @output.puts handle(line)
      rescue AdventureError => error
        @output.puts "Error: #{error.message}"
      end
    end
  end
```

Look closely at `rescue AdventureError => error`:

1. It rescues **only** `AdventureError` and its subclasses (`UnknownItemError`, `InvalidRoomError`), never bare `rescue` (which defaults to `StandardError` and hides bugs) and never `rescue Exception` (which even catches `Ctrl+C`).
2. `=> error` binds the exception object to a local variable so you can read `error.message` (and `error.class`, or `error.backtrace` when debugging).

Run `bundle exec rake`. All green.

## Part 5: When to raise vs when to return a string

A question worth pausing on: why does `go west` return `"You can't go that way."` instead of raising `NoExitError`?

Because **a player trying a closed direction is normal play, not an error**. Exceptions are for *exceptional* situations—broken invariants, corrupt data, impossible states—not everyday branching. Use this rule of thumb:

- **Expected user input** (`go west`, `take sword`, `pick north` when unlocked): return a value or message.
- **Broken data or violated rules** (`"torhc"` in a room definition, duplicate room key, corrupt save file in Unit 15): `raise` a custom `AdventureError`.

## Final code

`lib/errors.rb`:

```ruby
# Base class for all domain errors in Rubes, Rogues, and Royals.
class AdventureError < StandardError; end

# Raised when code asks for an item name that isn't in the catalog.
class UnknownItemError < AdventureError; end

# Raised when a room or map is configured inconsistently.
class InvalidRoomError < AdventureError; end
```

`lib/items.rb` adds `require_relative "errors"` and `item_named(name)`, and uses `item_named(name)` inside `carried_weight`, `total_armor_bonus`, `armor_pieces`, and `armored?`. `lib/room.rb` validates items via `item_named` in `initialize` and `add_item`, `lib/world_builder.rb` checks duplicate keys with `InvalidRoomError`, and `lib/game.rb` rescues `AdventureError` inside `run`.

## In the wild

- **Every well-behaved Ruby gem defines its own base error class**: `Stripe::StripeError`, `Faraday::Error`, `ActiveRecord::ActiveRecordError`, `Psych::SyntaxError` (which you'll meet in Unit 15). That lets callers rescue everything from that library with one `rescue` clause.
- **Never write bare `rescue` or `rescue Exception` in application code.** Rescuing `Exception` catches `Interrupt` (so the user can't even `Ctrl+C` out of your program) and `NoMemoryError`. Always rescue the narrowest error class you actually know how to recover from.
- **Fail fast at boundaries** (reading config files, parsing user uploads, loading YAML) so bad data never corrupts state downstream.

## Loot (what you learned)

- Custom errors inherit from `StandardError`, grouped under a single parent like `AdventureError`
- `raise ErrorClass, "message"` stops execution immediately and unwinds the call stack until a matching `rescue` is found
- `Hash#fetch(key) { raise ... }` turns a missing key into a domain-specific error in one line
- **Fail early:** validate data when it enters the system rather than letting `nil` or bad values drift
- `rescue AdventureError => error` catches your domain errors without swallowing `NoMethodError` or `Ctrl+C`
- In RSpec, `expect { ... }.to raise_error(ErrorClass, /pattern/)` must take a block so RSpec can catch the exception
- Use return values for normal game flow, and exceptions for broken data or violated rules

## Side quests

- **Locked-direction error.** Add `InvalidDirectionError < AdventureError` and raise it in `Room#connect` and `Room#lock` if the direction isn't in `Room::OPPOSITES`. Write the specs first.
- **Inspect a backtrace.** In `irb`, rescue a raised error (`begin; item_named("wand"); rescue AdventureError => e; p e.backtrace.first(3); end`) and read the stack frames.
- **Retry with `retry`.** Look up Ruby's `retry` keyword inside a `rescue` block. How could you use it (with a counter so it never loops forever!) to retry a flaky operation?
- **Audit your `fetch` calls.** Search `lib/` for `.fetch(`. Which ones should stay `KeyError` (programmer bugs), and which ones represent domain errors that deserve an `AdventureError` subclass?

## Next quest

Before you push open the heavy iron door at the back of the gem cavern, you pause. If what's behind that door goes badly, you don't want to walk all the way back from the castle gate. You want to **save your game**—and even better, you want to be able to load whole worlds from a data file instead of hardcoding them in Ruby.

In **Unit 15**, you'll read and write files with `File.open` blocks, serialize the hero's writ and the map to **YAML**, guard against unsafe deserialization with `YAML.safe_load`, and handle corrupt save files using the custom errors you just built.

## Save your progress

When all specs are green, commit and tag it:

```bash
git add .
git commit -m "Add unit 14"
git tag unit-14-done
```

---

*Co-drafted with Claude, an AI assistant made by Anthropic. Edited, revised, and improved with natural, human intelligence.*
