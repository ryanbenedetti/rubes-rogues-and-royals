# Unit 14: When Things Go Wrong

*Concepts: exceptions, `raise`, `rescue`, `ensure`, `retry`, the exception hierarchy, custom error classes, failing early, `raise_error`, exceptions vs return values*

## The story so far

In the torchlight, the cavern walls are clusters of raw gems. The real find is a little desk bolted to the rock: a bottle of ink, a quill, and a stack of blank parchment. Someone once kept a ledger here. A tally of crates carried down, in a neat hand, and then a page where the neat hand gives out.

You're a long way down. The floor is slick. The ceiling is low. Everything you've built has been about what happens when things go *right*: the die rolls well, the item is there, the door opens. But a castle like this is full of things that go wrong. Reaching for an item you don't have. Rolling a die with no faces. A misspelled word in the map that nobody notices for a week.

Errors happen. What matters is how your code behaves when they do.

## The quest log

By the end of this unit, these specs will pass:

- [ ] A die with no faces (or fewer) is refused with a clear error
- [ ] An item that isn't in the catalog raises an error with a helpful message
- [ ] All the game's own errors share a parent, so one `rescue` can catch them all
- [ ] A world with a misspelled item fails when it's *built*, not hours later
- [ ] The game explains its own errors in plain words
- [ ] An unexpected error doesn't crash the game

## Before you start

Run `bundle exec rake`. Everything from Units 1 through 13 should be green. All new code goes in `lib/` and `spec/`.

## Part 1: A tour of errors

You've been seeing errors since Unit 0. Take a closer look at them. An error in Ruby is an **exception**: an object that says "something went wrong." When one is **raised**, Ruby stops what it's doing and looks back up the chain of method calls for code that will **rescue** it. If nothing does, the program ends with the message you've been reading. Meet a few in the console:

```ruby
1 / 0                      # ZeroDivisionError: divided by 0
nil.upcase                 # NoMethodError: undefined method 'upcase' for nil
{ a: 1 }.fetch(:b)         # KeyError: key not found: :b
Integer("abc")             # ArgumentError: invalid value for Integer(): "abc"
raise "something broke"    # RuntimeError: something broke
```

The first word is the **class** of the exception, and the rest is its **message**. You can raise one of your own with `raise`. `raise "something broke"` is shorthand for raising a `RuntimeError`, and you can pick the class yourself:

```ruby
raise ArgumentError, "that's not a number"
```

### Rescuing

To catch an exception, wrap the risky code in `begin` and add a `rescue`:

```ruby
begin
  1 / 0
rescue ZeroDivisionError => error
  puts "Caught: #{error.message}"
end
```

```
Caught: divided by 0
```

`=> error` gives you the exception object, so you can read its `message` and its `class`. Methods can have a `rescue` without `begin`, just as they can have an `ensure` (you saw that in Unit 13). Put them together and you have the full form:

```ruby
begin
  # risky code
rescue KeyError => error
  # handle a KeyError
rescue ArgumentError
  # handle an ArgumentError (we don't need the object)
else
  # runs only if nothing was raised
ensure
  # always runs
end
```

Ruby checks the `rescue` clauses from top to bottom and uses the first that matches.

### Errors come in families

Exception classes form a hierarchy, and a `rescue` for a class catches *its subclasses too*. Ask for the family tree:

```ruby
KeyError.ancestors
# => [KeyError, IndexError, StandardError, Exception, Object, ...]
```

`KeyError` is a kind of `IndexError`, which is a kind of `StandardError`, which is a kind of `Exception`. Nearly every error you'll meet in everyday code is a `StandardError`, and a bare `rescue` with no class catches exactly those. `Exception` sits above them and also includes things like `Interrupt` (that's your Ctrl+C) and `SystemExit`. **Never rescue `Exception`.** You'll swallow the signals that stop your program, and you won't be able to quit.

### Re-raising, retrying, and causes

Inside a `rescue`, a bare `raise` raises the *same* error again, which is how you log something and still let it continue upward. And `retry` goes back to the top of the `begin`:

```ruby
attempts = 0
begin
  attempts += 1
  raise "the lock jams" if attempts < 3
  puts "opened after #{attempts} tries"
rescue
  retry if attempts < 3
end
```

If you raise a *new* error from inside a `rescue`, Ruby remembers the original in the new one's `cause`:

```ruby
begin
  begin
    Integer("abc")
  rescue ArgumentError
    raise "That isn't a number."
  end
rescue => error
  error.message           # => "That isn't a number."
  error.cause.class       # => ArgumentError
end
```

That's useful: you can swap a technical error for a friendly one without losing the trail.

## Part 2: A die with no faces

Here's a bug waiting in your game. In the console, try:

```ruby
roll_die(6)     # => 4
roll_die(0)     # => nil
```

`rand(1..0)` is an empty range, so Ruby quietly returns `nil`. Now imagine an ability check using that: `nil + 2` blows up with `undefined method '+' for nil`, a long way from the real problem. A die with no faces is a mistake. It should fail **immediately**, at the place where the mistake was made, with a message that says what was wrong.

### Write the spec first

Add to `spec/dice_spec.rb`, in the `roll_die` group:

```ruby
  it "refuses a die with no faces" do
    expect { roll_die(0) }.to raise_error(ArgumentError, "A die needs at least one side.")
  end

  it "refuses a die with a negative number of faces" do
    expect { roll_die(-3) }.to raise_error(ArgumentError, "A die needs at least one side.")
  end
```

`raise_error` takes the block you give to `expect`, runs it, and checks that it raises. You can give it a class, a message, or both. When you give a class, subclasses match too.

```
       expected ArgumentError with "A die needs at least one side." but nothing was raised
```

Add a guard at the top of `lib/dice.rb`:

```ruby
def roll_die(sides)
  raise ArgumentError, "A die needs at least one side." if sides < 1

  rand(1..sides)
end
```

Run `bundle exec rake`. Green. `ArgumentError` is Ruby's standard way to say "you called me with a bad argument."

### The shapes of `raise_error`

Here's a quick reference for what you can write:

```ruby
expect { ... }.to raise_error                            # any error at all
expect { ... }.to raise_error(KeyError)                  # this class (or a subclass)
expect { ... }.to raise_error("exact message")           # this exact message
expect { ... }.to raise_error(KeyError, /fragment/)      # a class, and a pattern in its message
expect { ... }.not_to raise_error                        # nothing goes wrong
```

## Part 3: Your own kinds of error

In Unit 6, you made a catalog of items, and a side quest asked what happens if something isn't in it. Try it:

```ruby
carried_weight(["sword"])
# KeyError: key not found: "sword"
```

It fails, which is good, but the message is about a hash, and the player doesn't care about hashes. This is a *game* problem: we were asked about an item that doesn't exist. Better to have an error that says so. You can make your own error classes. They're ordinary classes that inherit from `StandardError`.

### A family of game errors

Create `spec/errors_spec.rb`:

```ruby
require "errors"

RSpec.describe GameError do
  it "is a StandardError, so a plain rescue catches it" do
    expect(GameError.new).to be_a(StandardError)
  end
end

RSpec.describe UnknownItemError do
  it "is a kind of GameError" do
    expect(UnknownItemError.new("sword")).to be_a(GameError)
  end

  it "says which item it couldn't find" do
    expect(UnknownItemError.new("sword").message).to eq("There is no item called sword.")
  end
end
```

```
LoadError:
  cannot load such file -- errors
```

Create `lib/errors.rb`:

```ruby
# The parent of every error the game raises on purpose.
class GameError < StandardError
end

# Raised when something asks for an item the catalog doesn't know about.
class UnknownItemError < GameError
  def initialize(name)
    super("There is no item called #{name}.")
  end
end
```

Two things to see. `class GameError < StandardError` is **inheritance**: `GameError` is a kind of `StandardError`, so a plain `rescue` catches it. And `UnknownItemError` calls `super` with a finished message, so whoever raises it only has to say *which* item. Run `bundle exec rake`. Green.

The point of the shared parent is this: later, one `rescue GameError` can catch *every* problem the game raises on purpose, without also catching a genuine bug like a `NoMethodError`.

### Use it

Add specs to `spec/items_spec.rb`:

```ruby
RSpec.describe "item_named" do
  it "finds an item in the catalog" do
    expect(item_named("rope")).to be(ITEMS.fetch("rope"))
  end

  it "raises UnknownItemError for anything else" do
    expect { item_named("sword") }.to raise_error(UnknownItemError, /sword/)
  end
end
```

And one in the `carried_weight` group:

```ruby
  it "refuses to weigh something that isn't in the catalog" do
    expect { carried_weight(["sword"]) }.to raise_error(UnknownItemError, "There is no item called sword.")
  end
```

In `lib/items.rb`, add `require_relative "errors"`. Then add one method that looks things up, and use it everywhere you used `ITEMS.fetch`:

```ruby
# @return [Item]
# @raise [UnknownItemError] if the name isn't in the catalog
def item_named(name)
  ITEMS.fetch(name) { raise UnknownItemError, name }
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

`fetch` with a block runs the block when the key is missing, and `raise UnknownItemError, name` calls `UnknownItemError.new(name)`. Run `bundle exec rake`. Green. Every item lookup in the game now goes through one place, and every failure sounds the same.

## Part 4: Fail early

There's a worse place for a typo than in front of a player. Imagine a designer misspells `"torch"` as `"torhc"` in the world. Nothing breaks until someone takes it and asks for their sheet, and then the game says there's no such item, hours into a play session. It would be far kinder to fail when the world is **built**. Add a spec to `spec/world_builder_spec.rb`:

```ruby
  it "refuses an item the catalog doesn't know" do
    expect do
      WorldBuilder.build do
        room :attic, "attic", items: ["torhc"]
      end
    end.to raise_error(UnknownItemError, /torhc/)
  end
```

```
       expected UnknownItemError but nothing was raised
```

In `lib/world_builder.rb`, add `require_relative "items"`, and check the items as the room is made:

```ruby
  def room(key, name, items: [], monsters: [], dark: false, &block)
    items.each { |item_name| item_named(item_name) }
    built = Room.new(name, items: items, monsters: monsters, dark: dark, &block)
    # ...
```

Run `bundle exec rake`. Green. Now a typo in the map fails the moment the game *starts*, with a message that names the item. That's the principle of **failing early**: a mistake should stop the program as close as possible to where it was made.

(Items added later with `add_item` inside a room's block aren't checked. That's a gap, and an honest side quest.)

## Part 5: The game's safety nets

Two kinds of failure can still reach a player.

1. **A game error**: the catalog is missing something that gets used while playing. The player should see the game's own explanation.
2. **A genuine bug**: an unexpected exception from code you wrote wrong. The player shouldn't lose their whole game to it.

Add to `spec/game_spec.rb`:

```ruby
  describe "when things go wrong" do
    it "explains a problem with the game's data in the game's own words" do
      room = Room.new("storeroom", items: ["sword"])
      game = Game.new(room)

      game.handle("take sword")

      expect(game.handle("sheet")).to eq("There is no item called sword.")
    end

    it "survives an unexpected error and keeps playing" do
      room = Room.new("cellar")
      allow(room).to receive(:describe).and_raise("kaboom")
      input = StringIO.new("look\nquit\n")
      output = StringIO.new

      Game.new(room, input: input, output: output).run

      expect(output.string).to include("Something went wrong (RuntimeError).")
      expect(output.string).to include("Farewell, hero.")
    end
  end
```

The first example takes a `sword` that isn't in the catalog, and then asks for the sheet, which weighs the pack. The second uses `allow(...).to receive(...).and_raise` to make `describe` fail on purpose. (In Unit 8 we preferred handing things in over stubbing, because stubbing welds specs to the code's insides. Here a stub is the right tool: we can't hand a bug in. We want to prove what happens *when one occurs*.)

```
UnknownItemError:
  There is no item called sword.
```

The game crashed. Fix it in one place. Wrap `handle` so that errors are turned into replies:

```ruby
  def handle(command)
    verb, noun = command.strip.downcase.split(" ", 2)

    case verb
    # ... all the branches ...
    end
  rescue GameError => error
    error.message
  rescue StandardError => error
    "Something went wrong (#{error.class}). Nothing happened."
  end
```

Order matters: Ruby tries the clauses top to bottom, so the specific `GameError` comes first and the catch-all `StandardError` second. Also, make the game start through `handle`, so the opening look is protected too. In `run`, change `@output.puts look` to:

```ruby
    @output.puts handle("look")
