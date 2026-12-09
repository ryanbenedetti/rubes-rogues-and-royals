# Unit 11: The Turn Order

*Concepts: writing your own `each`, `yield`, `include Enumerable`, `sort_by`, `sort_by.with_index`, comparing arrays, `find`, `first`, `none?`*

## The story so far

You scoop up the goblin's treasure and creep deeper into the tunnel. The crystal throws your lantern light back at you from every side, so for a moment you can't tell how many of the shapes ahead are goblins and how many are reflections.

It turns out to be both. Goblins don't live alone. A cluster of them share the next stretch of tunnel, and a giant rat that bolts around their ankles. The question isn't whether you can fight anymore. It's **who strikes first**, and how you keep track of a whole group at once.

Until now, a room could hold one monster. That won't do. A room needs to hold a *crowd*, hand them out one at a time, and tell you what order they act in.

## The quest log

By the end of this unit, these specs will pass:

- [ ] A monster has a speed
- [ ] An encounter holds monsters and hands them out one at a time with `each`
- [ ] An encounter answers collection questions (`map`, `find`, `count`) without extra code
- [ ] Monsters act fastest first, and monsters of equal speed act in the order they arrived
- [ ] A room holds an encounter, and narrates who is lurking in it
- [ ] `attack goblin` picks a target, and then every surviving monster strikes back, fastest first
- [ ] A fight can end mid-round if the hero falls

## Before you start

Run `bundle exec rake`. Everything from Units 1 through 10 should be green. All new code goes in `lib/` and `spec/`.

## Part 1: Speed

Add a spec to `spec/monster_spec.rb`:

```ruby
  it "has a speed, which is 10 unless it's told otherwise" do
    expect(goblin.speed).to eq(10)

    rat = Monster.new(name: "giant rat", hit_points: 3, armor_class: 10,
                      attack_bonus: 2, damage: 2, speed: 14)

    expect(rat.speed).to eq(14)
  end
```

```
NoMethodError:
  undefined method 'speed' for an instance of Monster
```

In `lib/monster.rb`, add `:speed` to the `attr_reader` and a keyword with a default:

```ruby
  attr_reader :name, :hit_points, :armor_class, :attack_bonus, :damage, :speed

  def initialize(name:, hit_points:, armor_class:, attack_bonus:, damage:, speed: 10)
    # ...
    @speed = speed
  end
```

Green. Every existing monster in your specs gets a speed of 10, because the default means nothing else had to change.

## Part 2: An encounter

Here's the design problem. A room needs to hold several monsters. You could give it an array and let everything reach inside, but then every part of the game that cares about monsters (the room, the game, the narrator) has to know it's an array. If you ever want to change how monsters are stored, you'd have to change all of them.

Instead, make a small class whose whole job is *being a group of monsters*. Anything that wants the monsters asks the group.

### Write the spec first

Create `spec/encounter_spec.rb`:

```ruby
require "encounter"
require "monster"

RSpec.describe Encounter do
  let(:goblin) do
    Monster.new(name: "goblin", hit_points: 7, armor_class: 12,
                attack_bonus: 4, damage: 3, speed: 12)
  end
  let(:rat) do
    Monster.new(name: "giant rat", hit_points: 3, armor_class: 10,
                attack_bonus: 2, damage: 2, speed: 14)
  end
  let(:bat) do
    Monster.new(name: "cave bat", hit_points: 2, armor_class: 13,
                attack_bonus: 3, damage: 1, speed: 14)
  end
  let(:encounter) { Encounter.new([goblin, rat]) }

  it "is over when it holds no monsters" do
    expect(Encounter.new).to be_over
    expect(encounter).not_to be_over
  end
end
```

```
LoadError:
  cannot load such file -- encounter
```

Create `lib/encounter.rb`, and follow the errors you already know how to read (`ArgumentError`, then `NoMethodError`):

```ruby
class Encounter
  def initialize(monsters = [])
    @monsters = monsters.dup
  end

  def over?
    @monsters.empty?
  end
end
```

