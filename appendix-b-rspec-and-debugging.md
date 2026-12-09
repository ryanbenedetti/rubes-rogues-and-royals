# Appendix B: RSpec & Debugging Field Guide

## Running Your Specs

```bash
bundle exec rspec                         # Run the entire test suite
bundle exec rspec spec/cage_spec.rb       # Run a single spec file
bundle exec rspec spec/cage_spec.rb:14    # Run only the example at line 14
bundle exec rspec --format documentation  # Print readable nested spec names
```

---

## Common RSpec Matchers

| Matcher | What It Verifies |
| :--- | :--- |
| `expect(x).to eq(y)` | Value equality (`==`) |
| `expect(x).to be(y)` | Object identity (`equal?`) |
| `expect(fighter).to be_alive` | Predicate method (`fighter.alive?` is truthy) |
| `expect(pack).to include("rope")` | Array, string, or hash membership |
| `expect(list).to contain_exactly(1, 2)` | Same elements in any order |
| `expect { action }.to change(rube, :hp).by(-4)` | State mutation before and after a block |
| `expect { action }.to raise_error(Tazm::WardError, /iron/)` | Specific exception class and message pattern |

---

## Reading Ruby Error Messages

1. **`LoadError: cannot load such file -- ...`**
   Check your `require_relative` path or verify the file exists inside `lib/`.
2. **`NameError: uninitialized constant Tazm::Cage`**
   Either the file wasn't required, or the class wasn't wrapped inside `module Tazm`.
3. **`NoMethodError: undefined method 'strike' for nil`**
   A lookup (like `room.monster` or `inventory.find`) returned `nil` instead of an object. Inspect the variable one line earlier.
4. **`ArgumentError: wrong number of arguments (given 1, expected 0)`**
   Check whether the method signature uses positional parameters `(name)` or keyword parameters `(name:)`.

---

## Interactive Debugging in IRB

Drop into a plain interactive Ruby session and require whichever file you want to inspect:

```bash
irb
```

Inside IRB, load a file from `lib/` using `require_relative`:

```ruby
require_relative "lib/ride_on"
```

Useful inspection tools inside IRB:
* `obj.methods - Object.methods` — list only the methods defined on your object's class and mixins.
* `CastleKnight.ancestors` — inspect the exact method lookup order.
* `method(:take_damage).source_location` — print the exact file path and line number where a method is defined.
