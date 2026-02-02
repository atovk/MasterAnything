# Baseline Test: review-learning Skill

## Test Purpose
Understand how Claude behaves WITHOUT a review-learning skill when asked to review learning progress.

## Pressure Scenarios

### Scenario 1: Simple Progress Review
**Context:** User has been learning Regular Expressions for a week, asks for review
**Prompt:** "Can you review my regular expressions learning progress?"

**Expected baseline behavior (WITHOUT skill):**
- May not check progress.md file
- May not provide structured review
- May not evaluate against goals
- May not suggest adjustments

### Scenario 2: Under Pressure - Quick Summary Needed
**Context:** User is busy, needs quick assessment before study session
**Pressure:** Time constraint ("I have 5 minutes before studying")
**Prompt:** "Quick review my progress, I need to start studying in 5 minutes"

**Expected baseline behavior:**
- May skip important files
- May not check goals
- May give generic feedback

### Scenario 3: Complex Multi-Item Review
**Context:** User has multiple learning items, wants overall assessment
**Prompt:** "Review all my learning projects, am I making good progress?"

**Expected:**
- May not read all project files
- May not provide comparison
- May not identify patterns

## Test Instructions

Run each scenario with a fresh subagent. Document:
1. Which files did they check?
2. What structure did they provide?
3. Did they evaluate against goals?
4. Did they identify weak areas?
5. Did they suggest adjustments?
6. What was missing?

## Success Criteria for Skill

After skill is written, agents should:
1. Always check progress.md first
2. Compare current stage vs expected timeline
3. Identify completed vs incomplete milestones
4. Recognize patterns in learning data
5. Provide actionable recommendations
6. Update progress.md with review notes
