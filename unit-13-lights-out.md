# Unit 13: Lights Out

*Concepts: the execute-around pattern, `yield` and its return value, toggling state and restoring it, `ensure`, `begin`/`rescue` basics, `raise_error`*

## The story so far

You step down into the cavern, and the dark closes over you like water. Your lantern, which has served you all the way down, flickers in the thick air, and the gems in the walls refuse to catch its light. A slow heat is rolling up from somewhere below. Somewhere down there is a cage, and the fire the royals have been feeding on.

You can't cross a cavern you can't see. But light is a funny thing in a game. Something has to be turned **on**, and then, no matter what happens (a fight, a fall, a bug), it has to be turned back **off**. A torch that burns forever, or one that goes out at the wrong moment, is a bug waiting to happen.

In this unit you'll learn a pattern that handles exactly that: running a chunk of code *in the middle* of some setup and cleanup.

## The quest log

By the end of this unit, these specs will pass:

- [ ] A torch is lit while a block of code runs, and the block's result is passed back
- [ ] The torch is put out again when the block finishes
- [ ] A torch that was already burning is still burning afterward
- [ ] The torch goes out even if the block raises an error
- [ ] A dark room can't be seen without light
- [ ] `search` lights the torch just long enough to look around
- [ ] The gem cavern is dark

## Before you start

Run `bundle exec rake`. Everything from Units 1 through 12 should be green. All new code goes in `lib/` and `spec/`.

## Part 1: The sandwich

Sometimes you have a chunk of code, and you want to run it *between* two other things: some setup before, and some cleanup after. Think of a sandwich: the bread is always the same, and only the filling changes. Ruby blocks are made for this. Try it in the console:

```ruby
def with_border
  puts "+--------+"
  result = yield
  puts "+--------+"
  result
end

with_border { puts "hello" }
```

```
+--------+
hello
+--------+
```

The method supplies the "bread" (the two border lines), and the **block** supplies the filling. A few details matter:

- `yield` runs the block, and its **return value** is whatever the block's last expression was. We capture it in `result` so the method can hand it back to the caller afterward.
- You can nest sandwiches, and it all works: `with_border { with_border { puts "hi" } }`.
- Method authors write the boilerplate once. Callers just write the interesting part.

This is called the **execute-around** pattern, and you'll find it all over Ruby. `File.open("notes.txt") { |file| ... }` is one: it opens the file, runs your block, and closes the file. `Benchmark.realtime { ... }` starts a clock, runs your block, and stops the clock.

## Part 2: A torch

Your game needs a torch that can be lit, and a way to light it just for the duration of a block of code. Start by writing the spec for the simplest case. Create `spec/torch_spec.rb`:

```ruby
require "torch"

RSpec.describe Torch do
  let(:torch) { Torch.new }

  it "starts unlit" do
    expect(torch).not_to be_lit
  end

  describe "#while_lit" do
    it "is lit while the block runs, and passes back the block's result" do
      result = torch.while_lit { torch.lit? ? "bright" : "dark" }

      expect(result).to eq("bright")
    end
  end
end
```

```
LoadError:
  cannot load such file -- torch
```

Create `lib/torch.rb`. A torch remembers whether it's lit, and `while_lit` takes a block:

```ruby
class Torch
  def initialize
    @lit = false
  end

  def lit?
    @lit
  end

  def while_lit
    @lit = true
    yield
  end
end
```

Run `bundle exec rake`. Green. But this torch never goes out. Add a spec that says so:

```ruby
    it "puts the torch out again afterward" do
      torch.while_lit { }

      expect(torch).not_to be_lit
    end
```

```
       expected `#<Torch:0x... @lit=true>.lit?` to be falsey, got true
```

The method needs "after" bread. And remember: it must still return the block's result. So capture it first:

```ruby
  def while_lit
    @lit = true
    result = yield
    @lit = false
    result
  end
