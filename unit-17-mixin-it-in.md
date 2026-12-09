# Unit 17: Mixin’ It In

**Narrative Beat:** You’ve reached the inner keep, where the Royal Guard and the Captain of the Watch bar the corridor to the subterranean vault. The guards fight with the exact same dirty footwork, parry timing, and bruised-knuckle grit that you’ve been practicing since leaving the turnip patch. You aren’t kin to the crown’s hired blades—no shared bloodline, no royal charter—yet when steel meets steel, your bodies obey the exact same laws of momentum and blood loss.

**Ruby Concepts:** Modules as Mixins (`module`, `include`), Composition vs. Inheritance, Method Lookup Chain (`Class#ancestors`), `super` inside Modules.

---

## The Problem: Duplicated Combat Math
In Unit 16, you used class inheritance (`class CastleKnight < Monster`) to build out your bestiary. That works cleanly when creatures share a taxonomy—a Castle Knight *is a* Monster, and a Bog Hound *is a* Monster. 

Now look at `Player` and `Monster`. Your country rube is not a subclass of `Monster`, and a `Monster` is not a `Player`. Yet both classes currently duplicate the exact same combat state and behavior:
* `hp`, `max_hp`, and `attack_power` attributes
* `#take_damage(amount)`
* `#alive?` and `#dead?`
* `#strike(target)`

Copy-pasting those methods across `Player` and `Monster` means fixing a bug in damage calculation requires editing two files. Forcing them under a fake `Creature` superclass muddies your domain model with a meaningless abstraction.

---

## Extracting the `Combatant` Module
Ruby solves horizontal code sharing with **modules**. Unlike a class, a module cannot be instantiated (`Combatant.new` raises a `NoMethodError`). Instead, you mix its methods into any class that needs them using `include`.

Create `lib/combatant.rb`:

```ruby
module Combatant
  attr_accessor :hp, :max_hp, :attack_power

  def initialize_combatant(max_hp:, attack_power:)
    @max_hp = max_hp
    @hp = max_hp
    @attack_power = attack_power
  end

  def take_damage(amount)
    self.hp = [hp - amount, 0].max
  end

  def alive?
    hp > 0
  end

  def dead?
    !alive?
  end

  def strike(target)
    target.take_damage(attack_power)
  end
end
```

Now mix `Combatant` into both `Player` and `Monster`:

```ruby
require_relative "combatant"

class Player
  include Combatant

  attr_reader :name, :inventory

  def initialize(name:, max_hp: 30, attack_power: 6)
    @name = name
    @inventory = []
    initialize_combatant(max_hp: max_hp, attack_power: attack_power)
  end
end
```

```ruby
require_relative "combatant"

class Monster
  include Combatant

  attr_reader :name

  def initialize(name:, max_hp:, attack_power:)
    @name = name
    initialize_combatant(max_hp: max_hp, attack_power: attack_power)
  end
end
```

Because `CastleKnight < Monster`, any subclass of `Monster` automatically inherits `Combatant` as well.

---

## Under the Hood: `ancestors` and the Method Lookup Chain
When you call `knight.take_damage(5)`, Ruby does not guess where that method lives. It walks a strict, linear chain of classes and modules called the **ancestor chain**. Inspect it directly in IRB or a test:

```ruby
CastleKnight.ancestors
# => [CastleKnight, Monster, Combatant, Object, Kernel, BasicObject]
```

Notice where `Combatant` sits: **directly above `Monster` and below `Object`**. 

When you `include` a module in a class, Ruby inserts that module into the inheritance hierarchy right above the including class. This placement has two practical consequences:
1. **Local overrides win:** If `CastleKnight` defines its own `#take_damage` (say, to subtract armor reduction before applying damage), Ruby finds `CastleKnight#take_damage` first and stops searching.
2. **`super` delegates to the mixin:** Inside `CastleKnight#take_damage`, calling `super` walks up the `ancestors` chain and invokes `Combatant#take_damage`.

```ruby
class CastleKnight < Monster
  def take_damage(amount)
    reduced = [amount - 2, 0].max
    super(reduced)
  end
end
```

---

## Test Suite: `spec/combatant_spec.rb`
Write a shared behavioral spec alongside a unit test verifying the lookup chain:

```ruby
require_relative "../lib/combatant"
require_relative "../lib/player"
require_relative "../lib/monster"

RSpec.describe Combatant do
  let(:dummy_class) do
    Class.new do
      include Combatant
      def initialize
        initialize_combatant(max_hp: 20, attack_power: 5)
      end
    end
  end

  it "tracks damage down to a floor of zero" do
    fighter = dummy_class.new
    fighter.take_damage(7)
    expect(fighter.hp).to eq(13)
    expect(fighter).to be_alive

    fighter.take_damage(50)
    expect(fighter.hp).to eq(0)
    expect(fighter).to be_dead
  end

  it "inserts Combatant into the ancestor chain above the including class" do
    expect(Player.ancestors).to include(Combatant)
    expect(Monster.ancestors.index(Combatant)).to be > Monster.ancestors.index(Monster)
  end
end
```

**Checkpoint Challenge:** Build a `Lockable` mixin (`#lock`, `#unlock`, `#locked?`) and include it in both `Door` and `Chest` so the vault entrance and the Captain’s strongbox share the exact same key-turn mechanics without inheriting from each other.
