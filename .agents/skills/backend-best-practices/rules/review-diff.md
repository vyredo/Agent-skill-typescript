# Rule: PR Review Diff

Structured approach to PR reviews with standardized sections for risks, tests, breaking changes, and follow-ups.

## When to Apply

- When reviewing any pull request
- When providing feedback on code changes
- When assessing the impact of proposed changes

## How It Works

1. Analyze the git diff to identify changes
2. Categorize findings into predefined sections
3. Provide actionable feedback for each category
4. Summarize overall impact and recommendations

## Output Format

### PR Review

#### Changes Summary

Brief description of what's being changed and why.

#### Risks

- [ ] Risk 1: Description of potential issue
- [ ] Risk 2: Description of potential issue

#### Missing Tests

- [ ] Test case 1: What should be tested
- [ ] Test case 2: What should be tested

#### Breaking Changes

- [ ] Change 1: Description of breaking change and migration steps
- [ ] Change 2: Description of breaking change and migration steps

#### Follow-Up Items

- [ ] Item 1: Task to complete after PR is merged
- [ ] Item 2: Task to complete after PR is merged

#### Recommendations

Overall assessment and approval/rejection recommendation.

## Example

### PR Review

#### Changes Summary

Updates user authentication logic to support multi-factor authentication.

#### Risks

- [x] Risk: Potential race condition in token verification
- [ ] Risk: Missing error handling for invalid MFA codes

#### Missing Tests

- [x] Test: MFA token generation and verification
- [ ] Test: Error handling for invalid MFA codes

#### Breaking Changes

- [ ] Change: None - backwards compatible

#### Follow-Up Items

- [ ] Item: Implement rate limiting for MFA attempts
- [ ] Item: Add documentation for MFA setup

#### Recommendations

Approved with minor changes - address race condition and add missing tests.