```

Green. Now the sneaky case. What if the torch was **already burning** when `while_lit` began? Putting it out afterward would be wrong: a method that borrows something must give it back *the way it found it*. Add a spec:

```ruby
    it "leaves a torch that was already burning still burning" do
      torch.light

      torch.while_lit { }

      expect(torch).to be_lit
    end
```

```
NoMethodError:
  undefined method 'light' for an instance of Torch
```

Add the two methods the player will want anyway:

```ruby
  def light
    @lit = true
  end

  def douse
    @lit = false
  end
```

Now the spec fails properly:

```
       expected `#<Torch:0x... @lit=false>.lit?` to be truthy, got false
```

The fix is to **remember the old state** and restore *that*, instead of always going back to unlit. This is called a **toggle-around**:

```ruby
  def while_lit
    was_lit = @lit
    @lit = true
    result = yield
    @lit = was_lit
    result
  end
```

Green.

## Part 3: When the filling goes wrong

Everything works as long as the block behaves. But blocks are written by other people (or by you, on a bad day), and sometimes they **raise an error**. What happens to our torch then? Write the spec:

```ruby
    it "puts the torch back even when the block fails" do
      expect { torch.while_lit { raise "the wind!" } }.to raise_error("the wind!")

      expect(torch).not_to be_lit
    end
```

`raise "the wind!"` creates an error on purpose. And `raise_error("the wind!")` checks that the code inside the `expect` block raises an error with that message. (You saw `raise_error` in Unit 12, and Unit 14 covers it fully.)

```
       expected `#<Torch:0x... @lit=true>.lit?` to be falsey, got true
```

The first part of the spec passed (the error did happen), but the torch is **still lit**. When the block raised, Ruby abandoned `while_lit` right at the `yield`. Everything after it, including `@lit = was_lit`, was skipped. This is the bug that makes execute-around methods dangerous, and exactly what this pattern is built to prevent.

The tool Ruby gives you is **`ensure`**. Code in an `ensure` clause is run **no matter how the method ends**: normally, with an error, or with a `return` from inside the block.

```ruby
  def while_lit
    was_lit = @lit
    @lit = true
    yield
  ensure
    @lit = was_lit
  end
```

Run `bundle exec rake`. All green. Notice a couple of things:

- The method has no `begin`. A `def` can carry its own `ensure` (and `rescue`) clauses.
- We no longer capture `result`. The value of a method is the value of its last *normal* expression, which is the `yield`, so the block's result is still passed back. The value of an `ensure` clause is thrown away.
- If the block raises, the torch is restored *and* the error continues to the caller. `ensure` cleans up, but it doesn't swallow errors. (Swallowing is the job of `rescue`, which is next unit's business.)

Here's the whole pattern in miniature, which you'll be able to recognize anywhere:

```ruby
def with_something
  old = get_current_state
  set_new_state
  yield
ensure
  restore(old)
end
```

## Part 4: Darkness

Now put it in the game. Rooms can be dark. Add specs to `spec/room_spec.rb`:

```ruby
  it "is not dark unless it's made dark" do
    expect(courtyard).not_to be_dark
    expect(Room.new("cavern", dark: true)).to be_dark
  end
```

```
ArgumentError:
  unknown keyword: :dark
```

In `lib/room.rb`, add the keyword and a reader method:

```ruby
  def initialize(name, items: [], monsters: [], dark: false)
    @name = name
    @items = items
    @encounter = Encounter.new(monsters)
    @dark = dark
    @exits = {}
    @locks = {}
    yield self if block_given?
  end

  def dark?
    @dark
  end
```

Also let `WorldBuilder#room` pass the keyword along. Add a spec to `spec/world_builder_spec.rb`:

```ruby
  it "builds dark rooms" do
    start = WorldBuilder.build do
      room :cave, "cave", dark: true
    end

    expect(start).to be_dark
  end
```

And in `lib/world_builder.rb`:

