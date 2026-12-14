# Engineering work log

## Issue / branch / date
- Issue: MDP-03-Trim search input before searching
- Branch: test/3-trim search input before searching
- Date: 12/13/2026

## Before implementation
- Problem in my own words: The `CourseRepository` currently is expected to treat spaces before or after the query text as accidental and trim the text. Every result should produce the same results.

- Current behavior: Application allows users to input text with spaces before and after without trimming effects taking place, thus every space is treated as actual query data rather than accidental inputs.

- Expected behavior: Application is required to trim search input before searching. After trimming should return relevant found data that matches the query data.

- User/system impact: When the user uses without trimming, results could be impacted by returning incorrect results or none at all.

- In scope:
    * Leading and Trailing query whitespace is ignored
    * Search renames case-insensitive
    * An empty or whitespace-only query follows a clearly documented behavior 
    * Tests cover normal, padded, mixed-case, and whitespace-only queries

- Out of scope: Do not add description; Will be in a separate ticket.

- Relevant files/layers: 
    * `course_repository.dart`

- Assumptions or questions: 
    * Does trimming appear in any other location beside the `CourseRepository`?
    * Can we make a global class or function for trimming and normalizing text, since more than one function uses these features, that way we do not duplicate functions?
    * When "search renames case-insensitive" does this mean the input or the results?
    * For an empty or white-space only query, should this display a specific error or instruction to let the user know what to do next? (if needs to display a description will be included in a new ticket.)

## Reproduction
- Environment: Opened the app on Mac OS, app loaded without issues, displays with search input and results list underneath.

- Steps: 
    * 1. Openined app -> tapped search `textInputField` -> began typing text without spaces before and after.  Initially, all data appears, if data exists, is returned in the list and displayed to the user.
    * 2. Openined app -> tapped search `textInputField` -> began typing text with leading space then text. Initially, all data appears, but when the leading space is typed, the list is blank.
    * 3. Openined app -> tapped search `textInputField` -> began typing text without leading space, then text, then trailing space. Initially, all data appears, if data exists, is returned in the list and displayed to the user, but when the trailing space is typed, all data in the list disappears.

- Input/data:
    * 1. "understanding" 
    * 2. " understanding"
    * 3. "understanding " (single space)
    * 4. "understanding  " (double space)

- Actual result:
    * 1. "Understanding Exposure" - Learn aperture, shutter speed, and ISO.
    * 2. "No courses found"
    * 3. "Understanding Exposure" - Learn aperture, shutter speed, and ISO."
    * 4. "No courses found"

- Expected result:
     1. pass - return results
     2. fail - no course or fail
     3. pass - possibly return results
     4. unsure - could fail because there are no trailing words following single space.

- Reproducible? How often?: 100% reproducible

## Test plan
- [ ] Happy path
- [ ] Failure path
- [ ] Boundary/edge case
- [ ] Regression test
- [ ] Existing related tests
- [ ] Loading/retry/async behavior (if applicable)

## Investigation
- Files inspected:
- Data/control flow:
- Initial test result:
- Root-cause evidence:
- Hypothesis:
- How I tested the hypothesis:
- Findings / what I ruled out:

## Implementation
- Changes made:
- Why this layer was selected:
- Alternatives considered:
- Tradeoffs:
- Follow-up work:

## Verification
- [ ] `dart format .`
- [ ] `flutter analyze`
- [ ] Focused test command:
- [ ] `flutter test`
- [ ] Manual check:
- Results:

## Review
- Diff reviewed:
- Scope appropriate?
- Known limitations:
- Risk/regression concerns:

## Reflection
- What I learned:
- What I would do differently:
- 60-second interview explanation:
