# Time-loops with past versions of self
A timeloop where you encounter your past self

## Time bubbles
Past versions of you or your actions are contained in a time bubble to preserve the timeline. You can enter a bubble's space as long as you change nothing; changing something causes a time rift that needs to be resolved.

### Changing the past
Resolving a time rift is a re-do event. You make changes, which affect the timeloop, then exit the bubble at the same position to keep the rest of the timeline intact.
So version A of you goes from position X to Y, then the next loop version B comes by and interferes with A and makes him go from X to Z. After that the player is forced to re-do and play as A again and make sure he ends at Y instead of Z.

## Caveats and Paradox Prevention

### Unresolvable Bubbles
The primary paradox risk occurs when version B's interference creates a situation where version A can never reach the original consequence (position Y). For example, B removes a key that A needs to get there.

**Solution**: A "resolution validation" system tracks whether A's required actions are still possible after B's interference, and whether the current bubble state can still lead to the required outcome. If it can't, the game can:
- Force a re-do with a clear explanation of what made the goal unreachable
- Highlight the specific obstacle preventing A from reaching the goal
- Provide hints or alternative approaches that would restore the path to the required outcome
- Allow the player to "reset" the bubble to a previous state within the same loop
- Some required 'canonical' objects like a key cannot be removed

### Intentional Infinite Loops
Players might purposefully create endless loops to exploit game mechanics or avoid consequences.

**Solution**: Implement a "loop efficiency" system that:
- Tracks the number of loops needed to reach the same goal
- Rewards players for achieving goals in fewer loops
- Provides diminishing returns for repeated identical actions
- Could introduce "loop fatigue" where excessive looping reduces effectiveness
- Possibly auto-resolve loop issues by autopathing the player to Y when not resolved 100% at the end of re-do event.

### Performance Considerations
Storing time bubble states can become memory-intensive for bubbles with high activity levels, as each action and state change within the bubble would be preserved for back-reference.

**Solution**:
- Implement state compression for older bubble states
- Use "checkpoint" systems where only key decision points are preserved
- Of a redone loop, only the latest valid (fixed) version is rendered in-game

