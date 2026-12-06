# Unit 2: The Narrator

*Concepts: strings, interpolation, `format`, `join`, `split`, `capitalize`, the ternary operator, `bin/adventure`, `irb`*

## The story so far

The lock clicks and the service gate of Castle Oom-Sattum swings open. Somewhere far above, the tower hums a sick, red note. Tazm is still down there, and King Urik and Queen Hiyo's guards stand between you and the stairs.

You step into the courtyard. Torches flicker. But right now the game can't tell you any of that. It has no voice. In this unit you build the **narrator**: the code that turns raw game data into sentences a player can read. And for the first time, you'll run something that feels like a game.

## The quest log

By the end of this unit, these specs will pass:

- [ ] Dexterity 14 is narrated as `Dexterity 14 (+2)`
- [ ] Strength 8 is narrated as `Strength 8 (-1)`
- [ ] A courtyard with two exits is narrated as `You stand in the Courtyard. Exits: north, east.`
- [ ] A room with one exit says `Exit`, not `Exits`
- [ ] A room with no exits says `There is no way out.`
- [ ] A room with a two-word name is narrated as `Great Hall`, not `Great hall`

And you'll be able to type `ruby bin/adventure` and watch the narrator speak.

## Before you start

Your project folder should have `lib/abilities.rb` and `spec/abilities_spec.rb` from Unit 1. Run `bundle exec rake` once to make sure they're still green. New code must never break old code, and the specs are how you know.

## Write the spec first

Create `spec/narrator_spec.rb`:

```ruby
require "narrator"

RSpec.describe "describe_ability" do
  it "narrates a score with a bonus" do
    expect(describe_ability("Dexterity", 14)).to eq("Dexterity 14 (+2)")
  end
end
```

## Try to run the spec

```bash
bundle exec rake
```

```
Failure/Error: require "narrator"

LoadError:
  cannot load such file -- narrator
```

You know the drill. Create `lib/narrator.rb` with the least code that can fix this error. Since the narrator needs to exist before it can say anything, we start by making it say exactly what the spec wants:

```ruby
def describe_ability(name, score)
  "Dexterity 14 (+2)"
end
```

Run `bundle exec rake`. Green again, and again it's a cheat. Let's catch it.

## Triangulate

Add a second spec with different values:

```ruby
  it "narrates a score with a penalty" do
    expect(describe_ability("Strength", 8)).to eq("Strength 8 (-1)")
  end
```

```
       expected: "Strength 8 (-1)"
            got: "Dexterity 14 (+2)"
```

Now the method has to use its inputs. We already wrote a method that computes the modifier, so let's reuse it. We also need to join the pieces into one string. Your first instinct might be concatenation with `+`:

```ruby
require_relative "abilities"

def describe_ability(name, score)
  modifier = ability_modifier(score)
  name + " " + score + " (" + modifier + ")"
end
```

```
TypeError:
  no implicit conversion of Integer into String
```

Ruby won't glue numbers to text for you. You could wrap each number in `.to_s`, but the result is ugly and easy to get wrong. Ruby has a better tool: **interpolation**. Inside a double-quoted string, anything in `#{}` is evaluated as Ruby and converted to text.

```ruby
require_relative "abilities"

def describe_ability(name, score)
  modifier = ability_modifier(score)
  "#{name} #{score} (#{modifier})"
end
```

(`require_relative` loads a file by a path relative to the current file. It works no matter where you run Ruby from.)

Run `bundle exec rake`:

```
       expected: "Dexterity 14 (+2)"
            got: "Dexterity 14 (2)"
```

Close. Ruby doesn't show a plus sign on positive numbers unless you ask. You ask with `format`, which builds a string from a **template**. The `%` codes in the template say how to display each value:

```ruby
format("%+d", 2)    # => "+2"
format("%+d", -1)   # => "-1"
format("%+d", 0)    # => "+0"
```

`%+d` means "show this integer (`d`) with its sign (`+`)". Put it to work:

```ruby
require_relative "abilities"

def describe_ability(name, score)
  signed_modifier = format("%+d", ability_modifier(score))
  "#{name} #{score} (#{signed_modifier})"
end
```

Run `bundle exec rake`. Both ability specs pass, and Unit 1's specs still pass too.

### A trap with quotes

Try this in your editor, or in a moment in `irb`:

```ruby
'#{name} says hello'
```

It prints `#{name} says hello` exactly as typed. **Single-quoted strings don't interpolate.** Only double-quoted strings do. From now on, we'll use double quotes whenever a string has `#{}` in it.

## Describing a room

Add a new `describe` block to the spec file:

```ruby
RSpec.describe "describe_room" do
  it "narrates a room with two exits" do
    expect(describe_room("courtyard", ["north", "east"]))
      .to eq("You stand in the Courtyard. Exits: north, east.")
  end
end
```

(The leading dot on the second line is fine. Ruby understands that the expression continues.)

