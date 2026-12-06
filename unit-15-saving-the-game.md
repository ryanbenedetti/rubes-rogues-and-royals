# Unit 15: Saving the Game

*Concepts: file I/O, `File.open` with blocks, `File.write` and `File.read`, YAML (`YAML.dump`, `YAML.safe_load`), `Dir.mktmpdir` in specs, data-driven worlds*

## The story so far

You stand before the iron door at the back of the gem cavern, torch unlit in your hand, crystal shard cold in your pocket. Behind the iron, something massive shifts its weight on stone.

You've come a long way from the service gate—and if the next room goes badly, starting over from scratch would sting. You need a way to **save your progress** to disk and load it back. And once you can read structured data from a file, a second door opens: you don't have to define every dungeon in Ruby code anymore. You can load a world straight from a **YAML** file.

## The quest log

By the end of this unit, these specs will pass:

- [ ] A character's state (name, abilities, hit points, backpack items, treasures) can be saved to a YAML file and loaded back identically
- [ ] Loading a missing or corrupt save file raises a clean `AdventureError` (`SaveFileError`)
- [ ] `save <path>` and `load <path>` work in the game
- [ ] A world can be loaded from a YAML map file using `WorldBuilder`
- [ ] All file specs use temporary directories (`Dir.mktmpdir`) and leave zero stray files behind

## Before you start

Run `bundle exec rake`. Everything from Units 1 through 14 should be green. All new code goes in `lib/` and `spec/`.

## Part 1: Files and YAML in `irb`

Ruby's standard library includes `yaml` (backed by the `Psych` gem, which ships with Ruby). Open `irb` (`bundle exec irb -Ilib`) and try turning Ruby hashes and arrays into YAML and back:

```ruby
require "yaml"

data = {
  "name" => "Wren",
  "hit_points" => 10,
  "items" => ["rope", "torch", "key"]
}

text = YAML.dump(data)
puts text
```

```yaml
---
name: Wren
hit_points: 10
items:
- rope
- torch
- key
```

YAML is clean, human-readable text. Now turn it back into Ruby:

```ruby
YAML.safe_load(text)
# => {"name" => "Wren", "hit_points" => 10, "items" => ["rope", "torch", "key"]}
```

### Why `safe_load` instead of `load`?

Plain `YAML.load` can instantiate **arbitrary Ruby objects** from crafted YAML tags—a notorious security hole if someone loads an untrusted file. `YAML.safe_load` only allows basic data types (strings, numbers, booleans, arrays, hashes, `nil`) unless you explicitly list permitted classes. Using `YAML.safe_load` by default is a habit every Ruby developer needs.

### Writing and reading files safely

Remember the execute-around pattern from Unit 13? `File.open` uses it:

```ruby
File.open("example.txt", "w") do |file|
  file.write("Hello, Oom-Sattum!\n")
end
```

When the block finishes (or even if it raises), Ruby closes the file handle automatically. For whole-file reads and writes, Ruby also gives you two convenient shortcuts built on the same guarantee:

- `File.write(path, content)` opens, writes, and closes in one call.
- `File.read(path)` opens, reads the entire file, and closes in one call.

## Part 2: Saving and loading the hero

Rather than dumping raw Ruby internal structures to disk (which break whenever you rename a class or add a field), convert the character to a **plain hash** of simple strings, numbers, and arrays, and rebuild the `Character` from that hash on load. Plain data files outlive code changes.

First, add a new error subclass to `lib/errors.rb`:

```ruby
# Raised when a save file or map file cannot be read or parsed.
class SaveFileError < AdventureError; end
```

### Write the spec first

Create `spec/save_file_spec.rb`. Notice `Dir.mktmpdir`: it's another execute-around method from Ruby's `tmpdir` standard library! It creates a fresh temporary folder, yields its path to your block, and deletes the folder and everything inside it in `ensure` when the block finishes. Your repo stays spotless.

