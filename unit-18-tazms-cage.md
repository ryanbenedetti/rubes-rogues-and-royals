# Unit 18: Tazm’s Cage

**Narrative Beat:** Beyond the Captain’s iron door, the air turns hot and smells of sulfur and wet stone. Tazm is coiled inside a massive runed iron cage suspended over a black cistern, his scales dulled by years of siphoning chains. The royal enchanters bound the lock with four interlocking wards—each one tied to the spells you forged across your journey. One clean incantation won't shatter it; you have to weave your entire spellbook together inside a proper namespace, seal your code as a real Ruby gem, and speak the final command to drop the bars.

**Ruby Concepts:** Namespacing (`module Tazm`), Custom Exceptions, Gem Directory Structure (`lib/`, `bin/`, `.gemspec`), Executable Scripts, Packaging (`gem build`).

---

## Namespacing Your World
Up until now, your classes (`Player`, `Monster`, `Room`, `Combatant`) have lived in Ruby’s top-level global namespace. That works fine for a solo script, but the moment you bundle your game as a gem—or load another library that also defines a `Player` or `Room` class—global constants collide.

Wrap your entire codebase in a top-level `Tazm` module namespace:

```ruby
# lib/tazm/combatant.rb
module Tazm
  module Combatant
    # ...
  end
end
```

```ruby
# lib/tazm/player.rb
module Tazm
  class Player
    include Combatant
    # ...
  end
end
```

Now every class has an unambiguous, collision-proof constant path: `Tazm::Player`, `Tazm::Monster`, `Tazm::CastleKnight`, and `Tazm::Combatant`. Inside the `Tazm` module, classes can still refer to sibling constants directly (`Combatant` instead of `Tazm::Combatant`), while outside code uses the full namespace.

---

## The Finale: Breaking the Four Wards
Tazm’s cage requires combining the core mechanics you built across the book—item inspection, state mutation, block/proc spellcasting, and exception handling—into a cohesive finale encounter in `lib/tazm/cage.rb`:

```ruby
module Tazm
  class WardError < StandardError; end

  class Cage
    WARDS = %i[iron salt mirror ash].freeze

    attr_reader :broken_wards

    def initialize
      @broken_wards = []
    end

    def cast_ward_breaker(ward, incantation)
      raise WardError, "Unknown ward: #{ward}" unless WARDS.include?(ward)
      raise WardError, "The #{ward} ward is already shattered." if broken_wards.include?(ward)

      expected_sequence = WARDS[broken_wards.length]
      unless ward == expected_sequence
        raise WardError, "The runes flare! You must break the #{expected_sequence} ward before #{ward}."
      end

      unless incantation.call(ward)
        raise WardError, "Your spell fizzles against the #{ward} sigil."
      end

      @broken_wards << ward
    end

    def open?
      broken_wards == WARDS
    end
  end
end
```

Notice how `Cage` ties together Ruby’s idiomatic strengths:
* **Custom error hierarchy (`Tazm::WardError < StandardError`)** so your game loop can `rescue Tazm::WardError => e` and print diegetic feedback without swallowing real bugs like `NoMethodError`.
* **Callable spell blocks/procs (`incantation.call(ward)`)** allowing the player to pass custom Ruby logic to satisfy each ward’s condition.
* **Immutable constant arrays (`WARDS.freeze`)** protecting the lock sequence from accidental mutation at runtime.

---

## Packaging Your Adventure as a Ruby Gem
A real Ruby project follows a standard layout so anyone can install and run it from the command line:

```text
tazm/
├── bin/
│   └── tazm              # Executable entry point (chmod +x)
├── lib/
│   ├── tazm.rb           # Top-level loader requiring all sub-files
│   └── tazm/
│       ├── version.rb
│       ├── combatant.rb
│       ├── player.rb
│       ├── monster.rb
│       ├── cage.rb
│       └── game.rb
├── spec/
│   └── cage_spec.rb
└── tazm.gemspec          # Gem metadata and file manifest
```

1. **Create the top-level entry file (`lib/tazm.rb`):**

```ruby
require_relative "tazm/version"
require_relative "tazm/combatant"
require_relative "tazm/player"
require_relative "tazm/monster"
require_relative "tazm/cage"
require_relative "tazm/game"

module Tazm
  class Error < StandardError; end
end
```

2. **Create the executable (`bin/tazm`):**

```ruby
#!/usr/bin/env ruby
require "tazm"

Tazm::Game.new.start
```

3. **Define `tazm.gemspec`:**

```ruby
require_relative "lib/tazm/version"

Gem::Specification.new do |spec|
  spec.name          = "tazm"
  spec.version       = Tazm::VERSION
  spec.authors       = ["Benedetti"]
  spec.summary       = "A test-driven Ruby text adventure to free Tazm the dragon."
  spec.files         = Dir["lib/**/*.rb", "bin/*", "README.md"]
  spec.bindir        = "bin"
  spec.executables   = ["tazm"]
  spec.require_paths = ["lib"]
  spec.required_ruby_version = ">= 3.1.0"
end
```

4. **Build and install locally:**

```bash
gem build tazm.gemspec
gem install ./tazm-0.1.0.gem
tazm
```

---

## Final Test Suite: `spec/cage_spec.rb`

```ruby
require "tazm"

RSpec.describe Tazm::Cage do
  subject(:cage) { described_class.new }
  let(:valid_spell) { ->(_ward) { true } }

  it "remains locked until all four wards are broken in order" do
    expect(cage).not_to be_open

    %i[iron salt mirror].each do |ward|
      cage.cast_ward_breaker(ward, valid_spell)
      expect(cage).not_to be_open
    end

    cage.cast_ward_breaker(:ash, valid_spell)
    expect(cage).to be_open
  end

  it "raises a WardError when wards are struck out of sequence" do
    expect {
      cage.cast_ward_breaker(:salt, valid_spell)
    }.to raise_error(Tazm::WardError, /iron ward before salt/)
  end

  it "raises a WardError when the spell block returns false" do
    fizzle = ->(_ward) { false }
    expect {
      cage.cast_ward_breaker(:iron, fizzle)
    }.to raise_error(Tazm::WardError, /fizzles/)
  end
end
```

**Epilogue:** With the fourth ward shattered, the iron bars groan apart and drop into the black water below. Tazm uncoils, shakes the dust of the crown’s chains from his wings, and looks down at the turnip farmer holding a glowing spellbook—and a fully tested, packaged Ruby gem.
