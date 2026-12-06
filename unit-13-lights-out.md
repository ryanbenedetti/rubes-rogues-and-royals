# Unit 13: Lights Out

*Concepts: the execute-around pattern, `ensure`, toggle-around, blocks for resource safety, `require` vs `require_relative` (or: why `require` works in specs)*

## The story so far

The crystal tunnel ends, and you step into a cavern where the walls are dull black stone. Your lantern gives out a last sputter and dies. Without light, you cannot see your own hand, let alone an exit—and you can hear something breathing in the dark, waiting for you to stumble.

You have a torch in your backpack. Lighting it lets you search the cavern, read inscriptions, and spot hidden doors. When you're done, it goes out—or back in the pack—so it doesn't burn away while you're standing still.

The catch is what happens if something goes wrong *while* the torch is lit. If an error interrupts your search, a careless program forgets to put the torch away, leaving it burning until nothing is left. Ruby has a pattern specifically for guaranteeing that cleanup always happens, even when things blow up.

## The quest log

By the end of this unit, these specs will pass:

- [ ] A torch starts unlit, with turns of fuel
- [ ] `torch.lit do ... end` lights the torch for the block, yields, and puts it out afterward
- [ ] Each use burns a turn of fuel, and an empty torch refuses to light
- [ ] Even if the block raises an error, the torch is still put out afterward
- [ ] A dark room refuses to describe its exits until you have light
- [ ] `search` uses the torch for one turn, reveals the dark room, and leaves the torch unlit again

## Before you start

Run `bundle exec rake`. Everything from Units 1 through 12 should be green. All new code goes in `lib/` and `spec/`.

## Part 1: A torch that always goes out

Think about how you want to use a torch:

```ruby
torch.lit do
  # inside here, torch.lit? is true
end
# out here, torch.lit? is false — always
```

Notice the shape. You don't call `torch.light`, do your work, and remember to call `torch.extinguish`. You hand the work to `torch.lit` as a block, and `torch` brackets it: *set up, yield, tear down*. That's called the **execute-around** pattern (and when it flips a state on and off, **toggle-around**).

### Write the spec first

Create `spec/torch_spec.rb`:

```ruby
require "torch"

RSpec.describe Torch do
  let(:torch) { Torch.new(fuel: 3) }

  it "starts unlit with the fuel it was given" do
    expect(torch).not_to be_lit
    expect(torch.fuel).to eq(3)
  end

  it "is lit inside the block, and unlit again afterward" do
    inside = nil
    torch.lit do
      inside = torch.lit?
    end

    expect(inside).to be(true)
    expect(torch).not_to be_lit
  end

  it "returns whatever the block returned" do
    expect(torch.lit { "a hidden door" }).to eq("a hidden door")
  end

  it "burns one turn of fuel each time it is lit" do
    torch.lit { }
    torch.lit { }

    expect(torch.fuel).to eq(1)
  end
end
```

```
LoadError:
  cannot load such file -- torch
```

Create `lib/torch.rb`:

```ruby
class Torch
  attr_reader :fuel

  def initialize(fuel: 5)
    @fuel = fuel
    @lit = false
  end

  def lit?
    @lit
  end

  def lit
    @fuel -= 1
    @lit = true
    result = yield
    @lit = false
    result
  end
end
```

Run `bundle exec rake`. All four examples pass. Notice `result = yield` and `result` at the end: a block method should almost always pass the block's return value back to the caller, just like `File.open` and `Dir.chdir` do in Ruby's standard library.

### When the fuel runs out

What if `@fuel` is already zero? Add a spec:

```ruby
  it "does not light when out of fuel" do
    empty = Torch.new(fuel: 0)
    inside = nil

    result = empty.lit { inside = empty.lit? }

    expect(inside).to be_nil
    expect(result).to be_nil
    expect(empty).not_to be_lit
  end
```

If there's no fuel, `lit` shouldn't run the block at all, and shouldn't make `@fuel` negative. Guard the top of `lit`:

```ruby
  def lit
    return nil if @fuel.zero?

    @fuel -= 1
    @lit = true
    result = yield
    @lit = false
    result
  end
```

Run `bundle exec rake`. Green.

### The accident in the dark

Now the whole point of the pattern. What if the code *inside* the block raises an error? Add the spec:

```ruby
  it "still goes out if something goes wrong inside the block" do
    expect do
      torch.lit { raise "trip over a stalagmite" }
    end.to raise_error("trip over a stalagmite")

    expect(torch).not_to be_lit
  end
```