(`dup` makes a copy of the array, so changing the encounter can't change the array someone else passed in. You met that trick in Unit 5.) Green.

### Hand them out, one at a time

Now the interesting part. Add a spec that uses an RSpec matcher you haven't met, one built for blocks:

```ruby
  it "hands its monsters out one at a time" do
    expect { |block| encounter.each(&block) }
      .to yield_successive_args(goblin, rat)
  end
```

`yield_successive_args` checks that a method calls its block once for each of the given values, in order. RSpec makes up a special block, hands it to `each` as `&block`, and watches what comes through.

```
NoMethodError:
  undefined method 'each' for an instance of Encounter
```

You've called `each` on arrays hundreds of times. Now you'll write one. The key is the word **`yield`**: it means "pause here and run the block that was attached to this method call, handing it these values."

```ruby
  def each
    return enum_for(:each) unless block_given?

    @monsters.each { |monster| yield monster }
  end
```

The caller's block gets each monster in turn, just as it would from an array. (`return enum_for(:each) unless block_given?` is Ruby's standard idiom so calling `encounter.each` without a block returns an `Enumerator` instead of crashing, just like `Array#each` does.) Run `bundle exec rake`. Green.

There's nothing special about Ruby's built-in `each`. It does exactly this: it loops over its contents, and `yield`s each one. When you wrote `pack.each do |item| ... end` in Unit 5, the block was run by a `yield` inside `Array#each`.

### Free methods

Here's the payoff. Add a spec:

```ruby
  it "answers collection questions once it can each" do
    expect(encounter.map(&:name)).to eq(["goblin", "giant rat"])
    expect(encounter.find { |monster| monster.name == "giant rat" }).to be(rat)
    expect(encounter.count).to eq(2)
    expect(encounter.first).to be(goblin)
  end
```

```
NoMethodError:
  undefined method 'map' for an instance of Encounter
```

You haven't written `map`, `find`, `count`, or `first`. But Ruby has a module called **`Enumerable`** that contains dozens of them (`select`, `reject`, `map`, `reduce`, `partition`, `sort_by`, `min_by`, `any?`, and many more you used in earlier units). Every one of them is built on one assumption: *the class has an `each` method that yields the elements.* If yours does, you can mix `Enumerable` in:

```ruby
class Encounter
  include Enumerable

  # ...
end
```

Run `bundle exec rake`. Green. Four new methods, no new code. Arrays and hashes get these methods the same way: they have an `each`, and they include `Enumerable`.

### Peek behind the curtain

Don't take it on faith. Temporarily change `each` to announce itself:

```ruby
  def each
    return enum_for(:each) unless block_given?

    @monsters.each do |monster|
      puts "each yields #{monster.name}"
      yield monster
    end
  end
```

Run the "collection questions" example (`bundle exec rspec spec/encounter_spec.rb -e collection`):

```
each yields goblin
each yields giant rat
each yields goblin
each yields giant rat
...
```