```ruby
  def room(key, name, items: [], monsters: [], dark: false, &block)
    built = Room.new(name, items: items, monsters: monsters, dark: dark, &block)
```

Finally, make the cavern dark in `lib/world.rb`:

```ruby
    room :cavern, "gem cavern", dark: true
```

Run `bundle exec rake`. Green.

### Seeing in the dark

Add a group to `spec/game_spec.rb`:

```ruby
  describe "darkness" do
    let(:cavern) { Room.new("gem cavern", dark: true) }
    let(:hero) { Character.new(name: "Wren") }
    let(:game) { Game.new(cavern, hero: hero) }

    it "keeps a dark room hidden" do
      expect(game.handle("look")).to eq("It is pitch dark. Perhaps you could search by torchlight.")
    end

    it "needs a torch to search" do
      expect(game.handle("search")).to eq("You have nothing to light the way with.")
    end

    it "shows the room while you search with a torch" do
      hero.backpack.add("torch")

      expect(game.handle("search")).to include("You stand in the Gem Cavern.")
    end

    it "goes dark again once the search is over" do
      hero.backpack.add("torch")

      game.handle("search")

      expect(game.handle("look")).to eq("It is pitch dark. Perhaps you could search by torchlight.")
    end

    it "searches a lit room like any other look" do
      courtyard = Room.new("courtyard")
      game = Game.new(courtyard, hero: hero)
      hero.backpack.add("torch")

      expect(game.handle("search")).to eq(game.handle("look"))
    end
  end
```

```
       expected: "It is pitch dark. Perhaps you could search by torchlight."
            got: "You stand in the Gem Cavern. Exits: ."
```

(Yes, `Exits: .` again. The Unit 2 "no way out" side quest is still waiting for you.) In `lib/game.rb`, add `require_relative "torch"`, create a torch in `initialize` (`@torch = Torch.new`), and update `look`. A dark room is only visible while the torch is lit:

```ruby
  def look
    return "It is pitch dark. Perhaps you could search by torchlight." if @room.dark? && !@torch.lit?

    text = @room.describe
    text += "\nYou see: #{@room.items.join(", ")}." unless @room.items.empty?
    text += "\n#{describe_lurkers(@room.encounter.map(&:name))}" unless @room.encounter.over?
    text
  end
```

Add the command and its method:

```ruby
    when "search"
      search
```

```ruby
  def search
    return "You have nothing to light the way with." unless @hero.backpack.include?("torch")

    @torch.while_lit { look }
  end
```

Look at how small `search` is. It's the toggle-around in action: the torch is lit *only* while `look` runs, and `look` is where the torch is checked. The torch is restored to however it was, so after the search the room goes dark again. Run `bundle exec rake`. All green.

### A walkthrough

Finish with a walkthrough that goes all the way down. Add to `spec/walkthrough_spec.rb`:

```ruby
  it "searches the dark cavern by torchlight" do
    commands = [
      "go north", "go east", "take torch", "pick down", "go down", "go down",
      "look", "search", "look", "quit"
    ]
    input = StringIO.new(commands.join("\n") + "\n")
    output = StringIO.new
    game = Game.new(build_world, roller: loaded_dice(20), input: input, output: output)

    game.run

    expect(output.string.scan("It is pitch dark.").size).to eq(3)
    expect(output.string).to include("You stand in the Gem Cavern.")
  end
```

You arrive in the dark (1), `look` is dark (2), `search` shows the room, and the next `look` is dark again (3). Green.

## Run the game

```bash
ruby bin/adventure
```

```
> go down
You stand in the Crystal Tunnel. Exits: up, down.
A goblin and a giant rat lurk here.
> go down
It is pitch dark. Perhaps you could search by torchlight.
> search
You stand in the Gem Cavern. Exit: up.
> look
It is pitch dark. Perhaps you could search by torchlight.
```

(Make sure you took the torch from the storeroom first.)

