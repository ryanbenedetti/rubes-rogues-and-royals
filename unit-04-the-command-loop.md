# Unit 4: The Command Loop

*Concepts: `case`/`when`, `split` and multiple assignment, `gets`, `nil`, `until`, keyword arguments, `StringIO`, injected input and output, `private`*

## The story so far

The great hall is lit by a hundred candles. Between you and the far door stands a guard captain with his back turned, arguing with a cook about a missing ham. You have a moment, but only if you choose your next move well.

Until now, you decided the route and the program followed it. That's a movie, not a game. A game waits for you to *do* something. In this unit, the player types a command, the game responds, and the loop goes around again.

Reading from the keyboard sounds untestable, since specs can't type. But there's a trick: the game won't read from the keyboard at all. It will read from whatever it's **handed**. In real play that's the keyboard. In a spec, it's a pretend keyboard.

## The quest log

By the end of this unit, these specs will pass:

- [ ] `look` describes the room you're in
- [ ] `go north` moves you through the exit and describes where you land
- [ ] `go west` with no exit that way says so, and doesn't move you
- [ ] An unknown command gets a helpful reply
- [ ] A blank line gets a gentle nudge
- [ ] `quit` ends the game politely
- [ ] A whole scripted walkthrough, fed in as text, produces the right transcript
- [ ] The game ends cleanly when the input runs out

## Before you start

Run `bundle exec rake`. Everything from Units 1 through 3 should be green. All new code goes in `lib/` and `spec/`.

## Part 1: Handling a command

### The shape of the design

We'll split the work in two:

- **`handle(command)`** takes one line of text and *returns* the reply as a string. It never touches the keyboard or the screen, so it's easy to spec.
- **`run`** is the loop: read a line, call `handle`, print the reply, repeat. It's the only part that deals with input and output.

Keep the thinking in `handle` and the plumbing in `run`. It's one of the most useful designs in this book.

### Write the spec first

Create `spec/game_spec.rb`:

```ruby
require "game"
require "world"

RSpec.describe Game do
  let(:game) { Game.new(build_world) }

  it "describes the room when you look" do
    expect(game.handle("look")).to eq("You stand in the Castle Gate. Exit: north.")
  end
end
```

```
LoadError:
  cannot load such file -- game
```

Create `lib/game.rb` with an empty class:

```ruby
class Game
end
```

```
ArgumentError:
  wrong number of arguments (given 1, expected 0)
```

You've seen this one before. The game needs to know which room it starts in, so give it an `initialize`:

```ruby
class Game
  def initialize(start_room)
    @room = start_room
  end
end
```

```
NoMethodError:
  undefined method 'handle' for an instance of Game
```

Add the smallest `handle` that could pass:

```ruby
  def handle(command)
    @room.describe
  end
```

Green. It ignores the command, which is exactly why we need a second spec.

### Triangulate: moving

```ruby
  it "moves you through an exit" do
    expect(game.handle("go north")).to start_with("You stand in the Courtyard.")
  end
```