`raise` throws an error (Unit 14 looks closely at errors). Run `bundle exec rake`:

```
       expected `#<Torch:0x000... @fuel=2, @lit=true>.lit?` to be falsey, got true
```

The torch is stuck on. When `yield` raised, Ruby jumped straight out of `lit`, skipping `@lit = false`. The fuel is spent and the torch is still burning.

Ruby has a keyword made for this: **`ensure`**. Any code in an `ensure` block runs **no matter how the method leaves**—whether it returns normally, hits an early `return`, or blows up with an exception.

```ruby
  def lit
    return nil if @fuel.zero?

    @fuel -= 1
    @lit = true
    yield
  ensure
    @lit = false
  end
```

Look how much cleaner that is too. You don't even have to save `result` anymore: `yield` is the last expression before `ensure`, so its value is what `lit` returns, and `ensure` runs after it without changing the return value. Run `bundle exec rake`. Green.

### Try breaking `ensure`

Open `irb` (`bundle exec irb -Itorch -rtorch`, or `bundle exec irb -Ilib -rtorch`) and test what `ensure` survives:

```ruby
torch = Torch.new(fuel: 3)

def peek(torch)
  torch.lit do
    return "left early!"
  end
end

peek(torch)     # => "left early!"
torch.lit?      # => false
```

Even a `return` from inside the block runs `ensure` on the way out. That's why Rubyists reach for execute-around whenever something must be closed, unlocked, reset, or put back.

## Part 2: Dark rooms

Now give the torch something to illuminate. A room can be **dark**. In the dark, `describe` won't tell you the exits—you can't see them—unless you pass `lit: true`.

### Write the spec first

Add to `spec/room_spec.rb`:

```ruby
  it "is lit by default, and can be made dark" do
    expect(courtyard).not_to be_dark

    cavern = Room.new("gem cavern", dark: true)
    expect(cavern).to be_dark
  end

  it "hides its exits when dark, unless a light is shone" do
    cavern = Room.new("gem cavern", dark: true)
    courtyard.connect(:east, cavern)

    expect(cavern.describe).to eq("You stand in the Gem Cavern. It is pitch dark.")
    expect(cavern.describe(lit: true)).to eq("You stand in the Gem Cavern. Exit: west.")
  end
```

(Note: if you didn't do Unit 2's "No way out" side quest, your `describe_room` produces `"Exits: ."` for an empty exits array, which doesn't affect this spec because `cavern` has an exit west.)

Run it. `ArgumentError: unknown keyword: :dark`. Update `lib/room.rb`:

```ruby
  def initialize(name, items: [], monsters: [], dark: false)
    @name = name
    @items = items
    @encounter = Encounter.new(monsters)
    @exits = {}
    @locks = {}
    @dark = dark
    yield self if block_given?
  end

  def dark?
    @dark
  end

  def describe(lit: false)
    return describe_room(@name, []) if dark? && !lit

    describe_room(@name, exits)
  end
```

Wait—look closely at that first line of `describe`. If `dark? && !lit`, calling `describe_room(@name, [])` would say `"There is no way out."`, not `"It is pitch dark."` Catching that *before* running the spec is good, and watching the spec catch it is even better. Return the dark message directly:

```ruby
  def describe(lit: false)
    return "You stand in the #{title}. It is pitch dark." if dark? && !lit

    describe_room(@name, exits)
  end
```

That needs `title`, which `describe_room` currently computes on its own. Pull a small helper out of `lib/narrator.rb` so both can use it:

```ruby
def titleize(name)
  name.split.map(&:capitalize).join(" ")
end
```

Use `titleize(name)` in `describe_room` and `titleize(@name)` in `Room#describe`. Run `bundle exec rake`. Green.

### Let `WorldBuilder` mark a room dark

In `lib/world_builder.rb`, forward `dark:` to `Room.new`:

```ruby
  def room(key, name, items: [], monsters: [], dark: false, &block)
    built = Room.new(name, items: items, monsters: monsters, dark: dark, &block)
    @rooms[key] = built
    @start_room ||= built
    built
  end
```

And add a quick spec in `spec/world_builder_spec.rb`:

```ruby
  it "can mark a room as dark" do
    start = WorldBuilder.build do
      room :cavern, "gem cavern", dark: true
    end

    expect(start).to be_dark
  end
```

Green.