```
NoMethodError:
  undefined method 'describe_room' for an instance of RSpec::ExampleGroups::DescribeRoom
```

Two string methods will do most of the work here:

- `"courtyard".capitalize` gives `"Courtyard"`
- `["north", "east"].join(", ")` gives `"north, east"` (glues an array of strings together, with the argument as the separator)

```ruby
def describe_room(name, exits)
  exit_list = exits.join(", ")
  "You stand in the #{name.capitalize}. Exits: #{exit_list}."
end
```

Run `bundle exec rake`. Green.

## The singular problem

A dungeon cell has only one way out. Add the spec:

```ruby
  it "says Exit when there is only one" do
    expect(describe_room("dungeon", ["down"]))
      .to eq("You stand in the Dungeon. Exit: down.")
  end
```

```
       expected: "You stand in the Dungeon. Exit: down."
            got: "You stand in the Dungeon. Exits: down."
```

We need the label to depend on how many exits there are. Ruby has a compact way to pick between two values, called the **ternary operator**:

```ruby
def describe_room(name, exits)
  exit_list = exits.join(", ")
  label = exits.length == 1 ? "Exit" : "Exits"
  "You stand in the #{name.capitalize}. #{label}: #{exit_list}."
end
```

Read it aloud: "label is `Exit` if there is one exit, otherwise `Exits`." Run `bundle exec rake`. All green.

## No way out

What about a sealed chamber or a brand-new room with an empty exits array? Add the spec:

```ruby
  it "says there is no way out when there are no exits" do
    expect(describe_room("cellar", []))
      .to eq("You stand in the Cellar. There is no way out.")
  end
```

```
       expected: "You stand in the Cellar. There is no way out."
            got: "You stand in the Cellar. Exits: ."
```

Handle the empty case early with a guard clause:

```ruby
def describe_room(name, exits)
  return "You stand in the #{name.capitalize}. There is no way out." if exits.empty?

  exit_list = exits.join(", ")
  label = exits.length == 1 ? "Exit" : "Exits"
  "You stand in the #{name.capitalize}. #{label}: #{exit_list}."
end
```

Run `bundle exec rake`. Green.

## Two-word rooms

The castle has a great hall. Add the spec:

```ruby
  it "capitalizes every word in the room's name" do
    expect(describe_room("great hall", ["north"]))
      .to eq("You stand in the Great Hall. Exit: north.")
  end
```

```
       expected: "You stand in the Great Hall. Exit: north."
            got: "You stand in the Great hall. Exit: north."
```

Ruby's `capitalize` only capitalizes the **first letter of the whole string**, and lowercases everything else. To capitalize each word, split the name into words, capitalize each one, and join them back together:

```ruby
"great hall".split                          # => ["great", "hall"]
"great hall".split.map(&:capitalize)        # => ["Great", "Hall"]
"great hall".split.map(&:capitalize).join(" ")  # => "Great Hall"
```

`map` builds a new array by running something on every element. The `&:capitalize` part is a shorthand for the block `{ |word| word.capitalize }`. You saw blocks in Unit 0, and we'll look at `map` and its shorthand properly in later units. For now, treat it as a handy idiom:

```ruby
def describe_room(name, exits)
  title = name.split.map(&:capitalize).join(" ")
  return "You stand in the #{title}. There is no way out." if exits.empty?

  exit_list = exits.join(", ")
  label = exits.length == 1 ? "Exit" : "Exits"
  "You stand in the #{title}. #{label}: #{exit_list}."
end
```

Run `bundle exec rake`. All six specs are green, and so are Unit 1's.

## Refactor

Add YARD comments to both methods. The final `lib/narrator.rb`:

```ruby
require_relative "abilities"

# Narrates an ability score with its modifier.
#
# @param name [String] the ability's name
# @param score [Integer] the ability score
# @return [String]
# @example
#   describe_ability("Wisdom", 10) # => "Wisdom 10 (+0)"
def describe_ability(name, score)
  signed_modifier = format("%+d", ability_modifier(score))
  "#{name} #{score} (#{signed_modifier})"
end

# Narrates the room the hero is standing in.
#
# @param name [String] the room's name, in lowercase
# @param exits [Array<String>] the directions you can leave by
# @return [String]
# @example
#   describe_room("great hall", ["north"]) # => "You stand in the Great Hall. Exit: north."
def describe_room(name, exits)
  title = name.split.map(&:capitalize).join(" ")
  return "You stand in the #{title}. There is no way out." if exits.empty?

  exit_list = exits.join(", ")
  label = exits.length == 1 ? "Exit" : "Exits"
  "You stand in the #{title}. #{label}: #{exit_list}."
end
```

Notice that a score of 10 gives `+0`, which is correct per our format. Run `bundle exec rake` and read the documentation format. It's your quest log again, written by the code itself.

## Run the game

For the first time, you have enough to put something on screen. Create a `bin/` folder, and inside it a file called `adventure` (no extension):

