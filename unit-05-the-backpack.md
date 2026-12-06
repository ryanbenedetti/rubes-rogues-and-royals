# Unit 5: The Backpack

*Concepts: arrays, `each` and block parameters, truthiness and `empty?`, `nil`, mutation while iterating, keyword arguments, `while` loops, `%`, `fetch` on arrays*

## The story so far

The captain waves you through, still muttering about the ham. Beyond the great hall's side door, you find the storeroom. Shelves of dusty supplies line the walls: rope, a torch, a rusty key. You can't carry what you can't keep track of, so you need a way to remember what you're holding.

Below the storeroom, a stairway spirals down toward Tazm. But rumor says the passage at the bottom never ends. The walls are crystal, and they reflect the way you came so perfectly that people who walked in with a torch never found their way out. Some say the tunnel is a circle, and no one has ever seen a door.

You'll need a backpack, and a plan for the tunnel.

## The quest log

By the end of this unit, these specs will pass:

- [ ] An empty backpack is narrated as `Your backpack is empty.`
- [ ] A backpack with items is narrated as `You carry: rope, torch.`
- [ ] You can add an item, check for one, and remove one
- [ ] `take rope` moves an item from the room into your backpack
- [ ] `take all` takes everything in the room, and doesn't leave anything behind
- [ ] `drop rope` moves it back out again
- [ ] `inventory` shows what you're carrying
- [ ] Walking the crystal tunnel finds the door, wraps around the ends, and gives up if there's no door

## Before you start

Run `bundle exec rake`. Everything from Units 1 through 4 should be green. All new code goes in `lib/` and `spec/`.

## Part 1: Play with an array

An **array** is an ordered list of objects, written with square brackets. Before we add one to the game, spend a few minutes just messing around. Open `irb` (`bundle exec irb -Ilib`) and try these. Guess the result before you press Enter.

```ruby
pack = ["rope", "torch", "key"]
pack.size            # => 3
pack[0]              # => "rope"      (counting starts at zero)
pack[2]              # => "key"
pack[3]              # => nil         (nothing there)
pack[-1]             # => "key"       (negative counts from the end)
pack.first           # => "rope"
pack.last            # => "key"
```

There's a shortcut for arrays of single-word strings:

```ruby
pack = %w[rope torch key]    # same array, less typing
```

Now change it. All of these modify the array:

```ruby
pack << "map"                # add to the end
pack.push("lantern")         # also adds to the end
pack.unshift("cloak")        # add to the front
pack.pop                     # remove and return the last item
pack.shift                   # remove and return the first item
pack.delete("torch")         # remove a specific item, returns it (or nil)
```

And these just ask questions or give you something back:

```ruby
pack.include?("key")         # => true
pack.index("key")            # => position of "key"
pack.join(" and ")           # => "rope and key and ..."
pack.sample                  # => a random item
pack.empty?                  # => false
```

Now the most important one. `each` visits every item, handing it to a **block**. You met blocks in Unit 0, when RSpec's `describe` and `it` took them. This time, the block takes a **parameter**, written between vertical bars:

```ruby
pack.each do |item|
  puts "You are carrying #{item}"
end
```

The block runs once for each element. `item` is a **block parameter**: a local variable that takes on each value in turn. You can name it anything, and `item` is a good choice. Single-line blocks use braces:

```ruby
pack.each { |item| puts item.upcase }
```

And `each_with_index` hands the block two things, the item and its position:

```ruby
pack.each_with_index { |item, index| puts "#{index + 1}. #{item}" }
```

Spend a few minutes experimenting. Try an empty array. Try `pack.reverse_each`. You'll use arrays and blocks in nearly every Ruby program you ever write.

### The truthiness trap

If you've programmed in another language, you may expect an empty array to count as false. Try this:

```ruby
puts "yes" if []
puts "yes" if 0
puts "yes" if ""
```

All three print `yes`. In Ruby, **only `nil` and `false` are false**. Everything else, including `[]`, `0`, and `""`, is truthy. To ask whether an array has anything in it, ask directly:

```ruby
[].empty?      # => true
[1].empty?     # => false
```

You'll use `empty?` constantly.

## Part 2: The backpack

### Write the spec first

Create `spec/backpack_spec.rb`:

```ruby
require "backpack"

RSpec.describe Backpack do
  let(:pack) { Backpack.new }

  it "is described as empty when nothing is inside" do
    expect(pack.describe).to eq("Your backpack is empty.")
  end
end
```

```
LoadError:
  cannot load such file -- backpack
```

