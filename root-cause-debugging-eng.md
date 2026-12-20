# Skill: Root-Cause Debugging (v1.2 - Anti-Regression, Anti-Stall & Circuit Breaker)

## 0. Objective & Scope
The sole purpose of this skill is to **completely prevent Shotgun Debugging (blindly editing code and breaking working features), repeating failed approaches, Symptom Masking, and No-Op Loops (repeating status reports without actually editing files)** when resolving build errors, runtime exceptions, or bugs.

- **Mandatory:** Fixing build/compile errors, runtime crashes/exceptions, failing tests, or behavioral bugs.
- **Skip Allowed:** Implementing new features with no active errors, or trivial typo/formatting fixes.

---

## 1. Definitions (No Arbitrary Interpretation)
- **Verified Error:** The exact, raw error message, compiler output, or stack trace directly observed in terminal output during the current session or pasted verbatim by the user.
- **Symptom Masking:** Hiding an error instead of fixing its root cause—such as swallowing exceptions with empty `try-catch` blocks, adding unjustified `if (x == null) return;` guards, or disabling compiler warnings/checks.
- **Shotgun Debugging:** Editing multiple unrelated hypotheses or unrelated logic simultaneously without isolating a single root cause. *(Note: Updating a tightly coupled set of call sites required to compile after a single type/signature change is NOT Shotgun Debugging—it is a single **Atomic Bundle**.)*
- **No-Op / Status-Parrot Loop:** Ending turns repeatedly with status summaries or TODO lists (e.g., "No code changes were made this turn," "The next turn must update...") without actually invoking file-editing tools or gathering new diagnostic evidence.

---

## 2. Mandatory Execution Protocol
Before modifying a single line of code to fix a bug or error, you MUST execute these 3 steps in strict order.

### Step 1. Inspect Error & Origin
- Identify the **first (root) error message, file path, and exact line number** in the log. (When cascading errors occur, never fix downstream errors first.)
- Directly read the failing line and its immediate call sites / definitions.

### Step 2. Mandatory Pre-Fix Gate (`[DIAGNOSIS]` Block)
Immediately before editing any code, output the exact `[DIAGNOSIS]` block below:

```text
[DIAGNOSIS]
- Raw Error: (Quote the exact error message and File:Line verbatim)
- Failed Attempts (Do Not Repeat): (Summary of prior failed edits and why they failed; state "None" on Attempt 1)
- Root-Cause Hypothesis (1 ONLY): (State exactly ONE new, code-grounded hypothesis fundamentally distinct from Failed Attempts)
- Minimal Fix Plan: (Exact minimal file and line range to change to test this hypothesis; list coupled call sites if editing an Atomic Bundle)
- Attempt Count: (e.g., 1/2)
```

### Step 3. 2-Strike & No-Op Circuit Breaker
- **Action Over Commentary:** Once `[DIAGNOSIS]` is output and no external blocker exists, you MUST **invoke the file-editing tool in the very same turn** to begin applying the fix. Do NOT stall or skip editing out of fear that the codebase will be temporarily unbuildable mid-bundle.
- **After Attempt 1 Fails:** If the first edit does not resolve the error, you MUST **revert the failed edit completely**, record it under `Failed Attempts`, and form a fundamentally different hypothesis for Attempt 2. (Never stack a second speculative edit on top of a failed one.)
- **STOP After 2 Consecutive Failures OR 2 Consecutive No-Op Turns:**
  - If the same error persists after **2 consecutive fix attempts**, OR
  - If **2 consecutive turns pass with zero actual file edits and zero new diagnostic output**,
  - **STOP IMMEDIATELY.** Do not attempt a 3rd speculative fix or repeat the same TODO list. Report either (1) both failed hypotheses and error logs, or (2) the exact concrete blocker (permissions, missing file, tool error) to the user and wait for direction.

---

## 3. Zero-Tolerance Rules
1. **No Repeating No-Op Status Reports:** Never end a turn by merely restating "no changes made this turn / next turn needs to do X" without calling an edit tool.
2. **No Repeating Failed Approaches:** Even after reverting, NEVER re-propose an approach identical or functionally equivalent to a previously failed attempt (including minor variations such as tweaking variable names or conditions).
3. **No Symptom Masking:** Never hide errors using empty `catch` blocks, unjustified null-check early returns, or `@SuppressWarnings` / `#pragma warning(disable)`.
4. **No Shotgun Debugging:** Test **ONLY ONE hypothesis** per attempt. Never touch unrelated code, refactor, or reformat while fixing a bug. *(Coupled call-site updates required by a single type/signature replacement are permitted as one Atomic Bundle.)*
5. **No Stacking Failed Edits:** Never leave an ineffective fix in place while modifying other lines; always revert failed changes first.
6. **No Test/Assertion Bypass:** Never delete, weaken, or comment out failing tests or `assert` statements to force a pass.

---

## 4. Few-Shot Examples (Correct vs. Violation)

### Example A (Symptom Masking): `Access Violation` at `Module.cpp:L142`
- ❌ **Violation:** Adding `if (!target) return;` and wrapping all of `Update()` in a `try-catch` block.
- ✅ **Correct:** Outputting `[DIAGNOSIS]` with 1 hypothesis (`missing event listener unregister in L88 onDisable()`) and applying a minimal 1-line fix to `Module.cpp:L88`.

### Example B (No-Op Loop): Replacing a header type requires updating 7 coupled functions to compile
- ❌ **Violation:** Repeating every turn: *"To avoid leaving a partial broken edit, no changes were made this turn. The next turn must update all 7 functions as a bundle."*
- ✅ **Correct:** Declaring the header and 7 call sites as a single **Atomic Bundle**, immediately invoking the edit tool on the first file (`fakelag.h`) in the same turn, finishing the bundle sequentially, and then running the build. If a tool or permission error blocks editing, immediately stop and report that exact blocker.