`start_with` passes if the string begins with the given text. (It's handy when you care about the beginning of a reply and not every word.)

```
       expected "You stand in the Castle Gate. Exit: north." to start with "You stand in the Courtyard."
```

Now the game must understand **two parts**: a verb (`go`) and a noun (`north`). Strings have a method for breaking text apart. `split(/\s+/, 2)` splits on one or more whitespace characters, into **at most two** pieces:

```ruby
"go north".split(/\s+/, 2)        # => ["go", "north"]
"go   north".split(/\s+/, 2)      # => ["go", "north"]
"look".split(/\s+/, 2)            # => ["look"]
"take rusty key".split(/\s+/, 2)  # => ["take", "rusty key"]
```

The limit of 2 matters. It keeps everything after the first word together, which will help when items have two-word names. And Ruby lets you pull an array apart into separate variables in one line, called **multiple assignment**:

```ruby
verb, noun = "go north".split(/\s+/, 2)
verb   # => "go"
noun   # => "north"

verb, noun = "look".split(/\s+/, 2)
noun   # => nil   (there was nothing to put in it)
```

Now you can branch on the verb with a `case` statement. It compares one value against a list of `when` choices:

```ruby
  def handle(command)
    verb, noun = command.split(/\s+/, 2)

    case verb
    when "look"
      @room.describe
    when "go"
      @room = @room.go(noun.to_sym)
      @room.describe
    end
  end
```

`noun.to_sym` converts the player's string `"north"` into the symbol `:north` that rooms use for their exits. Run `bundle exec rake`. Green.

### The way that isn't there

Add the next spec:

```ruby
  it "tells you when there is no exit that way" do
    expect(game.handle("go west")).to eq("You can't go that way.")
  end
```

```
NoMethodError:
  undefined method 'describe' for nil
```

You've met this error again, and you'll meet it a hundred more times. A room's `go` returned `nil` (no exit west), we stored that `nil` as the current room, and then called `describe` on `nil`. The fix is to check before we move:

```ruby
    when "go"
      destination = @room.go(noun.to_sym)
      return "You can't go that way." if destination.nil?

      @room = destination
      @room.describe
```

`return ... if condition` leaves the method early. Run `bundle exec rake`. Green. And because we only update `@room` after the check, a failed move doesn't strand you nowhere.

### Unknown commands

```ruby
  it "doesn't understand nonsense" do
    expect(game.handle("dance")).to eq("I don't understand 'dance'.")
  end
```

```
       expected: "I don't understand 'dance'."
            got: nil
```

A `case` with no matching `when` returns `nil`. Add an `else`, which catches everything the other branches didn't:

```ruby
    else
      "I don't understand '#{verb}'."
    end
```

### The blank line

What if the player just presses Enter?

```ruby
  it "nudges you when you type nothing" do
    expect(game.handle("")).to eq("Say something.")
  end
```

```
       expected: "Say something."
            got: "I don't understand ''."
```

`"".split(/\s+/, 2)` is an empty array, so `verb` is `nil`. You can match `nil` in a `when` just like anything else. Put it *before* `else`:

```ruby
    when nil
      "Say something."
```

### Be forgiving

Players type `LOOK`, `  go north  `, and `Go   North`. Add a spec that insists the game copes:

```ruby
  it "ignores capital letters and extra spaces" do
    expect(game.handle("  GO   North ")).to start_with("You stand in the Courtyard.")
  end
```

```
       expected "I don't understand 'GO'." to start with "You stand in the Courtyard."
```

The game compares `"GO"` to `"go"` and finds no match. Lowercase the text before splitting:

```ruby
    verb, noun = command.downcase.split(/\s+/, 2)
```

Run it again. One failure is fixed, but another appears:

```
       expected "You can't go that way." to start with "You stand in the Courtyard."
```

Leading spaces turned into an empty first element before `"go"`. `strip` removes whitespace from both ends. Chain the two methods before splitting:

```ruby
    verb, noun = command.strip.downcase.split(/\s+/, 2)
```

Run `bundle exec rake`. All green.

### Quitting

```ruby
  it "says goodbye and finishes when you quit" do
    expect(game).not_to be_finished
    expect(game.handle("quit")).to eq("Farewell, hero.")
    expect(game).to be_finished
  end
```

RSpec turns `be_finished` into a call to `finished?`. A method ending in `?` is a Ruby convention for "yes or no" questions. The game needs to remember whether it's over:

```ruby
  def initialize(start_room)
    @room = start_room
    @finished = false
  end

  def finished?
    @finished
  end
```

And a new branch in `handle`. Both `quit` and `exit` should work, and `when` accepts more than one choice:

```ruby
    when "quit", "exit"
      @finished = true
      "Farewell, hero."
```

Run `bundle exec rake`. Green. `handle` is working. Here it is, tidied into private helpers so the `case` reads like a table of contents:

```ruby
class Game
  def initialize(start_room)
    @room = start_room
    @finished = false
  end

  def finished?
    @finished
  end

  def handle(command)
    verb, noun = command.strip.downcase.split(/\s+/, 2)

    case verb
    when "look"
      look
    when "go"
      go(noun)
    when "quit", "exit"
      quit
    when nil
      "Say something."
    else
      "I don't understand '#{verb}'."
    end
  end

  private

  def look
    @room.describe
  end

  def go(direction)
    destination = @room.go(direction.to_sym)
    return "You can't go that way." if destination.nil?

    @room = destination
    look
  end

  def quit
    @finished = true
    "Farewell, hero."
  end
end
```

`private` means that every method below it can only be called from *inside* the class. The outside world gets `handle` and `finished?`, and everything else is an implementation detail. Run `bundle exec rake` to confirm nothing changed.

## Part 2: The loop

### Hand the game its input and output

Now for `run`. The game reads lines and prints replies, but we want to be able to swap the keyboard and screen for something a spec can control. So the game takes them as **keyword arguments**, with the real keyboard and screen as defaults:

```ruby
  def initialize(start_room, input: $stdin, output: $stdout)
    @room = start_room
    @input = input
    @output = output
    @finished = false
  end
```

- `input: $stdin` means "an argument called `input`, which defaults to standard input (the keyboard)."
- `output: $stdout` is the same for the screen.
- Callers pass keyword arguments by name: `Game.new(room, input: my_input)`. Order doesn't matter, and they can leave either out.

This habit of handing a dependency to the code that uses it is called **dependency injection**. It sounds fancy, but it's just a parameter with a good default. You'll use it again in Unit 8 to hand the game a die you control.

### The walkthrough spec

Ruby has a class called `StringIO` that acts like a keyboard or a screen but reads and writes a plain string. A string with a few commands in it becomes a keyboard. An empty `StringIO` becomes a screen you can read afterward.

Create `spec/walkthrough_spec.rb`:

```ruby
require "stringio"
require "game"
require "world"

RSpec.describe "a walkthrough" do
  it "walks from the gate to the courtyard and quits" do
    input = StringIO.new("look\ngo north\nquit\n")
    output = StringIO.new

    Game.new(build_world, input: input, output: output).run

    expect(output.string).to include("You stand in the Courtyard.")
    expect(output.string).to include("Farewell, hero.")
  end
end
```

`\n` is the newline character, so `"look\ngo north\nquit\n"` is three lines, as though the player typed three commands and pressed Enter after each. This is the **walkthrough spec**. It plays the game from start to finish, and it will grow as the game does.

```
NoMethodError:
  undefined method 'run' for an instance of Game
```

Write the loop:

```ruby
  def run
    @output.puts look
    until finished?
      @output.print "> "
      line = @input.gets
      @output.puts handle(line)
    end
  end
```

- `puts` prints a line, and `print` doesn't add a newline, so the `> ` prompt stays beside what the player types.
- `@input.gets` reads one line from the input.
- `until finished?` repeats the body **until** the condition becomes true. (`until` is `while` turned inside out.)

Run `bundle exec rake`. Green. A walkthrough of the whole game, and no keyboard in sight.

### When the input runs out

What if the player closes the input without typing `quit`? (On a real keyboard, that's Ctrl+D on macOS and Linux, or Ctrl+Z then Enter on Windows.) Write a spec for it:

```ruby
  it "ends politely when the input runs out" do
    input = StringIO.new("look\n")
    output = StringIO.new

    Game.new(build_world, input: input, output: output).run

    expect(output.string).to include("You stand in the Castle Gate.")
  end
```

```
NoMethodError:
  undefined method 'strip' for nil
```

When there's nothing left to read, `gets` returns `nil`. Our loop passed `nil` to `handle`, which called `strip` on it. Always ask what happens when the input ends. Guard the loop:

```ruby
  def run
    @output.puts look
    until finished?
      @output.print "> "
      line = @input.gets
      break if line.nil?

      @output.puts handle(line)
    end
  end
```

`break` leaves the loop immediately. Run `bundle exec rake`. Green.

## Run the game

Make `bin/adventure` a real program:

```ruby
#!/usr/bin/env ruby

require_relative "../lib/game"
require_relative "../lib/world"

Game.new(build_world).run
```

```bash
ruby bin/adventure
```

This time **you** are the input. Try a few commands:

```
You stand in the Castle Gate. Exit: north.
> go north
You stand in the Courtyard. Exits: south, north.
> dance
I don't understand 'dance'.
> go west
You can't go that way.
> quit
Farewell, hero.
```

### Playtesting finds bugs specs didn't

Play it again and type just `go` and press Enter:

```
> go
```

```
undefined method 'to_sym' for nil (NoMethodError)
```

The game crashed. We handled `go west` and `go sideways`, but never `go` with nothing after it, and `noun` is `nil`. This is why you play your own game. Reproduce it with a spec first:

```ruby
  it "asks where when you say go without a direction" do
    expect(game.handle("go")).to eq("Go where?")
  end
```

Watch it fail with the same `NoMethodError`, then fix `go`:

```ruby
  def go(direction)
    return "Go where?" if direction.nil?

    destination = @room.go(direction.to_sym)
    return "You can't go that way." if destination.nil?

    @room = destination
    look
  end
```

Green. The bug is dead, and the spec means it stays dead.

## Final code

`lib/game.rb`:

```ruby
# Reads commands, moves the hero around, and prints what happens.
class Game
  # @param start_room [Room] where the hero begins
  # @param input [#gets] where commands come from (the keyboard by default)
  # @param output [#puts, #print] where replies go (the screen by default)
  def initialize(start_room, input: $stdin, output: $stdout)
    @room = start_room
    @input = input
    @output = output
    @finished = false
  end

  # @return [Boolean] true once the player has quit
  def finished?
    @finished
  end

  # Runs one command and returns the reply, without printing anything.
  #
  # @param command [String] a line typed by the player
  # @return [String]
  def handle(command)
    verb, noun = command.strip.downcase.split(/\s+/, 2)

    case verb
    when "look"
      look
    when "go"
      go(noun)
    when "quit", "exit"
      quit
    when nil
      "Say something."
    else
      "I don't understand '#{verb}'."
    end
  end

  # Plays until the player quits or the input runs out.
  def run
    @output.puts look
    until finished?
      @output.print "> "
      line = @input.gets
      break if line.nil?

      @output.puts handle(line)
    end
  end

  private

  def look
    @room.describe
  end

  def go(direction)
    return "Go where?" if direction.nil?

    destination = @room.go(direction.to_sym)
    return "You can't go that way." if destination.nil?

    @room = destination
    look
  end

  def quit
    @finished = true
    "Farewell, hero."
  end
end
```

## In the wild

- The "read a line, evaluate it, print the result, repeat" loop has a name: a **REPL**. `irb`, which you've been using since Unit 2, is exactly one.
- Handing a program an input and an output instead of letting it grab the keyboard and screen is how Ruby's `Logger` and many command-line tools stay testable.
- `StringIO` shows up in specs for almost every Ruby program that prints something.
- `case` and `when` use `===` behind the scenes, which is why `when` can also match ranges and regular expressions (try `when 1..3`).

## Loot (what you learned)

- `case`/`when`/`else` branches on one value, and `when` accepts several choices
- `split(/\s+/, 2)` breaks a command into a verb and a noun, ignoring extra spaces
- Multiple assignment: `verb, noun = array`
- `strip` and `downcase` clean up what the player typed
- `nil` means "nothing," and calling a method on it is a classic crash
- `gets` returns `nil` when the input ends
- `until` and `break` build loops that stop
- Keyword arguments with defaults: `input: $stdin`
- Dependency injection: hand the code what it depends on
- `StringIO` is a pretend keyboard and screen
- `private` hides helper methods from the outside world
- A **walkthrough spec** plays the whole game from the outside
- Playtesting finds the bugs your specs haven't thought of yet

## Side quests

- **Shortcuts.** Make `n`, `s`, `e`, and `w` work as shorthand for `go north`, and so on. Add rows to the specs first. (A `when "n"` branch could call `go("north")`.)
- **Help.** Add a `help` command that lists the commands the game understands.
- **A misspelled exit.** What happens if the player types `go sideways`? Is the reply sensible? Why does it work even though `:sideways` isn't in `OPPOSITES`?
- **The count.** Make the game remember how many commands the player has entered and mention it in `Farewell, hero.`
- **A scripted game for fun.** Write your own walkthrough spec for a longer path through the castle (add rooms to `build_world`).
- **Real input.** Run `ruby bin/adventure < commands.txt` after putting a few commands in a text file. You've just redirected the keyboard from the command line.

## Next quest

The captain finishes with the cook and turns around, and for a long, cold moment you're both staring at each other. He sighs and goes back to his ham. You exhale. The door beyond leads to a storeroom full of supplies, and you'll need them: rope, a torch, a key. In **Unit 5**, you open your **backpack**. You'll learn arrays and loops, why an empty array is *not* false in Ruby, and what happens when a tunnel has no end.

## Save your progress

When all specs are green, commit and tag it:

```bash
git add .
git commit -m "Add unit 4"
git tag unit-04-done
```

---

*Co-drafted with Claude, an AI assistant made by Anthropic. Edited, revised, and improved with natural, human intelligence.*