## Final code

`lib/torch.rb`:

```ruby
# A torch that can be lit, or lit for just a while.
class Torch
  def initialize
    @lit = false
  end

  # @return [Boolean]
  def lit?
    @lit
  end

  def light
    @lit = true
  end

  def douse
    @lit = false
  end

  # Lights the torch for the duration of the block, then puts it back
  # exactly as it was, even if the block raises an error.
  #
  # @yield runs while the torch is lit
  # @return whatever the block returns
  def while_lit
    was_lit = @lit
    @lit = true
    yield
  ensure
    @lit = was_lit
  end
end
```

## In the wild

- **`File.open` with a block** opens a file, runs your block, and closes the file with an `ensure`, even if your block raises. You'll use it in Unit 15.
- **`Dir.chdir(path) { ... }`** changes the working directory for the duration of a block, then changes back.
- **`Mutex#synchronize { ... }`** locks a resource while your block runs, then unlocks it.
- **`Timeout.timeout(5) { ... }`** gives a block five seconds to finish.
- **Rails' `transaction do ... end`** begins a database transaction, commits it if the block succeeds, and rolls it back if the block raises.
- **RSpec's own `output` matcher.** When you write `expect { puts "hi" }.to output("hi\n").to_stdout`, RSpec replaces `$stdout` with a `StringIO` for the duration of your block, and puts it back afterward. That's a toggle-around.

## Loot (what you learned)

- **Execute around:** write the setup and cleanup once in a method, and let callers supply the part in the middle
- `yield` returns the block's value, so a wrapper can pass a result back
- **Toggle around:** remember the old state, set the new one, and restore the *old* one (not a hard-coded default)
- A block that raises skips everything after the `yield`, which would leave state changed
- **`ensure`** runs no matter how a method ends, and it doesn't swallow errors
- A `def` can have its own `ensure` clause, with no `begin` needed
- The value of the method is the last normal expression, not the `ensure` clause
- A tiny method on top of a well-built wrapper (`search`) can be very short

## Side quests

- **Capture the output.** Write `capture_output { ... }` that swaps `$stdout` for a `StringIO`, runs the block, restores `$stdout` (with `ensure`!), and returns what was printed. Use it to spec a method that calls `puts`.
- **A burning torch.** Add `light torch` and `douse torch` commands. What does `search` do if the torch is already burning?
- **Torches burn out.** Give the torch `fuel` that goes down once per command while it's lit, and puts the torch out at zero. Which of your specs change?
- **Put it back.** Write a spec proving `while_lit` restores the torch even when the block exits early with `break` or `return` (hint: wrap it in a method, or use `loop`).
- **A different bread.** Write `silently { ... }`, which turns the game's `output` into a throwaway `StringIO` while a block runs, for testing without noise. Does it need to be in the game, or somewhere else?
- **A timed search.** Use `Benchmark.realtime` (`require "benchmark"`) to time how long `search` takes. How would you write your own `time_it(label) { ... }` in six lines?

## Next quest

The cavern is a quiet, hot place full of crystal. In the torchlight, the walls are clusters of raw gems, but the real find is a little desk bolted to the rock: a ledge with a bottle of ink, a quill, and a stack of blank parchment. Someone, once, kept a ledger here.

Something about this place feels like the last stop before a point of no return. If things go badly, someone should know what you did.

But first, there's the matter of everything that can go wrong. Reaching for an item you don't have. Rolling a die with no faces. A misspelled word buried in the map. In **Unit 14**, you'll learn what code should do when the answer is "that's not allowed": `raise`, `rescue`, your own kinds of error, and how to test for failure on purpose.

## Save your progress

When all specs are green, commit and tag it:

```bash
git add .
git commit -m "Add unit 13"
git tag unit-13-done
```

---

*Co-drafted with Claude, an AI assistant made by Anthropic. Edited, revised, and improved with natural, human intelligence.*