Create `lib/backpack.rb` with the least code that works. First an empty class, then (after `ArgumentError`s and `NoMethodError`s you now know how to read) the fake:

```ruby
class Backpack
  def describe
    "Your backpack is empty."
  end
end
```

Green, and a cheat. Add a second spec that forces the real logic:

```ruby
  it "lists what it holds" do
    pack.add("rope")
    pack.add("torch")

    expect(pack.describe).to eq("You carry: rope, torch.")
  end
```

```
NoMethodError:
  undefined method 'add' for an instance of Backpack
```

The backpack needs somewhere to keep things. Give it an array and an `add` method:

```ruby
class Backpack
  def initialize
    @items = []
  end

  def add(item)
    @items << item
  end

  def describe
    "Your backpack is empty."
  end
end
```

```
       expected: "You carry: rope, torch."
            got: "Your backpack is empty."
```

Now choose between two sentences. Your first instinct might be to check whether `@items` exists:

```ruby
  def describe
    return "Your backpack is empty." unless @items

    "You carry: #{@items.join(", ")}."
  end
```

Run `bundle exec rake`:

```
       expected: "Your backpack is empty."
            got: "You carry: ."
```

That's the truthiness trap in action. `@items` is `[]`, which is truthy, so `unless @items` is never true. Ask the array directly:

```ruby
  def describe
    return "Your backpack is empty." if @items.empty?

    "You carry: #{@items.join(", ")}."
  end
```

Green.

### Looking inside

Add the rest of the backpack's behavior, one spec at a time:

```ruby
  it "knows what is inside" do
    pack.add("rope")

    expect(pack.items).to eq(["rope"])
    expect(pack.include?("rope")).to be(true)
    expect(pack.include?("key")).to be(false)
  end

  it "gives an item back when you remove it" do
    pack.add("rope")

    expect(pack.remove("rope")).to eq("rope")
    expect(pack.items).to eq([])
  end

  it "gives you nothing when you remove what it doesn't hold" do
    expect(pack.remove("sword")).to be_nil
  end
```

(Run the specs after each one, and write each method as you hit each error.) The methods:

```ruby
  attr_reader :items

  def include?(item)
    @items.include?(item)
  end

  def remove(item)
    @items.delete(item)
  end
```

`Array#delete` already does what we want: it removes the item and returns it, or returns `nil` if it wasn't there. A lot of Ruby is knowing what the built-in methods give back. Run `bundle exec rake`. Green.

## Part 3: Items live in rooms, too

Rooms need items so there's something to take. Add specs to `spec/room_spec.rb`:

```ruby
  it "starts with no items" do
    expect(courtyard.items).to eq([])
  end

  it "can start with items lying in it" do
    storeroom = Room.new("storeroom", items: ["rope", "torch"])

    expect(storeroom.items).to eq(["rope", "torch"])
  end

  it "lets you add and remove items" do
    courtyard.add_item("rope")
    expect(courtyard.items).to eq(["rope"])

    expect(courtyard.remove_item("rope")).to eq("rope")
    expect(courtyard.items).to eq([])
  end
```

The second spec calls `Room.new` with a **keyword argument**, which you met in Unit 4. A keyword argument with a default lets callers leave it out:

```ruby
  attr_reader :name, :items

  def initialize(name, items: [])
    @name = name
    @items = items
    @exits = {}
  end

  def add_item(item)
    @items << item
  end

  def remove_item(item)
    @items.delete(item)
  end
```

