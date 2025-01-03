# Use counters over iterators

Avoid triggers or effects that count things. Instead, set up a system of effects to increment a variable in the scope (planet, country) and then refer to that variable for a counter.

**Example: How many districts are there on the planet?**

**Standard solution**: Use a built-in script value to count districts on the planet

**Better solution**: on district built and destroyed, fire a custom on_action that increments or decrements a "num_districts" variable on the planet. Then, any time you need to know how many districts are on the planet, you refer to the value of num_districts and do not use the script value. This is O(1) versus O(n)

# Make use of custom on_actions

Example: If the last district destroyed on a planet was one in a list, then run an event

**Standard solution**: Switch on last district destroyed, or an OR block checking last district destroyed with entries for all districts that the event should be fired for

**Performant solution**: on district destroyed, fire a custom on_action that links to the desired event

Reasoning: While iterating over a list is fine, it is still O(n) time complexity. Arguably, a very small list of 10 items is not worth refactoring. However, firing an event directly from district on_destroyed block is O(1)
