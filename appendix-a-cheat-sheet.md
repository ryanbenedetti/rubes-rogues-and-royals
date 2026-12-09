# Appendix A: The Rube’s Spellbook Cheat Sheet

## Core Idioms & Syntax

| Concept | Ruby Pattern | Example |
| :--- | :--- | :--- |
| **String Interpolation** | `"#{expression}"` | `"#{rube.name} enters the keep."` |
| **Safe Navigation** | `obj&.method` | `room&.north&.name` |
| **Default Assignment** | `var ||= fallback` | `@pack ||= []` |
| **Symbol-to-Proc** | `collection.map(&:method)` | `monsters.map(&:name)` |
| **Keyword Arguments** | `def foo(hp:, power: 5)` | `Monster.new(name: "Imp", hp: 12)` |
| **Guard Clause** | `return if condition` | `raise WardError if locked?` |

---

## Essential `Enumerable` Incantations

```ruby
party.select(&:alive?)                  # Filter matching elements
party.reject(&:dead?)                   # Filter out matching elements
party.map { |m| m.hp * 2 }              # Transform every element
party.find { |m| m.name == "Tazm" }     # First match (or nil)
party.any? { |m| m.hp < 5 }             # True if at least one matches
party.all?(&:alive?)                    # True if every element matches
party.sum(&:attack_power)               # Sum numeric values
party.each_with_object({}) do |m, acc|  # Build a hash cleanly
  acc[m.name] = m.hp
end
```

---

## Class, Inheritance & Mixin Lookup

```ruby
module Combatant
  def take_damage(amount)
    self.hp = [hp - amount, 0].max
  end
end

class Monster
  include Combatant
end

class CastleKnight < Monster
  def take_damage(amount)
    super([amount - 2, 0].max) # Delegates up the ancestor chain
  end
end

CastleKnight.ancestors
# => [CastleKnight, Monster, Combatant, Object, Kernel, BasicObject]
```