```

Run `bundle exec rake`. All green.

A player now sees an explanation for a game error, and a polite apology (with the error's class, which makes bug reports useful) for an unexpected one, and the game carries on. This is exactly how `irb` itself works. A mistake in your code doesn't end your session.

## A design note: errors or return values?

You may have noticed that most of your "failures" in the game are *not* exceptions. `go west` with no exit returns `"You can't go that way."`, and `take sword` in a room with no sword returns `"You don't see sword here."`. Why not raise errors for those?

Because they're **expected**. Players mistype and try things constantly, and "that didn't work" is a perfectly normal outcome, not an emergency. Exceptions are for situations where a promise has been broken: a catalog that should have an item doesn't, a caller asked for a die with no faces, a file is damaged. A useful test: *would a correct, well-written program ever see this?* If yes, return a value. If no, raise.

There's also a cost to exceptions: they jump out of the normal flow of code, which can be hard to follow. Raise them for real problems, and rescue them **at the places that know what to do about them**: here, the one spot where the game turns problems into replies.

## Final code

`lib/errors.rb`:

```ruby
# The parent of every error the game raises on purpose.
# Rescue this to handle all of them, without catching real bugs.
class GameError < StandardError
end

# Raised when something asks for an item the catalog doesn't know about.
class UnknownItemError < GameError
  def initialize(name)
    super("There is no item called #{name}.")
  end
end
```

`handle` in `lib/game.rb` now ends with the two `rescue` clauses shown above.

## In the wild

- **Rails turns exceptions into pages.** When a controller raises `ActiveRecord::RecordNotFound`, Rails rescues it and shows a 404. The code that raised it doesn't know or care.
- **Most gems define a family of errors**, usually a base class named after the gem (`Faraday::Error`, `Psych::Exception`) so you can write `rescue Faraday::Error` and catch anything the gem raises on purpose.
- **`Integer("abc")` vs `"abc".to_i`.** `to_i` silently gives you `0`. `Integer()` raises. The loud version is usually the kinder choice, because the bug shows up where it was made.
- **`fetch` and `raise`** are two sides of one habit: when a missing value is a mistake, make it loud.

## Loot (what you learned)

- An error is an exception object with a class and a message
- `raise Class, "message"` raises one, and `rescue Class => error` catches it
- A `rescue` for a class also catches its subclasses
- Methods can have `rescue` and `ensure` clauses of their own
- Rescue `StandardError`, never `Exception`
- `retry` goes back to the `begin`, and a bare `raise` raises the same error again
- A new error raised inside a `rescue` keeps the original as its `cause`
- Custom errors are classes that inherit from `StandardError`, ideally via one parent of your own
- `ArgumentError` means "you called me wrong"
- Fail early: raise as close as possible to where the mistake was made
- Expected outcomes are return values, and broken promises are exceptions
- `raise_error` checks that a block raises, optionally with a class and a message
- Stubbing is the right tool when you need to prove what happens *when a bug occurs*

## Side quests

- **Check the block form.** Items added inside a room's block with `add_item` bypass the check you added to `WorldBuilder`. Make `Room#add_item` itself validate. Which spec files change?
- **Another family member.** Add a `LockedError < GameError` and raise it from a method that opens a locked exit. Where would you rescue it?
- **Roll with feedback.** What should `roll_die(2.5)` do? Write the spec first, and decide.
- **A friendlier bug report.** The unexpected-error message prints the error's class. Add the first line of `error.backtrace` too, but only when an environment variable `DEBUG` is set. (`ENV["DEBUG"]` reads one.)
- **Attacking the fallen.** Make attacking a monster that is already defeated raise an error, and write the specs. Is that an expected outcome or a broken promise?
- **Retry for real.** Write a `roll_until(target)` that keeps rolling until it hits a target, using `retry`. Give it a limit, so you don't build another endless tunnel.

## Next quest

The ledger on the desk is a record of someone who didn't come back up. The last page is a note: *"If you find this, tell them what we tried."*

You don't intend to leave anything to chance. You pull a sheet of parchment toward you and begin to write down who you are, what you carry, and how far you've come. Not as a message, but as a record the game itself can read, so that if the worst happens, a hero can begin again where you left off. In **Unit 15**, you'll teach the game to **save and load**: reading and writing files, YAML, and blocks that clean up after themselves. And you'll move the whole castle out of your code and into a file.

## Save your progress

When all specs are green, commit and tag it:

```bash
git add .
git commit -m "Add unit 14"
git tag unit-14-done
```

---

*Co-drafted with Claude, an AI assistant made by Anthropic. Edited, revised, and improved with natural, human intelligence.*
