# Unit 01: Ride On

**Narrative Beat:** Mist hangs over the turnip patch as the royal tax wagon rolls toward Castle Oom-Sattum. The villagers have heard rumors of **Tazm**—an ancient creature chained in the cisterns beneath the keep, his powers siphoned for some sinister royal plan.

You have no sword, no steed, and only two copper pieces in a ragged pouch. In your pack, there's a stolen spellbook -- not stolen by you, but stolen nonetheless. Can you hear its blank pages rustling, breathing? Can you hear an invisible quill scrawling invisible words of power? If you want to crack the iron wards below the castle, you need visible spells to memorize and cast.

**Ruby Concepts:** Interactive Ruby (`irb` REPL), Expressions & Return Values (`=>`), String Multiplication, Project Layout (`lib/` vs. `spec/`), Red → Green TDD Cycle, Running a Ruby Script (`puts`).

---

## 1. Strike a Spark in `irb`
An interactive Ruby session gives you instant feedback—every expression you type is read, evaluated, and printed right back to your screen.

1. Open your terminal and launch `irb`:
   ```bash
   irb
   ```
2. Your prompt may look like `>>` or `irb(main):001:0>`. Either way, Ruby is waiting for an expression. Try using it as a travel calculator to divide rations:
   ```ruby
   24 / 3
   # => 8
   ```
   Notice that Ruby evaluates the expression and prints the result on the next line after `=>`.
3. **Your turn:** Compute how many copper pieces you would earn if you sold 18 bushels of turnips at 4 coppers a bushel.
4. Create a string literal with your rube's rallying cry, then multiply a character string by a number and assign it to a variable to sketch the muddy road ahead:
   ```ruby
   "Tazm will fly free!"
   # => "Tazm will fly free!"

   road = "=" * 25
   # => "========================="
   ```
   *(Tip: Use the Up and Down arrow keys to cycle through your previous `irb` lines.)*
5. Exit `irb` when you're ready to write real project code:
   ```ruby
   exit
   ```
   *(On macOS or Linux, pressing `Ctrl+D` also exits `irb`.)*

---

## 2. Your First Failing Spec (`Red`)
`irb` is great for testing sparks, but everything vanishes when you close the session—and we never trust a spell we haven't tested. In test-driven development, you write (or run) a failing expectation **before** writing implementation code.

Inspect `spec/ride_on_spec.rb`:

```ruby
require_relative "../lib/ride_on"

RSpec.describe "Ride On" do
  it "announces the departure and draws a 25-character road banner" do
    expect(departure_banner).to eq(
      "Leaving the turnip patch behind—onward to Castle Oom-Sattum!\n" +
      ("=" * 25)
    )
  end
end
```

Run the test suite from your terminal:

```bash
bundle exec rspec
```

RSpec fails immediately with a `LoadError: cannot load such file -- .../lib/ride_on`. Read that error message carefully: Ruby is telling you exactly what is missing.

---

## 3. Make It Green & Run Your Program (`Green`)
Create `lib/ride_on.rb` and write just enough Ruby to satisfy the spec. Notice that unlike `irb`, a `.rb` file does not auto-print every line—we return a value from our helper method so RSpec can inspect it, and use `puts` when running the file directly from the terminal:

```ruby
def departure_banner
  "Leaving the turnip patch behind—onward to Castle Oom-Sattum!\n" + ("=" * 25)
end

puts departure_banner if __FILE__ == $PROGRAM_NAME
```

1. Run RSpec again to watch the test turn green:
   ```bash
   bundle exec rspec
   # => 1 example, 0 failures
   ```
2. Now run `lib/ride_on.rb` directly as a standalone Ruby program from your terminal:
   ```bash
   ruby lib/ride_on.rb
   ```
   Because `__FILE__ == $PROGRAM_NAME` is true when you invoke the file directly (and false when RSpec requires it), your terminal prints:
   ```text
   Leaving the turnip patch behind—onward to Castle Oom-Sattum!
   =========================
   ```

---

## Checkpoint Challenge
Can you refactor `("=" * 25)` inside `departure_banner` using at least one other Ruby expression that produces 25 equal signs (such as `Array.new(25, "=").join`), while keeping `bundle exec rspec` green? Once your tests pass, ride on to **Unit 02: The Narrator**.