You might worry that `items: []` is a single array shared by every room, which would be a nasty bug in some languages. In Ruby, a default argument is evaluated **fresh on every call**, so each room that uses the default gets its own array. (Unit 6 shows a place where Ruby *does* share one, and it's worth knowing the difference.)

Run `bundle exec rake`. Green.

## Part 4: Take, drop, inventory

Now connect the backpack to the game. Add a nested group to `spec/game_spec.rb`, at the bottom of the existing `describe Game` block:

```ruby
  describe "carrying things" do
    let(:storeroom) { Room.new("storeroom", items: ["rope", "torch", "key"]) }
    let(:game) { Game.new(storeroom) }

    it "shows the items lying in the room" do
      expect(game.handle("look")).to include("You see: rope, torch, key.")
    end

    it "takes an item into the backpack" do
      expect(game.handle("take rope")).to eq("You take the rope.")
      expect(game.handle("inventory")).to eq("You carry: rope.")
      expect(game.handle("look")).to include("You see: torch, key.")
    end

    it "says so when the item isn't here" do
      expect(game.handle("take sword")).to eq("You don't see sword here.")
    end

    it "asks what to take when you don't say" do
      expect(game.handle("take")).to eq("Take what?")
    end

    it "drops an item back into the room" do
      game.handle("take rope")

      expect(game.handle("drop rope")).to eq("You drop the rope.")
      expect(game.handle("inventory")).to eq("Your backpack is empty.")
      expect(game.handle("look")).to include("rope")
    end

    it "says so when you aren't carrying the item" do
      expect(game.handle("drop sword")).to eq("You aren't carrying sword.")
    end
  end
```

Because the inner group defines its own `let(:game)`, it replaces the outer one just for these examples.

Run the specs. The first failure:

```
       expected "You stand in the Storeroom. There is no way out." to include "You see: rope, torch, key."
```

Make `look` mention the items. At the top of `lib/game.rb`, require `backpack`, create one in `initialize`, and update `look`:

```ruby
require_relative "backpack"

class Game
  def initialize(start_room, input: $stdin, output: $stdout)
    @room = start_room
    @backpack = Backpack.new
    @input = input
    @output = output
    @finished = false
  end

  # ...

  private

  def look
    text = @room.describe
    text += "\nYou see: #{@room.items.join(", ")}." unless @room.items.empty?
    text
  end
```

`unless` is `if` turned inside out, and it reads well after a statement. Now the commands. Add to the `case` in `handle`:

```ruby
    when "take"
      take(noun)
    when "drop"
      drop(noun)
    when "inventory", "i"
      @backpack.describe
```

And two private methods:

```ruby
  def take(name)
    return "Take what?" if name.nil?

    item = @room.remove_item(name)
    return "You don't see #{name} here." if item.nil?

    @backpack.add(item)
    "You take the #{item}."
  end

  def drop(name)
    return "Drop what?" if name.nil?

    item = @backpack.remove(name)
    return "You aren't carrying #{name}." if item.nil?

    @room.add_item(item)
    "You drop the #{item}."
  end
```

Run `bundle exec rake`. All green. Notice how much `nil` is doing for you: `remove_item` returns `nil` for "nothing there", and the game turns that into a message.

### Take everything

Players hate typing `take rope`, `take torch`, `take key`. Add a spec:

```ruby
    it "takes everything at once" do
      expect(game.handle("take all")).to eq("You take: rope, torch, key.")
      expect(game.handle("inventory")).to eq("You carry: rope, torch, key.")
      expect(game.handle("look")).not_to include("You see")
    end
```

The obvious plan is to loop over the room's items and take each one. Change the `take` branch in `handle` so it recognizes `all`:

```ruby
    when "take"
      noun == "all" ? take_all : take(noun)
```

(That's the ternary operator from Unit 2.) And the obvious loop:

```ruby
  def take_all
    return "There is nothing here to take." if @room.items.empty?

    taken = []
    @room.items.each do |item|
      @room.remove_item(item)
      @backpack.add(item)
      taken << item
    end
    "You take: #{taken.join(", ")}."
  end
```

Run `bundle exec rake`:

```
       expected: "You take: rope, torch, key."
            got: "You take: rope, key."
```

Where did the torch go? We **changed the array while looping over it**. Remove `rope`, and everything shifts one place to the left, so the loop's next step jumps past `torch` straight to `key`. You can see it in `irb`:

```ruby
items = %w[rope torch key]
items.each { |item| items.delete(item) }
items   # => ["torch"]
```

The fix is to loop over a **copy** of the array, and change the original:

```ruby
    taken = @room.items.dup
    taken.each do |item|
      @room.remove_item(item)
      @backpack.add(item)
    end
    "You take: #{taken.join(", ")}."
```

`dup` makes a copy, so the loop's array never changes underneath it. Run `bundle exec rake`. All green. Remember this one: never change a collection while you're iterating over it.

### Add a storeroom to the world

Update `lib/world.rb`:

```ruby
require_relative "room"

def build_world
  gate = Room.new("castle gate")
  courtyard = Room.new("courtyard")
  hall = Room.new("great hall")
  storeroom = Room.new("storeroom", items: ["rope", "torch", "key"])

  gate.connect(:north, courtyard)
  courtyard.connect(:north, hall)
  courtyard.connect(:east, storeroom)

  gate
end
```

Run the game:

```bash
ruby bin/adventure
```

```
You stand in the Castle Gate. Exit: north.
> go north
You stand in the Courtyard. Exits: south, north, east.
> go east
You stand in the Storeroom. Exit: west.
You see: rope, torch, key.
> take all
You take: rope, torch, key.
> drop torch
You drop the torch.
> inventory
You carry: rope, key.
> quit
Farewell, hero.
```

And extend your walkthrough spec in `spec/walkthrough_spec.rb`:

```ruby
  it "gathers supplies from the storeroom" do
    input = StringIO.new("go north\ngo east\ntake all\ninventory\nquit\n")
    output = StringIO.new

    Game.new(build_world, input: input, output: output).run

    expect(output.string).to include("You carry: rope, torch, key.")
  end
```

## Part 5: The crystal tunnel

The tunnel is a circle of chambers. Most are plain crystal. One might have a door. You start somewhere and walk forward one chamber at a time, and when you reach the last one, the tunnel loops back to the first. We need a method that counts how many steps it takes to reach a door.

### Write the spec first

Create `spec/tunnel_spec.rb`:

```ruby
require "tunnel"

RSpec.describe "steps_to_exit" do
  it "walks forward to the door" do
    expect(steps_to_exit(%w[crystal crystal door], start: 0)).to eq(2)
  end
end
```

Start in chamber 0, step to chamber 1, step to chamber 2, and there's the door: 2 steps.

```
LoadError:
  cannot load such file -- tunnel
```

Create `lib/tunnel.rb`:

```ruby
def steps_to_exit(tunnel, start:)
  position = start
  steps = 0
  while tunnel.fetch(position) != "door"
    position += 1
    steps += 1
  end
  steps
end
```

A `while` loop repeats **as long as its condition is true**. Here: keep walking while the current chamber is not a door. (We use `fetch` on the array on purpose. Like on a hash, it raises an error if the position doesn't exist, which will help us in a moment.) Run `bundle exec rake`. Green.

### Wrapping around

Add a spec where the door is *behind* you:

```ruby
  it "wraps around the end of the tunnel" do
    expect(steps_to_exit(%w[door crystal crystal], start: 2)).to eq(1)
  end
```

From chamber 2, one step forward loops back to chamber 0, where the door is.

```
IndexError:
  index 3 outside of array bounds: -3...3
```

We walked off the end of the array. The fix is the **modulo operator** `%`, which gives the remainder after division. `3 % 3` is `0`, and `4 % 3` is `1`, so `% tunnel.length` wraps any position back into range:

```ruby
    position = (position + 1) % tunnel.length
```

Update the loop, and run `bundle exec rake`. Both specs are green.

### The tunnel that never ends

Now the dangerous spec. What if there is no door at all?

```ruby
  it "gives up when there is no door" do
    expect(steps_to_exit(%w[crystal crystal crystal])).to be_nil
  end
```

First, `start` is required, and this spec doesn't pass it:

```
ArgumentError:
  missing keyword: :start
```

Give `start` a default, so it can be left out: `def steps_to_exit(tunnel, start: 0)`. Then run:

```bash
bundle exec rake
```

**Nothing happens.** The terminal just sits there. Our `while` loop is waiting for a door that doesn't exist, so it will walk the crystal forever. This is an **infinite loop**. Press `Ctrl+C` to escape. (RSpec will print a message about shutting down and showing the summary. The exact wording varies.)

You've just met the tunnel. The way out is to give the loop a **limit**: a number of steps after which we give up. A keyword argument can have a default, too:

```ruby
def steps_to_exit(tunnel, start: 0, limit: 100)
  position = start
  steps = 0
  while steps <= limit
    return steps if tunnel.fetch(position) == "door"

    position = (position + 1) % tunnel.length
    steps += 1
  end
  nil
end
```

Three things changed:

- The loop condition is now `steps <= limit`, so it ends no matter what.
- The door check moved inside the loop, where it can `return` early.
- If the loop finishes without finding a door, we return `nil`, Ruby's value for "nothing here."

Run `bundle exec rake`. All green, and fast.

### Testing the limit itself

```ruby
  it "gives up once the limit is reached" do
    tunnel = %w[crystal crystal door]

    expect(steps_to_exit(tunnel, limit: 1)).to be_nil
    expect(steps_to_exit(tunnel, limit: 2)).to eq(2)
  end
```

The door is 2 steps away, so a limit of 1 isn't enough and a limit of 2 is. This spec pins down the edge, which is where loop bugs love to hide.

## Final code

`lib/backpack.rb`:

```ruby
# What the hero carries.
class Backpack
  # @return [Array<String>] the items inside
  attr_reader :items

  def initialize
    @items = []
  end

  # @param item [String]
  def add(item)
    @items << item
  end

  # @return [Boolean]
  def include?(item)
    @items.include?(item)
  end

  # @return [String, nil] the item removed, or nil if it wasn't inside
  def remove(item)
    @items.delete(item)
  end

  # @return [String] a sentence listing what's inside
  def describe
    return "Your backpack is empty." if @items.empty?

    "You carry: #{@items.join(", ")}."
  end
end
```

`lib/tunnel.rb`:

```ruby
# Counts the steps to a door in a tunnel that loops back on itself.
#
# @param tunnel [Array<String>] one entry per chamber; the door is "door"
# @param start [Integer] the chamber you begin in
# @param limit [Integer] how many steps to try before giving up
# @return [Integer, nil] the number of steps, or nil if there's no door in reach
# @example
#   steps_to_exit(%w[crystal crystal door]) # => 2
def steps_to_exit(tunnel, start: 0, limit: 100)
  position = start
  steps = 0
  while steps <= limit
    return steps if tunnel.fetch(position) == "door"

    position = (position + 1) % tunnel.length
    steps += 1
  end
  nil
end
```

`lib/game.rb` gains the `take`, `drop`, `take_all`, and `inventory` handling shown above, along with `require_relative "backpack"` and `@backpack = Backpack.new` in `initialize`.

## In the wild

- `Array#each`, `#each_with_index`, `#include?`, and `#empty?` are among the most-used methods in all of Ruby.
- `Array#fetch` exists for the same reason `Hash#fetch` does: when "missing" is a mistake, you want to be told. Rails uses `fetch` extensively for configuration.
- "Don't change a collection while iterating over it" is a rule you'll meet again in every language, and `dup` is Ruby's quick answer.
- Wrapping positions with `%` is how ring buffers, clock arithmetic, and round-robin schedulers work.

## Loot (what you learned)

- Arrays: `[]`, `<<`, `push`, `pop`, `shift`, `delete`, `include?`, `join`, `first`, `last`, `size`
- Only `nil` and `false` are falsy in Ruby, and an empty array is truthy, so use `empty?`
- `each` runs a block for every item, and a block parameter is a local variable that holds the current item
- `Array#delete` returns the item, or `nil` if it wasn't there
- A default argument is evaluated fresh on each call, so `items: []` is safe in Ruby
- Never change an array while looping over it. Loop over a `dup`
- `while` repeats while a condition holds, and every `while` needs a way to end
- `%` wraps numbers around a range
- `nil` means "nothing found," and `be_nil` checks for it
- Keyword arguments can have defaults, and a missing required one raises `ArgumentError`
- `fetch` on an array raises where `[]` returns `nil`

## Side quests

- **A heavy load.** The backpack can only hold five items. Make `add` return `false` when it's full and `true` when the item was added. Write the failing spec first.
- **A numbered list.** Narrate the backpack as `1. rope`, `2. torch`. Hint: `each_with_index`, or `map.with_index(1)`.
- **A shorter tunnel loop.** Rewrite `steps_to_exit` using `limit.times` or `(0..limit).each` instead of a `while`. Do the specs still pass? Which version reads better to you?
- **Stuck forever.** Change `tunnel.fetch(position)` to `tunnel[position]` and run the wrap-around spec *before* adding the `%`. Ruby's `[]` returns `nil` past the end of an array, so what happens to the loop?
- **Stop the hang.** Wrap the infinite spec in `Timeout.timeout(2) { ... }` (`require "timeout"`) so a stuck loop fails after two seconds instead of freezing your terminal.
- **Drop all.** Add `drop all`. Do you hit the same bug as `take all`?
- **Put the tunnel in the world.** Make a crystal-tunnel room whose description changes with `steps_to_exit`. (In Unit 12, you'll learn a nicer way to build rooms.)

## Next quest

You pocket the rope, the torch, and the rusty key, and descend the spiral stairs. In the torchlight, the first thing you notice is that your items aren't just names. A rope weighs more than a key. A torch burns. If you're going to carry things sensibly, every item needs a name, a weight, and maybe more, all kept together in one place. And so do *you*: your strengths, your weaknesses, your hit points.

In **Unit 6**, you meet hashes in earnest, plus `Struct` and `Data`, and fill out the character sheet.

## Save your progress

When all specs are green, commit and tag it:

```bash
git add .
git commit -m "Add unit 5"
git tag unit-05-done
```

---

*Co-drafted with Claude, an AI assistant made by Anthropic. Edited, revised, and improved with natural, human intelligence.*
