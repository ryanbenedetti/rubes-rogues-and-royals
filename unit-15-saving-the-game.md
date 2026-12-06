# Unit 15: Saving the Game

*Concepts: reading and writing files, `File.open` with a block, YAML, `safe_load`, symbols vs strings in data, module methods, temp directories, heredocs, content as data*

## The story so far

You sit down at the little desk in the gem cavern and pull a sheet of parchment toward you. The ledger's last page is still open beside you, and its last words are a note: *"If you find this, tell them what we tried."*

You don't intend to leave anything to chance. You write down who you are: your name, your talents, your hit points, what's in your pack, and what you've found. Not as a message in a bottle, but in a form the game itself can read. If the worst happens, a hero can pick up where you left off.

So far, everything the game knows disappears the moment it stops. In this unit you'll teach it to **remember**: to write what matters to a file, and to read it back. You'll also do something bigger: take the whole castle out of your Ruby code and put it in a file a designer can edit.

## The quest log

By the end of this unit, these specs will pass:

- [ ] A hero can be saved to a plain text file and loaded back, identical in every way that matters
- [ ] A missing, damaged, or incomplete file is explained in plain words, not with a stack trace
- [ ] The game has `save` and `load` commands
- [ ] The world can be loaded from a YAML file
- [ ] `build_world` reads the castle from `data/world.yml`, and every old spec still passes

## Before you start

Run `bundle exec rake`. Everything from Units 1 through 14 should be green. All new code goes in `lib/` and `spec/`, and the castle's data goes in a new `data/` folder.

## Part 1: Play with files

Open the console and try these. Ruby's file handling is pleasantly small:

```ruby
File.write("notes.txt", "dragons are kind\n")     # create (or overwrite) a file
File.read("notes.txt")                            # => "dragons are kind\n"
File.exist?("notes.txt")                          # => true

File.write("notes.txt", "so are rubes\n", mode: "a")   # "a" appends
File.readlines("notes.txt", chomp: true)          # => ["dragons are kind", "so are rubes"]

File.foreach("notes.txt") { |line| puts line }    # one line at a time
File.delete("notes.txt")
```

And two helpers for paths:

```ruby
File.join("data", "world.yml")    # => "data/world.yml"
__dir__                           # the folder the current file lives in
```