Every Enumerable method is calling *your* `each` behind the scenes. Take the `puts` back out. (And for the really curious, try commenting out `each` entirely. The error comes from inside `map`: it can't find the `each` it depends on.)

### Add, remove, and a tidier `over?`

Two more specs:

```ruby
  it "can have monsters join it" do
    encounter.add(bat)

    expect(encounter.map(&:name)).to eq(["goblin", "giant rat", "cave bat"])
  end

  it "can lose a monster" do
    encounter.remove(goblin)

    expect(encounter.map(&:name)).to eq(["giant rat"])
  end
```

```ruby
  def add(monster)
    @monsters << monster
  end

  def remove(monster)
    @monsters.delete(monster)
  end
```

`delete` removes monsters that are `==` to the one you give it. Plain objects are only equal to themselves, so removing one goblin never removes another that happens to look the same. Green.

Now that the encounter is `Enumerable`, `over?` can ask *itself* a question instead of reaching for the array. `none?` with no block asks "are there no elements?":

```ruby
  def over?
    none?
  end
```

Run `bundle exec rake`. Still green. The encounter no longer needs to touch `@monsters` for that. That's what good encapsulation buys you: you could swap the array for something else, and only `each`, `add`, and `remove` would have to change.

## Part 3: Who goes first?

Monsters act in order of speed, fastest first. Add specs:

```ruby
  describe "#turn_order" do
    it "puts the fastest monster first" do
      expect(encounter.turn_order).to eq([rat, goblin])
    end

    it "keeps monsters of equal speed in the order they arrived" do
      encounter.add(bat)

      expect(encounter.turn_order).to eq([rat, bat, goblin])
    end
  end
```

The rat and the bat are both speed 14, and the rat arrived first, so it goes first.

```
NoMethodError:
  undefined method 'turn_order' for an instance of Encounter
```

`sort_by` sorts a collection by whatever the block returns, smallest first. To get the *fastest* first, sort by the negative of the speed:

```ruby
  def turn_order
    sort_by { |monster| -monster.speed }
  end
```

(`sort_by` is an `Enumerable` method too, so `self` is the thing being sorted.) Run `bundle exec rake`. It probably passes.

But there's a catch. Ruby's documentation says `sort_by` is **not guaranteed to be stable**. That means when two elements sort equally, there's no promise about which comes first. Your spec may pass today because of how Ruby's sorting algorithm happens to behave on three elements, and fail somewhere else. A test that passes by luck is a bad test.

The fix is to make ties impossible. Give each monster a second sorting key: its position. Arrays compare element by element, so `[-14, 1]` sorts before `[-14, 2]`:

```ruby
[-14, 1] <=> [-14, 2]    # => -1
[-14, 2] <=> [-12, 0]    # => -1
```

And `sort_by.with_index` hands the block each element *and* its position:

```ruby
  def turn_order
    sort_by.with_index { |monster, index| [-monster.speed, index] }
  end
```

Now the order is fully decided: speed first, then arrival order. Run `bundle exec rake`. Green, and this time it isn't luck.

## Part 4: A room holds an encounter

Update the room's specs **first**. Replace the two monster examples you wrote in Unit 9 with these, in `spec/room_spec.rb`:

```ruby
  it "has no monsters unless some are placed in it" do
    expect(courtyard.encounter).to be_over
  end

  it "can hold monsters" do
    goblin = Monster.new(name: "goblin", hit_points: 7, armor_class: 12, attack_bonus: 4, damage: 3)
    rat = Monster.new(name: "giant rat", hit_points: 3, armor_class: 10, attack_bonus: 2, damage: 2)
    room = Room.new("crystal tunnel", monsters: [goblin, rat])

    expect(room.encounter.map(&:name)).to eq(["goblin", "giant rat"])
  end
```

Require `encounter` at the top of `lib/room.rb`, and replace the `monster` accessor:

```ruby
require_relative "encounter"
require_relative "narrator"

class Room
  # ...
  attr_reader :name, :items, :encounter

  def initialize(name, items: [], monsters: [])
    @name = name
    @items = items
    @encounter = Encounter.new(monsters)
    @exits = {}
    @locks = {}
  end
```

(Remove `attr_accessor :monster`.) Green.

### Narrating a crowd

"A goblin lurks here" was fine for one. For several, we want:

- `A goblin lurks here.`
- `A goblin and a giant rat lurk here.`
- `A goblin, a giant rat, and a cave bat lurk here.`

Notice the verb changes too. That's a table spec, like you wrote in Unit 7. Add to `spec/narrator_spec.rb`:

```ruby
RSpec.describe "describe_lurkers" do
  [
    ["one monster", ["goblin"], "A goblin lurks here."],
    ["two monsters", ["goblin", "giant rat"], "A goblin and a giant rat lurk here."],
    ["three monsters", ["goblin", "giant rat", "cave bat"],
     "A goblin, a giant rat, and a cave bat lurk here."]
  ].each do |label, names, expected|
    it "narrates #{label}" do
      expect(describe_lurkers(names)).to eq(expected)
    end
  end
end
```

```ruby
def describe_lurkers(names)
  things = names.map { |name| "a #{name}" }
  list =
    if things.size <= 2
      things.join(" and ")
    else
      "#{things[0...-1].join(", ")}, and #{things.last}"
    end
  verb = names.size == 1 ? "lurks" : "lurk"

  "#{list.sub("a ", "A ")} #{verb} here."
end
```

A few things are worth a look. `things[0...-1]` means "everything but the last." `if` is an expression in Ruby, so you can assign its result straight to `list`. And `sub` replaces only the *first* match, which turns the leading `a ` into `A `. Run `bundle exec rake`. Green.

## Part 5: A round of combat

Now the game. This changes behavior you specified in Units 9 and 10, so **change the specs first**. In `spec/game_spec.rb`, replace the `describe "a fight"` group:

```ruby
  describe "a fight" do
    let(:goblin) do
      Monster.new(name: "goblin", hit_points: 7, armor_class: 12,
                  attack_bonus: 4, damage: 3, speed: 12)
    end
    let(:rat) do
      Monster.new(name: "giant rat", hit_points: 3, armor_class: 10,
                  attack_bonus: 2, damage: 2, speed: 14)
    end
    let(:wren) { Character.new(name: "Wren", abilities: { strength: 8, dexterity: 14 }) }
    let(:monsters) { [goblin] }
    let(:tunnel) { Room.new("crystal tunnel", monsters: monsters) }
    let(:rolls) { [] }
    let(:game) { Game.new(tunnel, hero: wren, roller: loaded_dice(*rolls)) }

    it "mentions a lone monster when you look" do
      expect(game.handle("look")).to include("A goblin lurks here.")
    end

    it "mentions every monster when you look" do
      crowd = Game.new(Room.new("crystal tunnel", monsters: [goblin, rat]), hero: wren)

      expect(crowd.handle("look")).to include("A goblin and a giant rat lurk here.")
    end

    it "lets you strike, and then the monster strikes back" do
      rolls.push(15, 3)

      expect(game.handle("attack")).to eq(
        "Wren rolls 15 and hits for 4.\nThe goblin rolls 3 and misses."
      )
      expect(goblin.hit_points).to eq(3)
    end

    it "hurts you when the monster hits" do
      rolls.push(2, 10)

      expect(game.handle("attack")).to eq(
        "Wren rolls 2 and misses.\nThe goblin rolls 10 and hits for 3."
      )
      expect(wren.hit_points).to eq(7)
    end

    it "defeats the monster, clears it from the room, and takes its loot" do
      rolls.push(15, 3, 15, 4)

      game.handle("attack")

      expect(game.handle("attack")).to eq(
        "Wren rolls 15 and hits for 4.\n" \
        "The goblin is defeated!\n" \
        "It drops a jade idol (worth 40)."
      )
      expect(game.handle("look")).not_to include("goblin")
      expect(game.handle("hoard")).to include("jade idol (worth 40)")
    end

    it "lets you choose your target" do
      rolls.push(15, 2, 3)
      crowd = Game.new(Room.new("crystal tunnel", monsters: [goblin, rat]),
                       hero: wren, roller: loaded_dice(*rolls))

      expect(crowd.handle("attack giant rat")).to eq(
        "Wren rolls 15 and hits for 4.\n" \
        "The giant rat is defeated!\n" \
        "It drops a glass bead (worth 5).\n" \
        "The goblin rolls 3 and misses."
      )
    end

    it "strikes the first monster when you don't choose, and the fastest strikes back first" do
      rolls.push(15, 19, 3)
      crowd = Game.new(Room.new("crystal tunnel", monsters: [goblin, rat]),
                       hero: wren, roller: loaded_dice(*rolls))

      expect(crowd.handle("attack")).to eq(
        "Wren rolls 15 and hits for 4.\n" \
        "The giant rat rolls 19 and hits for 2.\n" \
        "The goblin rolls 3 and misses."
      )
      expect(goblin.hit_points).to eq(3)
      expect(wren.hit_points).to eq(8)
    end

    it "ends the round when you fall, without waiting for the rest" do
      hurt_wren = Character.new(name: "Wren", abilities: { strength: 8, dexterity: 14 },
                                hit_points: 2)
      rolls.push(1, 19)
      doomed = Game.new(Room.new("crystal tunnel", monsters: [goblin, rat]),
                        hero: hurt_wren, roller: loaded_dice(*rolls))

      expect(doomed.handle("attack")).to eq(
        "Wren rolls 1 and misses.\n" \
        "The giant rat rolls 19 and hits for 2.\n" \
        "You collapse in the glittering dark. Game over."
      )
      expect(doomed).to be_finished
    end

    it "has nothing to fight in a quiet room" do
      quiet = Game.new(Room.new("courtyard"), hero: wren)

      expect(quiet.handle("attack")).to eq("There is nothing to fight here.")
    end

    it "doesn't attack something that isn't there" do
      expect(game.handle("attack dragon")).to eq("You don't see dragon here.")
    end

    it "says you have found nothing before you've found anything" do
      expect(game.handle("hoard")).to eq("You haven't found any treasure yet.")
    end
  end
```

Look at what the loaded dice give you. In "strikes the first monster," the sequence `15, 19, 3` means: *your* roll, then the *rat's* roll, then the *goblin's*. If the turn order were wrong, the rat's 19 would be rolled by the goblin, and the spec would fail. And in "ends the round when you fall," there's no third roll at all. If the goblin tried to attack, the dice would run out. The spec proves the round stops.

Update the walkthrough spec for the new tunnel too. The goblin and the rat are both there now:

```ruby
  it "fights the monsters in the crystal tunnel" do
    input = StringIO.new("go north\ngo east\npick down\ngo down\nattack goblin\nattack goblin\nquit\n")
    output = StringIO.new
    dice = loaded_dice(20, 15, 3, 3, 15, 6, 3)
    game = Game.new(build_world, roller: dice, input: input, output: output)

    game.run

    expect(output.string).to include("A goblin and a giant rat lurk here.")
    expect(output.string).to include("The goblin is defeated!")
    expect(output.string).to include("It drops a dragon scale (worth 100).")
  end
```

Run the specs. You'll get a pile of failures, and every one of them points at `@room.monster`. Now update `lib/game.rb`. `look` uses the new narration:

```ruby
  def look
    text = @room.describe
    text += "\nYou see: #{@room.items.join(", ")}." unless @room.items.empty?
    text += "\n#{describe_lurkers(@room.encounter.map(&:name))}" unless @room.encounter.over?
    text
  end
```

And `attack` becomes three short methods plus a coordinator. Breaking the round into small, named steps makes it much easier to read:

```ruby
  def attack(target_name)
    encounter = @room.encounter
    return "There is nothing to fight here." if encounter.over?

    target = pick_target(encounter, target_name)
    return "You don't see #{target_name} here." if target.nil?

    lines = [describe_attack(@hero.name, @hero.attack(target, roller: @roller))]
    lines.concat(defeat(target, encounter)) if target.defeated?
    lines.concat(counterattacks(encounter))
    lines.join("\n")
  end

  def pick_target(encounter, name)
    name ? encounter.find { |monster| monster.name == name } : encounter.first
  end

  def defeat(monster, encounter)
    encounter.remove(monster)
    treasure = Loot.drop(roller: @roller)
    @hero.treasures << treasure

    [
      "The #{monster.name} is defeated!",
      "It drops a #{treasure.name} (worth #{treasure.value})."
    ]
  end

  def counterattacks(encounter)
    lines = []
    encounter.turn_order.each do |monster|
      lines << describe_attack("The #{monster.name}", monster.attack(@hero, roller: @roller))
      next if @hero.alive?

      @finished = true
      lines << "You collapse in the glittering dark. Game over."
      break
    end
    lines
  end
```

(`concat` adds all the elements of one array onto another. `next` skips to the next pass through a block, and `break` leaves it.)

Finally, update the world in `lib/world.rb`. The tunnel now has both monsters:

```ruby
  goblin = Monster.new(name: "goblin", hit_points: 7, armor_class: 12,
                       attack_bonus: 4, damage: 3, speed: 12)
  rat = Monster.new(name: "giant rat", hit_points: 3, armor_class: 10,
                    attack_bonus: 2, damage: 2, speed: 14)
  tunnel = Room.new("crystal tunnel", monsters: [goblin, rat])
```

Run `bundle exec rake`. All green.

## Run the game

```bash
ruby bin/adventure
```

```
> go down
You stand in the Crystal Tunnel. Exit: up.
A goblin and a giant rat lurk here.
> attack giant rat
Wren rolls 17 and hits for 4.
The giant rat is defeated!
It drops a copper coin (worth 2).
The goblin rolls 11 and hits for 3.
> attack
Wren rolls 5 and misses.
The goblin rolls 2 and misses.
```

Armor from the armory helps a lot here. And note the rat dies in a single hit, so killing it first removes the fastest attacker. Tactics have arrived.

## Final code

`lib/encounter.rb`:

```ruby
# A group of monsters in one place.
#
# It hands out its monsters through #each, so it can include Enumerable
# and answer questions like #map, #find, and #count without extra code.
class Encounter
  include Enumerable

  # @param monsters [Array<Monster>]
  def initialize(monsters = [])
    @monsters = monsters.dup
  end

  # Yields each monster, in the order they arrived.
  def each
    return enum_for(:each) unless block_given?

    @monsters.each { |monster| yield monster }
  end

  def add(monster)
    @monsters << monster
  end

  def remove(monster)
    @monsters.delete(monster)
  end

  # @return [Boolean] true when there is nothing left to fight
  def over?
    none?
  end

  # @return [Array<Monster>] fastest first, ties broken by arrival order
  def turn_order
    sort_by.with_index { |monster, index| [-monster.speed, index] }
  end
end
```

## In the wild

- **Many things in Ruby are collections that `each` and include `Enumerable`:** arrays, hashes, ranges, `Struct`, `Set`, and even files (each line is an element). Rails query results behave like collections too, so you can `map` and `select` over them.
- **Writing your own `each` is how Ruby code stays flexible.** A method that says "give me anything I can `each` over" accepts arrays, hashes, and your own collections alike.
- **Stable sorts matter** whenever you sort things a user can see. The index trick (`sort_by.with_index { [key, index] }`) is the standard way to get one in Ruby.

## Loot (what you learned)

- `yield` runs the block that was attached to the method call, with the values you give it
- Your own `each` is just a loop that yields each element (and returns `enum_for(:each)` when no block is given)
- `include Enumerable` gives a class dozens of methods, as long as it has an `each`
- Every Enumerable method calls your `each` behind the scenes
- `none?`, `find`, `first`, `count`, `map`, and `sort_by` all work on your own collection
- `sort_by` sorts smallest first, so a negative key sorts largest first
- `sort_by` isn't stable, so add the index as a tie-breaker: `sort_by.with_index { [key, index] }`
- Arrays compare element by element
- Hiding the array behind a class means only that class knows how monsters are stored
- Breaking a long method into small named steps makes it easier to read
- A run of loaded dice lets a spec prove the exact order things happen in

## Side quests

- **Write your own `select`.** Add `my_select` to `Encounter` using only `each` and `yield`. Hint: start with an empty array, run `each`, and add the monsters for which the block returns something truthy. Then do `my_map` and `my_find`.
- **Number the targets.** Make `look` show `1. goblin`, `2. giant rat`. Hint: `each_with_index` or `map.with_index(1)`. Then let `attack 2` pick the second monster.
- **Real initiative.** Instead of a fixed speed, have each monster roll a d20 plus its speed modifier for the order. Hand the dice in, as always. What gets harder to test? What does it do to your loaded dice sequences?
- **The weakest first.** Add a `weakest` method to `Encounter` using `min_by`. Use it to pick the target when the player doesn't choose.
- **A warning about `Comparable`.** Give `Monster` a `<=>` method that compares speeds, and `include Comparable`. Then try `encounter.remove(goblin)` with two goblins of equal speed. What happens, and why? (Hint: `Comparable` also defines `==`.)

## Next quest

The last goblin falls, and the tunnel is still. You stand there breathing, surrounded by a hundred crystal copies of a tired hero. Ahead, the tunnel opens into a cavern, and the glitter fades into dark.

Your world is growing: gates, halls, storerooms, tunnels, and each one is built with a line or three of fiddly setup code in `build_world`. Adding the cavern means yet another `Room.new` and another `connect`. There has to be a nicer way for a game designer to write a map. In **Unit 12**, you'll build a little language for it, using blocks in a whole new way.

## Save your progress

When all specs are green, commit and tag it:

```bash
git add .
git commit -m "Add unit 11"
git tag unit-11-done
```

---

*Co-drafted with Claude, an AI assistant made by Anthropic. Edited, revised, and improved with natural, human intelligence.*