## Part 3: Searching in the dark

Now put it in the game. Make the gem cavern in `lib/world.rb` dark, and put a clue (a `"silver ring"` or `"key"` or a new item—let's put `"rope"` or keep it simple and put a `"torch"` or check what's in `ITEMS`: `"key"` is in `ITEMS`) in it. Even better: let's add `"crystal shard"` to `ITEMS` in `lib/items.rb` (`"crystal shard" => Item.new("crystal shard", 1)`), and hide one in the gem cavern!

In `lib/world.rb`:

```ruby
    room :cavern, "gem cavern", items: ["crystal shard"], dark: true
```

In a dark room:
- `look` shows `"You stand in the Gem Cavern. It is pitch dark."`—no exits, no items, no lurkers. You can't see any of them.
- `search` lights your torch for the duration of the search (if you're carrying `"torch"` and it has fuel), shows you the lit room (including items and lurkers), and puts the torch out again.
- In a room that isn't dark, `search` just looks around without wasting fuel.

### Write the specs first

Add a nested group to `spec/game_spec.rb`:

```ruby
  describe "in the dark" do
    let(:cavern) { Room.new("gem cavern", items: ["crystal shard"], dark: true) }
    let(:tunnel) { Room.new("crystal tunnel") }
    let(:wren) { Character.new(name: "Wren") }
    let(:game) { Game.new(cavern, hero: wren) }

    before do
      tunnel.connect(:east, cavern)
    end

    it "shows nothing in a dark room when you look" do
      expect(game.handle("look")).to eq("You stand in the Gem Cavern. It is pitch dark.")
    end

    it "refuses to search when you have no torch" do
      expect(game.handle("search")).to eq("It is too dark to search without a torch.")
    end

    it "illuminates the room when you search with a torch, and puts the torch out afterward" do
      wren.backpack.add("torch")

      reply = game.handle("search")

      expect(reply).to include("You stand in the Gem Cavern. Exit: west.")
      expect(reply).to include("You see: crystal shard.")
      expect(game.torch).not_to be_lit
      expect(game.torch.fuel).to eq(4)
    end

    it "says so when the torch has burned out" do
      wren.backpack.add("torch")
      drained = Game.new(cavern, hero: wren, torch: Torch.new(fuel: 0))

      expect(drained.handle("search")).to eq("Your torch is spent.")
    end

    it "does not waste fuel searching a lit room" do
      wren.backpack.add("torch")
      lit_game = Game.new(tunnel, hero: wren)

      expect(lit_game.handle("search")).to include("You stand in the Crystal Tunnel.")
      expect(lit_game.torch.fuel).to eq(5)
    end
  end
```

Run the specs and follow the failures. In `lib/game.rb`, require `torch`, give `Game` a `torch:` keyword argument (defaulting to `Torch.new`) with an `attr_reader :torch`, pass `lit:` through `look`, and add `search`:

```ruby
require_relative "character"
require_relative "checks"
require_relative "loot"
require_relative "monster"
require_relative "torch"

class Game
  DEFAULT_ABILITIES = { strength: 8, dexterity: 14, wits: 12 }.freeze

  attr_reader :torch

  def initialize(start_room,
                 hero: Character.new(name: "Wren", abilities: DEFAULT_ABILITIES),
                 roller: method(:roll_die),
                 torch: Torch.new,
                 input: $stdin, output: $stdout)
    @room = start_room
    @hero = hero
    @roller = roller
    @torch = torch
    @input = input
    @output = output
    @finished = false
  end
```

In `handle`:

```ruby
    when "search"
      search
```

And in `private`:

```ruby
  def look(lit: false)
    return @room.describe if @room.dark? && !lit

    text = @room.describe(lit: lit)
    text += "\nYou see: #{@room.items.join(", ")}." unless @room.items.empty?
    text += "\n#{describe_lurkers(@room.encounter.map(&:name))}" unless @room.encounter.over?
    text
  end

  def search
    return look unless @room.dark?
    return "It is too dark to search without a torch." unless @hero.backpack.include?("torch")
    return "Your torch is spent." if @torch.fuel.zero?

    @torch.lit { look(lit: true) }
  end
```

Look at `@torch.lit { look(lit: true) }`. The torch lights, `look(lit: true)` runs and returns the full description of the cavern, and `ensure` puts the torch out before `search` returns that string. If `look` ever crashed, the torch would still go out.

Update the walkthrough in `spec/walkthrough_spec.rb` (or add a new example) so entering the gem cavern and searching is covered:

```ruby
  it "searches the dark gem cavern with a torch" do
    commands = "go north\ngo east\ntake torch\npick down\ngo down\ngo east\nlook\nsearch\nquit\n"
    input = StringIO.new(commands)
    output = StringIO.new
    game = Game.new(build_world, roller: loaded_dice(20), input: input, output: output)

    game.run

    expect(output.string).to include("You stand in the Gem Cavern. It is pitch dark.")
    expect(output.string).to include("You see: crystal shard.")
  end
```

Run `bundle exec rake`. All green.

## Run the game

```bash
ruby bin/adventure
```

```
> go north
> go east
> take torch
You take the torch.
> pick down
You roll 17 +2 = 19 against 15. Click! The lock gives way.
> go down
> go east
You stand in the Gem Cavern. It is pitch dark.
> search
You stand in the Gem Cavern. Exit: west.
You see: crystal shard.
> look
You stand in the Gem Cavern. It is pitch dark.
```

The torch flared, showed you the exit and the crystal shard, and went right back out.

## Final code

`lib/torch.rb`:

```ruby
# A light source with limited fuel.
#
# Use {#lit} with a block so the torch is guaranteed to go out afterward,
# even if something inside the block raises an error.
class Torch
  attr_reader :fuel

  def initialize(fuel: 5)
    @fuel = fuel
    @lit = false
  end

  def lit?
    @lit
  end

  # Lights the torch for the duration of the block, spending one turn of fuel.
  # Does nothing and returns nil if the torch is out of fuel.
  def lit
    return nil if @fuel.zero?

    @fuel -= 1
    @lit = true
    yield
  ensure
    @lit = false
  end
end
```

## In the wild

- **`File.open("notes.txt") { |file| ... }`** is the most famous execute-around method in Ruby. It opens the file, yields it to your block, and closes it in an `ensure` clause so you never leak an open file handle. (You'll use it in Unit 15.)
- **Database transactions** (`ActiveRecord::Base.transaction do ... end`) open a transaction, yield, commit if the block finishes, and roll back in `ensure` / `rescue` if anything raises.
- **Temporary settings** in tests (`around` hooks in RSpec, `Timecop.travel`, `Dir.chdir(tmp) do ... end`) all use toggle-around with `ensure`: change a setting, yield, restore it no matter what.

## Loot (what you learned)

- The **execute-around** pattern brackets a block with setup before `yield` and cleanup after
- `ensure` runs its code however a method exits—normal return, early `return`, or an exception
- A block-accepting method should return what `yield` returned
- Toggle-around flips state on for the block and guarantees it flips back off afterward
- Default keyword arguments (`lit: false`, `dark: false`) let you add new behavior to existing methods without breaking a single old caller

## Side quests

- **Look while lit.** Right now, `take crystal shard` in the dark still works even if you haven't searched. Make `take` in a dark room say `"It is too dark to see anything to take."` unless you light the torch (or add a `light` command that stays lit for a turn). Write the specs first.
- **A fuel warning.** When `@fuel` drops to `1` after a search, append `"Your torch sputters—only one turn of fuel remains."` to the reply.
- **Refuel.** Add `"oil flask"` to `ITEMS`, and a `refuel` command that adds 3 turns to the torch and consumes the flask.
- **Why not `begin ... end`?** Notice that `def lit ... ensure ... end` didn't need a `begin` keyword. In Ruby, a method body *is* an implicit `begin` block. Test this in `irb` with a small method.

## Next quest

The crystal shard is cold in your hand, and carved with a ward you don't recognize. Deeper in the cavern, a heavy iron door stands half-ajar, and from behind it comes a rhythmic, metallic clank—and a low, ragged breath. Tazm is close.

So far, when something wrong happens in your game—a bad direction, an empty torch, a missing item—you've handled it with `nil` or a polite string. That works for expected player mistakes. It doesn't work when a map file is corrupt, an item isn't in the catalog, or a rule is broken by the programmer. In **Unit 14**, you'll learn when to `raise`, when to `rescue`, how to build your own **exception hierarchy**, and why failing early saves hours of debugging.

## Save your progress

When all specs are green, commit and tag it:

```bash
git add .
git commit -m "Add unit 13"
git tag unit-13-done
```

---

*Co-drafted with Claude, an AI assistant made by Anthropic. Edited, revised, and improved with natural, human intelligence.*