```ruby
require "tmpdir"
require "save_file"

RSpec.describe SaveFile do
  let(:wren) do
    hero = Character.new(
      name: "Wren",
      abilities: { strength: 8, dexterity: 14, wits: 12 },
      hit_points: 7
    )
    hero.backpack.add("rope")
    hero.backpack.add("torch")
    hero.treasures << Loot::Treasure.new("jade idol", 40)
    hero
  end

  it "saves a character to disk and loads it back" do
    Dir.mktmpdir do |dir|
      path = File.join(dir, "wren.yml")

      SaveFile.save(wren, path)
      loaded = SaveFile.load(path)

      expect(loaded.name).to eq("Wren")
      expect(loaded.abilities).to eq({ strength: 8, dexterity: 14, wits: 12 })
      expect(loaded.hit_points).to eq(7)
      expect(loaded.backpack.items).to eq(["rope", "torch"])
      expect(loaded.treasures).to eq([Loot::Treasure.new("jade idol", 40)])
    end
  end

  it "raises SaveFileError when the file does not exist" do
    Dir.mktmpdir do |dir|
      missing = File.join(dir, "nope.yml")

      expect { SaveFile.load(missing) }
        .to raise_error(SaveFileError, /Could not read save file/)
    end
  end

  it "raises SaveFileError when the YAML is invalid or corrupt" do
    Dir.mktmpdir do |dir|
      broken = File.join(dir, "broken.yml")
      File.write(broken, "name: [unclosed bracket")

      expect { SaveFile.load(broken) }
        .to raise_error(SaveFileError, /Corrupt save file/)
    end
  end

  it "raises SaveFileError when a saved item is unknown" do
    Dir.mktmpdir do |dir|
      tampered = File.join(dir, "tampered.yml")
      File.write(tampered, YAML.dump("name" => "Wren", "items" => ["laser sword"]))

      expect { SaveFile.load(tampered) }
        .to raise_error(SaveFileError, /Unknown item/)
    end
  end
end
```

```
LoadError:
  cannot load such file -- save_file
```

Create `lib/save_file.rb`:

```ruby
require "yaml"
require_relative "character"
require_relative "errors"
require_relative "items"
require_relative "loot"

# Serializes and restores a Character using safe YAML.
module SaveFile
  def self.save(character, path)
    payload = {
      "name" => character.name,
      "abilities" => character.abilities.transform_keys(&:to_s),
      "hit_points" => character.hit_points,
      "items" => character.backpack.items,
      "treasures" => character.treasures.map { |t| { "name" => t.name, "value" => t.value } }
    }

    File.open(path, "w") do |file|
      file.write(YAML.dump(payload))
    end
  end

  def self.load(path)
    raw = File.read(path)
    data = YAML.safe_load(raw)
    raise SaveFileError, "Corrupt save file: #{path}" unless data.is_a?(Hash)

    build_character(data)
  rescue Errno::ENOENT => error
    raise SaveFileError, "Could not read save file: #{error.message}"
  rescue Psych::SyntaxError => error
    raise SaveFileError, "Corrupt save file: #{error.message}"
  rescue UnknownItemError => error
    raise SaveFileError, "Corrupt save file: #{error.message}"
  end

  def self.build_character(data)
    abilities = (data["abilities"] || {}).transform_keys(&:to_sym)
    backpack = Backpack.new
    (data["items"] || []).each do |name|
      item_named(name)
      backpack.add(name)
    end
    treasures = (data["treasures"] || []).map do |entry|
      Loot::Treasure.new(entry.fetch("name"), entry.fetch("value"))
    end

    Character.new(
      name: data.fetch("name"),
      abilities: abilities,
      backpack: backpack,
      hit_points: data.fetch("hit_points", 10),
      treasures: treasures
    )
  rescue KeyError => error
    raise SaveFileError, "Corrupt save file: #{error.message}"
  end
  private_class_method :build_character
end
```

Look at all the pieces coming together here:

- `transform_keys(&:to_s)` turns symbol keys (`:strength`) into strings (`"strength"`) before dumping, so `YAML.safe_load` doesn't need to allow `Symbol`. On load, `transform_keys(&:to_sym)` turns them back.
- `Errno::ENOENT` is Ruby's system error when a file isn't found, and `Psych::SyntaxError` is what YAML raises on malformed syntax. Rescuing both and raising `SaveFileError` means callers only need to handle your domain error.
- `item_named(name)` validates every item in the save file, catching hand-edited or tampered saves immediately.

Run `bundle exec rake`. Green.

## Part 3: Loading a world from YAML

Now apply the exact same idea to maps. Imagine a dungeon stored as `world.yml`:

```yaml
rooms:
  gate:
    name: castle gate
  courtyard:
    name: courtyard
  storeroom:
    name: storeroom
    items:
      - rope
      - torch
      - key
  tunnel:
    name: crystal tunnel
    dark: true
    monsters:
      - name: goblin
        hit_points: 7
        armor_class: 12
        attack_bonus: 4
        damage: 3
        speed: 12
exits:
  - from: gate
    direction: north
    to: courtyard
  - from: courtyard
    direction: east
    to: storeroom
  - from: storeroom
    direction: down
    to: tunnel
locks:
  - room: storeroom
    direction: down
    dc: 15
```