```ruby
#!/usr/bin/env ruby

require_relative "../lib/narrator"

puts describe_room("castle gate", ["north"])
puts describe_ability("Dexterity", 14)
```

The first line is a Unix convention that lets you run the file as a command. Run it with Ruby directly, which works on every system:

```bash
ruby bin/adventure
```

```
You stand in the Castle Gate. Exit: north.
Dexterity 14 (+2)
```

It's tiny, but it's the first thing you've run that isn't a spec. In every unit from here on, `bin/adventure` will gain something new to do. (On macOS and Linux you can also run `chmod +x bin/adventure` and then `bin/adventure`.)

## Open the console

Specs tell you whether something works. Sometimes you just want to poke at it. Ruby comes with **`irb`**, an interactive prompt where every line you type is run immediately. Launch it with your `lib/` folder on the load path and `narrator` preloaded:

```bash
bundle exec irb -Ilib -rnarrator
```

- `bundle exec` makes sure `irb` uses the exact gem versions in your `Gemfile`.
- `-Ilib` adds `lib/` to Ruby's load path so `require` can find your files (the same thing RSpec does automatically).
- `-rnarrator` requires `lib/narrator.rb` before giving you the prompt.

Try it:

```ruby
describe_ability("Wisdom", 10)
# => "Wisdom 10 (+0)"

describe_room("cellar", ["up", "east", "west"])
# => "You stand in the Cellar. Exits: up, east, west."
```

Type `exit` to leave. A few habits will save you hours:

- **`_` holds the last result.** Run `describe_room("cellar", ["up"])`, then `shout = _` to save it. Then `shout.upcase`.
- **Tab completes** names. Type `describe_` and press Tab twice to see your methods.
- **Up arrow** recalls previous lines, and **Ctrl+R** searches your history. Type part of an old line to jump back to it.
- **Experiment first.** Unsure what `split` does with extra spaces? Try `"  great   hall ".split` in the console before you write a spec.

### Scrying: where does a method live?

Ruby can tell you where any method was defined:

```ruby
method(:describe_room).source_location
# => ["/path/to/rubes-rogues-and-royals/lib/narrator.rb", 23]
```

The answer is a file path and a line number. This works for any method, including ones inside gems you didn't write. When you wonder how something works, go to its source.

## In the wild

- `format` is the same idea as C's `printf`, and Ruby's own `Logger` uses a format template to build every log line.
- `irb` is written in Ruby, and `rails console` (or a gem's `bin/console`) is just `IRB.start` wrapped around pre-required files.
- Almost every Ruby program that prints a number with a sign, a padded column, or a fixed number of decimals uses `format`.

## Loot (what you learned)

- Interpolation: `"#{value}"` evaluates code and builds text, in double-quoted strings only
- `+` won't join a string and a number, but interpolation will
- `format("%+d", n)` controls how a value is displayed
- `capitalize` affects only the first letter of the whole string
- `split`, `map`, and `join` break a string up, change the pieces, and glue it back together
- The ternary operator: `condition ? a : b`
- Triangulation: use a second spec to force a fake implementation to become real
- Regression: old specs keep guarding old code while you build new code
- `bin/adventure` runs the game, and `bundle exec irb -Ilib` lets you play with your code interactively
- `_` in `irb` holds the last result, and `source_location` tells you where a method lives

## Side quests

- **Oxford exits.** When a room has three or more exits (`["north", "east", "south"]`), narrate them as `Exits: north, east, and south.` Write the spec first. (You'll use the same pattern for monsters in Unit 11.)
- **The hyphen trap.** Your castle has a stairwell called `Oom-Sattum`. Try `describe_room("Oom-Sattum", ["up"])`. You get `Oom-Sattum`. Write the failing spec for `Oom-Sattum`, then fix it. Hint: `name.gsub(/\b[a-z]/) { |letter| letter.upcase }` capitalizes every letter that starts a word. It works, but test it on `"witch's hut"` before you celebrate. What happens after the apostrophe, and why?
- **A scrambled inscription.** Over the castle gate, an inscription reads as nonsense. Write `anagram?("listen", "silent")`, which returns `true` when two strings use exactly the same letters. Hints: `downcase`, `chars`, and `sort`. Then make it ignore spaces and punctuation using `delete("^a-z")`, which removes everything that isn't a lowercase letter. Keep this method. The names carved around Oom-Sattum are hiding a secret.
- **A wider line.** Use `ljust` and `rjust` (look them up in `ri String` or the docs) to print the three abilities in neat columns.

## Next quest

You can describe the world, but a description isn't a place. Right now a "room" is just a name and a list of strings, and there's nothing to walk into. In **Unit 3**, you build the `Room` class, give rooms exits that lead to other rooms, and learn what classes and symbols are all about.

## Save your progress

When all specs are green, commit and tag it:

```bash
git add .
git commit -m "Add unit 2"
git tag unit-02-done
```

---

*Co-drafted with Claude, an AI assistant made by Anthropic. Edited, revised, and improved with natural, human intelligence.*
