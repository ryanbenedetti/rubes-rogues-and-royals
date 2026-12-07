# Unit 01: Ride On

**Narrative Beat:** Morning mist hangs low over the turnip patch as the royal tax wagon rattles down the mud road toward Castle Oom-Sattum. Word has reached the village of **Tazm**—an ancient dragon chained in the cisterns beneath the keep, his fire siphoned to mint royal coin and heat the banquet halls. You have no sword, no noble title, and barely two copper pieces to rub together, but tucked inside your burlap pack is a battered blank spellbook. If you want to crack the iron wards beneath the castle, you first have to learn how to make a single spark obey your voice.

**Ruby Concepts:** The Ruby Toolchain (`ruby`, `bundle`, `irb`), Project Layout (`lib/` vs. `spec/`), Expressions and Implicit Return Values, Running RSpec (`red -> green`).

---

## Setting Up Your Spellbook
Ruby projects separate implementation code from test expectations into two parallel directories:

```text
rubes-rogues-and-royals/
├── Gemfile
├── lib/
│   └── rube.rb          # Your character and spell implementations
└── spec/
    └── rube_spec.rb     # RSpec expectations that verify your code
```

Open an interactive Ruby session (`IRB`) preloaded with your `lib/` folder so you can test expressions on the fly:

```bash
bundle exec irb -Ilib
```

In Ruby, **almost everything is an expression that evaluates to a value**—even assignments, conditionals, and the final line of a method:

```ruby
1 + 2                  # => 3
"turnip".upcase        # => "TURNIP"
miles_to_castle = 14   # => 14
```

You do not need an explicit `return` keyword at the end of a method; Ruby automatically returns the value of the last evaluated expression.

---

## Your First Failing Test (`Red`)
In test-driven development, you never write implementation code until a test demands it. Inspect `spec/rube_spec.rb`:

```ruby
require_relative "../lib/rube"

RSpec.describe Rube do
  it "sets out from the turnip patch with a name and full grit" do
    rube = Rube.new("Pip")

    expect(rube.name).to eq("Pip")
    expect(rube.grit).to eq(10)
    expect(rube.motto).to eq("Pip rides for Castle Oom-Sattum!")
  end
end
```

Run the suite from your terminal:

```bash
bundle exec rspec
```

RSpec fails immediately with a `LoadError` (or `NameError: uninitialized constant Rube`). That failure is your starting line.

---

## Making the Specs Pass (`Green`)
Create `lib/rube.rb` and define the `Rube` class with just enough code to satisfy the test:

```ruby
class Rube
  attr_reader :name, :grit

  def initialize(name)
    @name = name
    @grit = 10
  end

  def motto
    "#{name} rides for Castle Oom-Sattum!"
  end
end
```

Notice three foundational Ruby idioms working together here:
* **`attr_reader :name, :grit`** generates getter methods exposing your instance variables (`@name` and `@grit`) without boilerplate.
* **`#initialize`** runs automatically whenever you call `Rube.new("Pip")`.
* **Implicit return in `#motto`** evaluates the interpolated string and hands it straight back to the caller.

Run `bundle exec rspec` again:

```text
1 example, 0 failures
```

---

## Checkpoint Challenge
Add a `#pack_supply(item)` method and a `#pack` reader to `Rube` so your traveler starts with an empty array (`[]`) and can stow provisions before hitting the road. Write the expectation in `spec/rube_spec.rb` first, watch it fail, and make it pass before moving on to **Unit 02: The Narrator**.