Because you built `WorldBuilder` in Unit 12, turning that hash into live `Room` and `Monster` objects takes only ~25 lines of code!

### Write the spec first

Add to `spec/world_builder_spec.rb`:

```ruby
  describe ".from_yaml" do
    let(:yaml_map) do
      <<~YAML
        rooms:
          gate:
            name: castle gate
          cellar:
            name: cellar
            dark: true
            items:
              - rope
            monsters:
              - name: giant rat
                hit_points: 3
                armor_class: 10
                attack_bonus: 2
                damage: 2
                speed: 14
        exits:
          - from: gate
            direction: down
            to: cellar
        locks:
          - room: gate
            direction: down
            dc: 12
      YAML
    end

    it "builds a connected world from a YAML string" do
      start = WorldBuilder.from_yaml(yaml_map)

      expect(start.name).to eq("castle gate")
      expect(start.locked?(:down)).to be(true)

      cellar = start.go(:down)
      expect(cellar.name).to eq("cellar")
      expect(cellar).to be_dark
      expect(cellar.items).to eq(["rope"])
      expect(cellar.encounter.map(&:name)).to eq(["giant rat"])
    end
  end
```

(`<<~YAML` is a squiggly heredoc: a multi-line string that automatically strips leading indentation.)

Require `yaml` and `monster` at the top of `lib/world_builder.rb`, and add `from_yaml`:

```ruby
require "yaml"
require_relative "errors"
require_relative "monster"
require_relative "room"

class WorldBuilder
  def self.from_yaml(yaml_text)
    data = YAML.safe_load(yaml_text)
    raise SaveFileError, "Invalid world YAML" unless data.is_a?(Hash)

    build do
      (data["rooms"] || {}).each do |key, attrs|
        monsters = (attrs["monsters"] || []).map do |m|
          Monster.new(
            name: m.fetch("name"),
            hit_points: m.fetch("hit_points"),
            armor_class: m.fetch("armor_class"),
            attack_bonus: m.fetch("attack_bonus"),
            damage: m.fetch("damage"),
            speed: m.fetch("speed", 10)
          )
        end

        room(
          key.to_sym,
          attrs.fetch("name"),
          items: attrs.fetch("items", []),
          monsters: monsters,
          dark: attrs.fetch("dark", false)
        )
      end

      (data["exits"] || []).each do |edge|
        connect(edge.fetch("from").to_sym, edge.fetch("direction").to_sym, edge.fetch("to").to_sym)
      end

      (data["locks"] || []).each do |lock_spec|
        lock(lock_spec.fetch("room").to_sym, lock_spec.fetch("direction").to_sym, dc: lock_spec.fetch("dc"))
      end
    end
  end
```

Look how clean that is: `from_yaml` doesn't duplicate any room-wiring or validation logic—it simply translates the YAML hash into calls to `room`, `connect`, and `lock` inside `WorldBuilder.build`, inheriting all of Unit 12 and Unit 14's checks for free. Run `bundle exec rake`. Green.

## Part 4: `save` and `load` commands in the game

Wire `save` and `load` into `Game` so the player can checkpoint before the vault door.

### Write the spec first

Add `require "tmpdir"` and `require "save_file"` at the top of `spec/game_spec.rb`, and add:

```ruby
  describe "saving and loading" do
    it "saves the hero and restores them later" do
      Dir.mktmpdir do |dir|
        path = File.join(dir, "hero.yml")
        storeroom = Room.new("storeroom", items: ["rope"])
        game = Game.new(storeroom)

        game.handle("take rope")
        expect(game.handle("save #{path}")).to eq("Saved to #{path}.")

        fresh_game = Game.new(Room.new("castle gate"))
        expect(fresh_game.handle("load #{path}")).to eq("Loaded Wren from #{path}.")
        expect(fresh_game.handle("inventory")).to eq("You carry: rope.")
      end
    end

    it "asks for a path when none is given" do
      expect(game.handle("save")).to eq("Save where?")
      expect(game.handle("load")).to eq("Load from where?")
    end
  end
```

Note one small detail in `Game#handle`: `command.strip.downcase.split(/\s+/, 2)` lowercases the whole command. Lowercasing a file path like `/Users/Wren/save.yml` would break case-sensitive filesystems on Linux! Split the raw command *before* lowercasing the verb so `noun` keeps its original casing:

```ruby
  def handle(command)
    raw_verb, noun = command.strip.split(/\s+/, 2)
    verb = raw_verb&.downcase
```

(`&.` is Ruby's safe navigation operator: `nil&.downcase` returns `nil` instead of raising `NoMethodError`.)

Require `save_file` at the top of `lib/game.rb`, add `"save"` and `"load"` to `case verb`, and add the private helpers:

```ruby
    when "save"
      save_game(noun)
    when "load"
      load_game(noun)
```

```ruby
  def save_game(path)
    return "Save where?" if path.nil?

    SaveFile.save(@hero, path)
    "Saved to #{path}."
  end

  def load_game(path)
    return "Load from where?" if path.nil?

    @hero = SaveFile.load(path)
    "Loaded #{@hero.name} from #{path}."
  end
```

And because `SaveFile.load` raises `SaveFileError` (a subclass of `AdventureError`), typing `load missing.yml` during `Game#run` automatically prints `"Error: Could not read save file: ..."` and keeps playing!

Run `bundle exec rake`. All green.

## Run the game

```bash
ruby bin/adventure
```

```
> go north
> go east
> take all
You take: rope, torch, key.
> save wren.yml
Saved to wren.yml.
> quit
Farewell, hero.
```

Inspect the `wren.yml` file you just created (`cat wren.yml`), then delete `wren.yml` before committing so your working tree stays clean.

## Final code

`lib/save_file.rb` and the `WorldBuilder.from_yaml` addition in `lib/world_builder.rb` are shown in full above.

## In the wild

- **Rails' `config/database.yml` and `config/secrets.yml`** are YAML files loaded at boot with `YAML.safe_load`.
- **Safe serialization** is a major security topic in Ruby. Older versions of Rails used `YAML.load` on cookies and parameters, leading to remote code execution vulnerabilities—which is why Ruby 3.1+ made `YAML.safe_load` the default behavior for `YAML.load`. Always serialize plain hashes/arrays rather than raw Ruby objects.
- **`Dir.mktmpdir`** is the standard tool in RSpec and Minitest suites whenever code touches the filesystem, ensuring tests never collide or leave behind temp files.

## Loot (what you learned)

- `File.open(path, "w") { |f| ... }` writes to a file and closes it automatically via `ensure`
- `File.read` and `File.write` handle whole-file I/O cleanly in one call
- `YAML.dump` turns plain hashes and arrays into readable YAML text
- `YAML.safe_load` parses YAML safely without allowing arbitrary Ruby object instantiation
- Serialize to plain hashes with string keys so save formats survive code refactoring
- `Dir.mktmpdir` gives file specs an isolated temporary directory that cleans itself up
- `raw_verb, noun = command.strip.split(/\s+/, 2)` preserves case in file paths and names while still normalizing the verb

## Side quests

- **Save the whole world.** Extend `SaveFile` to save the hero's current room key, unlocked doors, remaining items in rooms, and surviving monsters so loading restores the exact dungeon state.
- **Ship `data/world.yml`.** Move the map from `lib/world.rb` into a `data/world.yml` file and have `build_world` load it with `WorldBuilder.from_yaml(File.read(...))`.
- **Default save slot.** Make `save` and `load` default to `"quicksave.yml"` when no filename is given. Update the specs first.
- **JSON too.** Ruby's `json` standard library (`JSON.pretty_generate` and `JSON.parse`) works on the exact same plain hash payload as YAML. Add `SaveFile.save_json` and `SaveFile.load_json`.

## Next quest

Your progress is safely written to disk. You pocket the save stone, light your torch, and push open the heavy iron door at the back of the gem cavern.

Beyond it lies the **Inner Vault**—and it is not guarded by one stray goblin or giant rat. Castle Oom-Sattum's royal menagerie is down here: armored **Knights**, fire-spitting **Wyverns**, and **Shadow Drakes**, each sharing the core traits of a monster while adding special behaviors of their own. Defining every single creature with `Monster.new(...)` and copy-pasting boilerplate is starting to wear thin. In **Unit 16**, you'll build the **Bestiary** using inheritance, class-level macros, and `define_method`—seeing firsthand how Ruby writes its own methods.

## Save your progress

Make sure any test `wren.yml` file is deleted (`rm -f wren.yml`), check `git status`, then commit and tag it:

```bash
git add .
git commit -m "Add unit 15"
git tag unit-15-done
```

---

*Co-drafted with Claude, an AI assistant made by Anthropic. Edited, revised, and improved with natural, human intelligence.*