(`File.join` uses the right separator for your operating system. `__dir__` is how code finds files that live next to it, no matter where you ran Ruby from. You used the idea back in Unit 0's `require_relative`.)

### Files must be closed

Opening a file borrows a resource from the operating system, and it has to be given back. Try this:

```ruby
file = File.open("notes.txt", "w")
file.puts "dragons are kind"

File.read("notes.txt")      # => ""   (!)
```

The text isn't in the file yet. It's sitting in a buffer until the file is **closed**:

```ruby
file.close
File.read("notes.txt")      # => "dragons are kind\n"
```

Forget the `close`, and your data may never be written. Forget it in a long-running program, and you leak a resource. Ruby's answer is one you already know from Unit 13: an **execute-around**.

```ruby
File.open("notes.txt", "w") do |file|
  file.puts "dragons are kind"
end
```

`File.open` with a block opens the file, runs your block, and closes the file afterward, **even if the block raises an error**. You don't have to remember anything.

Here's roughly how it works inside, and every piece should look familiar:

```ruby
def my_open(path, mode)
  file = File.new(path, mode)
  return file unless block_given?

  begin
    yield file
  ensure
    file.close
  end
end
```

Without a block, it hands you the open file and *you* are responsible for closing it. With a block, the cleanup is guaranteed. That "optional block" design is a pattern you'll see on any resource Ruby manages: files, network connections, database handles, and temporary directories. We'll use one of the last in a moment.

## Part 2: A little YAML

You need a format for your save file. It should be plain text a human can read (and fix!), and it should hold structure: names, numbers, lists. Ruby comes with **YAML**, which looks like this:

```yaml
name: Wren
hit_points: 6
abilities:
  strength: 8
  dexterity: 14
backpack:
  - rope
  - torch
```

Indentation shows nesting, `key: value` makes a hash, and `- item` makes an array. Ruby turns data into YAML and back again:

```ruby
require "yaml"

data = { "name" => "Wren", "backpack" => ["rope", "torch"] }
text = data.to_yaml
puts text
```

```
---
name: Wren
backpack:
- rope
- torch
```

```ruby
YAML.safe_load(text)    # => {"name"=>"Wren", "backpack"=>["rope", "torch"]}
```

### Why `safe_load`?

YAML can describe *any* Ruby object, which means loading YAML from an untrusted source with the wrong method can create objects you never intended. So Ruby gives you `safe_load`, which only builds plain data: strings, numbers, booleans, arrays, hashes. Try giving it a symbol:

```ruby
YAML.safe_load("---\n:strength: 8\n")
# Psych::DisallowedClass: Tried to load unspecified class: Symbol
```

It refuses. That means a save file should use **string** keys, and you'll convert to symbols yourself when you load. Treat anything that comes from outside your program as data, and be explicit about what you accept.

### A gotcha

YAML is friendly, and sometimes too friendly. Ruby's YAML treats unquoted `yes`, `no`, `on`, and `off` as booleans:

```ruby
YAML.safe_load("answer: no")      # => {"answer"=>false}
```

If you ever want the *text* `no`, put it in quotes (`answer: "no"`). Keep that in mind if you have a hero named On.

## Part 3: Reading data files safely

Files fail in ways your own code doesn't: they might not exist, they might be empty, they might be hand-edited into nonsense. All of those are **data problems**, and they deserve an error of their own, in the family you built in Unit 14. Add a spec to `spec/errors_spec.rb`:

```ruby
RSpec.describe DataFileError do
  it "is a kind of GameError" do
    expect(DataFileError.new).to be_a(GameError)
  end
end
```

```ruby
# Raised when a data file is missing, damaged, or incomplete.
class DataFileError < GameError
end
```

### A shared reader

Both the save file and the world file will be read from YAML, and both can fail in the same ways, so write that once. First, a helper for the specs. A temporary folder that cleans up after itself is a perfect use of a block-managed resource. Create `spec/support/file_helpers.rb`:

```ruby
require "tmpdir"

module FileHelpers
  # Yields a path inside a fresh temporary folder, and deletes the folder afterward.
  def in_tmpdir(filename = "data.yml")
    Dir.mktmpdir do |dir|
      yield File.join(dir, filename)
    end
  end
end

RSpec.configure do |config|
  config.include FileHelpers
end
```

(`Dir.mktmpdir` with a block is `File.open`'s cousin: it creates the folder, runs your block, and removes the folder.) Add `require_relative "support/file_helpers"` to `spec/spec_helper.rb`, next to the dice helpers. Now the spec. Create `spec/data_files_spec.rb`:

```ruby
require "data_files"

RSpec.describe DataFiles do
  describe ".read_yaml" do
    it "reads a YAML file" do
      in_tmpdir do |path|
        File.write(path, "name: Wren\n")

        expect(DataFiles.read_yaml(path, "thing")).to eq({ "name" => "Wren" })
      end
    end

    it "can turn the keys into symbols" do
      in_tmpdir do |path|
        File.write(path, "name: Wren\n")

        expect(DataFiles.read_yaml(path, "thing", symbolize_names: true)).to eq({ name: "Wren" })
      end
    end

    it "explains a missing file" do
      in_tmpdir do |path|
        expect { DataFiles.read_yaml(path, "thing") }
          .to raise_error(DataFileError, "No thing found at #{path}.")
      end
    end

    it "explains a damaged file" do
      in_tmpdir do |path|
        File.write(path, "name: [unclosed")

        expect { DataFiles.read_yaml(path, "thing") }
          .to raise_error(DataFileError, /damaged/)
      end
    end

    it "explains an empty file" do
      in_tmpdir do |path|
        File.write(path, "")

        expect { DataFiles.read_yaml(path, "thing") }
          .to raise_error(DataFileError, /empty/)
      end
    end
  end
end
```

```
LoadError:
  cannot load such file -- data_files
```

Create `lib/data_files.rb`:

```ruby
require "yaml"
require_relative "errors"

# Reading and writing the game's data files.
module DataFiles
  # Reads a YAML file as plain data.
  #
  # @param path [String]
  # @param label [String] what the file is, for error messages ("writ", "world file")
  # @param options keyword options passed to YAML.safe_load_file (for example symbolize_names: true)
  # @raise [DataFileError] if the file is missing, damaged, or empty
  def self.read_yaml(path, label, **options)
    data = YAML.safe_load_file(path, **options)
    raise DataFileError, "The #{label} at #{path} is empty." if data.nil?

    data
  rescue Errno::ENOENT
    raise DataFileError, "No #{label} found at #{path}."
  rescue Psych::SyntaxError, Psych::DisallowedClass
    raise DataFileError, "The #{label} at #{path} is damaged."
  end

  # Writes text to a file, closing it afterward.
  def self.write(path, text)
    File.open(path, "w") { |file| file.write(text) }
  end
end
```

A few things to notice. `**options` collects any extra keyword arguments into a hash and passes them along. A technical error (`Errno::ENOENT`, "no such file") is rescued and re-raised as a game error that makes sense to a player, and thanks to what you learned about `cause` in Unit 14, the original is still attached. And `write` uses the `File.open` block, so the file is always closed. Run `bundle exec rake`. Green.

## Part 4: The writ

Now the hero. Your save file is called a **writ** (the writ of service you forged back in Unit 6). Create `spec/writ_spec.rb`:

```ruby
require "writ"

RSpec.describe Writ do
  let(:hero) do
    Character.new(name: "Wren", abilities: { strength: 8, dexterity: 14 }, hit_points: 6)
  end

  it "saves a hero and loads the same hero back" do
    hero.backpack.add("rope")
    hero.treasures << Loot::TABLE[2]

    in_tmpdir("writ.yml") do |path|
      Writ.save(hero, path)
      loaded = Writ.load(path)

      expect(loaded.name).to eq("Wren")
      expect(loaded.hit_points).to eq(6)
      expect(loaded.abilities).to eq({ strength: 8, dexterity: 14 })
      expect(loaded.backpack.items).to eq(["rope"])
      expect(loaded.treasures).to eq([Loot::TABLE[2]])
    end
  end

  it "writes plain, readable text" do
    in_tmpdir("writ.yml") do |path|
      Writ.save(hero, path)

      text = File.read(path)

      expect(text).to include("name: Wren")
      expect(text).to include("strength: 8")
    end
  end

  it "explains a writ that isn't there" do
    in_tmpdir("writ.yml") do |path|
      expect { Writ.load(path) }.to raise_error(DataFileError, /No writ found/)
    end
  end

  it "explains a writ that has been damaged" do
    in_tmpdir("writ.yml") do |path|
      File.write(path, "name: [unclosed")

      expect { Writ.load(path) }.to raise_error(DataFileError, /damaged/)
    end
  end

  it "explains a writ that is missing something" do
    in_tmpdir("writ.yml") do |path|
      File.write(path, "name: Wren\n")

      expect { Writ.load(path) }.to raise_error(DataFileError, /incomplete/)
    end
  end
end
```

```
LoadError:
  cannot load such file -- writ
```

Create `lib/writ.rb`. A hero is a `Struct` with symbols and objects inside, but YAML wants plain data with string keys, so the module's job is to translate in both directions:

```ruby
require_relative "character"
require_relative "data_files"
require_relative "loot"

# Saving a hero to a file, and loading one back.
module Writ
  # @param hero [Character]
  # @param path [String]
  def self.save(hero, path)
    DataFiles.write(path, to_data(hero).to_yaml)
  end

  # @param path [String]
  # @return [Character]
  # @raise [DataFileError] if the file is missing, damaged, or incomplete
  def self.load(path)
    from_data(DataFiles.read_yaml(path, "writ"), path)
  end

  def self.to_data(hero)
    {
      "name" => hero.name,
      "hit_points" => hero.hit_points,
      "abilities" => hero.abilities.transform_keys(&:to_s),
      "backpack" => hero.backpack.items,
      "treasures" => hero.treasures.map { |treasure| { "name" => treasure.name, "value" => treasure.value } }
    }
  end

  def self.from_data(data, path)
    hero = Character.new(
      name: data.fetch("name"),
      hit_points: data.fetch("hit_points"),
      abilities: data.fetch("abilities").transform_keys(&:to_sym),
      treasures: data.fetch("treasures").map do |treasure|
        Loot::Treasure.new(name: treasure.fetch("name"), value: treasure.fetch("value"))
      end
    )
    data.fetch("backpack").each { |item| hero.backpack.add(item) }
    hero
  rescue KeyError => error
    raise DataFileError, "The writ at #{path} is incomplete (#{error.message})."
  end
end
```

Several tools from earlier units are working together here:

- `transform_keys(&:to_s)` and `transform_keys(&:to_sym)` convert a hash's keys, which is how symbols become strings on the way out and strings become symbols on the way in.
- `Hash#fetch` raises a `KeyError` for a missing field, which is rescued and turned into a `DataFileError` that says which one.
- Treasures are `Data` objects, so they're rebuilt from plain values.

Run `bundle exec rake`. Green. Try it for real in the console:

```ruby
require_relative "../lib/writ"
wren = Character.new(name: "Wren", abilities: { strength: 8 })
Writ.save(wren, "writ.yml")
puts File.read("writ.yml")
```

```
---
name: Wren
hit_points: 10
abilities:
  strength: 8
backpack: []
treasures: []
```

A human can read that, and even edit it. (Add `writ.yml` to your `.gitignore` so you don't commit your save file.)

## Part 5: Save and load, in the game

Add specs to `spec/game_spec.rb`:

```ruby
  describe "saving and loading" do
    let(:storeroom) { Room.new("storeroom", items: ["rope"]) }

    it "saves the hero and loads them back in a new game" do
      in_tmpdir("writ.yml") do |path|
        game = Game.new(storeroom, writ_path: path)
        game.handle("take rope")

        expect(game.handle("save")).to eq("Your writ is saved.")

        fresh = Game.new(Room.new("camp"), writ_path: path)

        expect(fresh.handle("load")).to eq("You take up your writ again, Wren.")
        expect(fresh.handle("inventory")).to eq("You carry: rope.")
      end
    end

    it "explains when there is no writ to load" do
      in_tmpdir("writ.yml") do |path|
        game = Game.new(storeroom, writ_path: path)

        expect(game.handle("load")).to start_with("No writ found")
      end
    end
  end
```

```
ArgumentError:
  unknown keyword: :writ_path
```

In `lib/game.rb`, add `require_relative "writ"`, take a path in `initialize` (defaulting to a file in the current folder), and keep it:

```ruby
  def initialize(start_room,
                 hero: Character.new(name: "Wren", abilities: DEFAULT_ABILITIES),
                 roller: method(:roll_die),
                 writ_path: "writ.yml",
                 input: $stdin, output: $stdout)
    # ...
    @writ_path = writ_path
```

And two commands in `handle`:

```ruby
    when "save"
      save
    when "load"
      load_writ
```

```ruby
  def save
    Writ.save(@hero, @writ_path)
    "Your writ is saved."
  end

  def load_writ
    @hero = Writ.load(@writ_path)
    "You take up your writ again, #{@hero.name}."
  end
```

(`load_writ`, because `load` is already a Ruby method that loads code, and you don't want to hide it.)

Run `bundle exec rake`. The first example passes. The second does too, **without any extra code**, because `Writ.load` raises a `DataFileError`, which is a `GameError`, and `handle` already turns every `GameError` into a reply. That's the Unit 14 safety net paying for itself. Green.

## Part 6: The castle in a file

Your castle is currently a Ruby DSL, which is a lot nicer than hand-wired `Room.new` calls, but still *code*. A game designer shouldn't have to learn Ruby to move a door. Time to move the world into a data file.

### The data

Create a folder `data/` and a file `data/world.yml`:

```yaml
monsters:
  goblin:
    hit_points: 7
    armor_class: 12
    attack_bonus: 4
    damage: 3
    speed: 12
  giant rat:
    hit_points: 3
    armor_class: 10
    attack_bonus: 2
    damage: 2
    speed: 14

rooms:
  gate:
    name: castle gate
  courtyard:
    name: courtyard
  hall:
    name: great hall
  storeroom:
    name: storeroom
    items: [rope, torch, key]
  armory:
    name: armory
    items: [leather armor, wooden shield]
  tunnel:
    name: crystal tunnel
    monsters: [goblin, giant rat]
  cavern:
    name: gem cavern
    dark: true

connections:
  - [gate, north, courtyard]
  - [courtyard, north, hall]
  - [courtyard, east, storeroom]
  - [hall, west, armory]
  - [storeroom, down, tunnel]
  - [tunnel, down, cavern]

locks:
  - [storeroom, down, 15]
```

Read it. It's the same map as before, but anyone can see it at a glance. The first room listed is where the hero starts.

### The loader

Write the spec first, using a tiny world in a temporary file. Add to `spec/world_spec.rb`:

```ruby
RSpec.describe "load_world" do
  it "builds a world from a data file" do
    in_tmpdir("tiny.yml") do |path|
      File.write(path, <<~YAML)
        monsters: {}
        rooms:
          attic:
            name: attic
          balcony:
            name: balcony
            items: [rope]
            dark: true
        connections:
          - [attic, north, balcony]
        locks: []
      YAML

      start = load_world(path)

      expect(start.name).to eq("attic")
      expect(start.go(:north).items).to eq(["rope"])
      expect(start.go(:north)).to be_dark
    end
  end

  it "explains a world file that isn't there" do
    in_tmpdir("tiny.yml") do |path|
      expect { load_world(path) }.to raise_error(DataFileError, /No world file found/)
    end
  end

  it "explains a world file with a missing section" do
    in_tmpdir("tiny.yml") do |path|
      File.write(path, "monsters: {}\n")

      expect { load_world(path) }.to raise_error(DataFileError, /incomplete/)
    end
  end
end
```

The `<<~YAML ... YAML` is a **heredoc**: a block of multi-line text. The `~` strips the indentation, so the text lines up against the left edge.

```
NoMethodError:
  undefined method 'load_world' for an instance of RSpec::ExampleGroups::LoadWorld
```

The loader reads the file and then uses the **builder you wrote in Unit 12**. Replace `lib/world.rb`:

```ruby
require_relative "data_files"
require_relative "monster"
require_relative "world_builder"

# Builds a world from a YAML data file.
#
# @param path [String]
# @return [Room] the starting room
# @raise [DataFileError] if the file is missing, damaged, or incomplete
def load_world(path)
  data = DataFiles.read_yaml(path, "world file", symbolize_names: true)
  stats = data.fetch(:monsters)

  WorldBuilder.build do
    data.fetch(:rooms).each do |key, attrs|
      monsters = attrs.fetch(:monsters, []).map do |name|
        Monster.new(name: name.to_s, **stats.fetch(name.to_sym))
      end

      room key, attrs.fetch(:name),
           items: attrs.fetch(:items, []),
           monsters: monsters,
           dark: attrs.fetch(:dark, false)
    end

    data.fetch(:connections).each do |from, direction, to|
      connect from.to_sym, direction.to_sym, to.to_sym
    end

    data.fetch(:locks).each do |from, direction, dc|
      lock from.to_sym, direction.to_sym, dc: dc
    end
  end
rescue KeyError => error
  raise DataFileError, "The world file at #{path} is incomplete (#{error.message})."
end

# The castle that ships with the game.
def build_world(path = File.join(__dir__, "..", "data", "world.yml"))
  load_world(path)
end
```

Take a slow look, because three of your earlier units are in there:

- `WorldBuilder.build do ... end` is the DSL from Unit 12, and the block can see the local variables `data` and `stats`.
- Each monster is created **fresh** for its room with `Monster.new(name: ..., **stats...)`. The `**` spreads a hash out into keyword arguments. Monsters change as they take damage, so two rooms mustn't share one.
- `symbolize_names: true` turned the room keys into symbols, but the *values* (`gate`, `north`) are still strings, so we call `to_sym` on those.

Run `bundle exec rake`. **Everything** is green: the tiny world, and every walkthrough you've written since Unit 3, now running against `data/world.yml`. A complete rewrite of where the world comes from, and not one old spec had to change. That's what those specs were for.

### Let the player choose

Finally, let the player pass their own world file. Update `bin/adventure`:

```ruby
#!/usr/bin/env ruby

require_relative "../lib/game"
require_relative "../lib/world"

begin
  world = ARGV.empty? ? build_world : load_world(ARGV.first)
  Game.new(world).run
rescue GameError => error
  warn error.message
  exit 1
end
```

`ARGV` holds the command-line arguments, so `ruby bin/adventure my_castle.yml` loads a different map. `warn` prints to the error stream, and `exit 1` ends the program with a non-zero status to signal that something went wrong. Try a missing file:

```bash
ruby bin/adventure nowhere.yml
```

```
No world file found at nowhere.yml.
```

A clean message, with no stack trace. Make your own world file and play it.

## Run the game

```bash
ruby bin/adventure
```

```
> take all
...
> save
Your writ is saved.
> quit
Farewell, hero.
```

Start a new game and type `load`:

```
You stand in the Castle Gate. Exit: north.
> load
You take up your writ again, Wren.
> sheet
```

Your hero comes back with everything they'd collected.

## Final code

`lib/writ.rb`, `lib/data_files.rb`, and `lib/world.rb` are shown above. The `Game` changes are the new `writ_path:` keyword, and the `save` and `load` branches of `handle`.

## In the wild

- **YAML is Ruby's configuration format.** Rails keeps database settings in `database.yml`, and translations in `config/locales/en.yml`. The same habit of keeping content out of code is what makes those easy to change.
- **`File.open` with a block** is used by nearly every Ruby program that writes a file. You'll see `File.open(path, "w") { |f| ... }` in scripts and gems all the time.
- **`Dir.mktmpdir` and `Tempfile`** are the standard tools for tests that touch the file system, since they clean up after themselves even when a test fails.
- **JSON is the other common format.** `require "json"`, then `JSON.generate(data)` and `JSON.parse(text)`. The shape of the work is the same.
- **Saving a plain-data copy** of your objects, instead of dumping them wholesale, is deliberate: it keeps the file readable, keeps it safe to load, and lets the file outlive the code that wrote it.

## Loot (what you learned)

- `File.write`, `File.read`, `File.readlines`, `File.foreach`, `File.exist?`, `File.join`, and `__dir__`
- Files must be closed, and `File.open` with a block closes them for you, even when the block raises
- A method that manages a resource gives you an optional block (`return file unless block_given?`)
- YAML is a human-readable text format for hashes, arrays, strings, and numbers
- Use `safe_load` for data from outside your program, and note that it refuses symbols
- Save plain data with string keys, and convert on the way back in (`transform_keys`)
- `**options` collects keyword arguments, and `**hash` spreads them out
- A technical error can be rescued and re-raised as a friendlier one of your own
- A heredoc (`<<~NAME`) makes a multi-line string
- `Dir.mktmpdir` with a block gives specs a temporary folder that cleans up after itself
- Content as data: a world file changes without touching the code
- A big rewrite is safe when the specs don't care how the thing is built

## Side quests

- **Autosave.** Save the hero automatically on `quit`. Which spec changes? What should happen if the save fails?
- **Name the file.** Let `save` and `load` take a name (`save before-the-fight`). Where should the file go, and how do you stop a player from writing outside the saves folder?
- **Save the world, too.** Right now, taking an item or defeating a monster isn't saved. What would you have to add to the file? Write the spec for one thing first.
- **A world with a typo.** Misspell an item in `data/world.yml`. Where does the error show up? Is the message good enough for a designer to fix it?
- **High scores.** After a victory, append the hero's name and hoard value to `high_scores.txt` with `File.write(..., mode: "a")`. Show the top five sorted by value.
- **JSON, too.** Write `Writ.save` and `Writ.load` versions that use JSON. What's easier, and what's harder?
- **Use `around`.** Rewrite `in_tmpdir` as an RSpec `around` hook. (Hint: an `around` hook is another execute-around, and it receives the example to run.)

## Next quest

You tuck the writ into your pack and stand. The heat is stronger now. It's coming from an archway at the far end of the cavern, where the crystal runs hot orange, and from somewhere beyond it you can hear something enormous breathing. Slow. Patient. Not angry.

Between you and that archway are a handful of problems of increasing size. Your code has a Monster class and a Character class, and they share more than they should. Time to give them a family. In **Unit 16**, you'll learn **inheritance** and write your own **class-level macros**, the trick that makes `attr_reader`, `has_many`, and RSpec's `describe` work.

## Save your progress

When all specs are green, commit and tag it:

```bash
git add .
git commit -m "Add unit 15"
git tag unit-15-done
```

---

*Co-drafted with Claude, an AI assistant made by Anthropic. Edited, revised, and improved with natural, human intelligence.*
