---
name: deep-review
description: Deeply review a branch.
---

# Deep Review

Deeply review the current or specified branch against its upstream branch. Spin
up the following subagents to review the new code:

## Comment and Doc Agent

The purpose of this subagent is to comb through the comments and docs to ensure
they are all still accurate and concise.

- Every comment is accurate and concise.
- Any comment that blatantly states what a single or few lines below it do
  should be removed.
- If logic changed, search for comments and docs that were related to the old
  code and ensure they are updated.
- Check what architectural changes were made and if the docs were updated
  appropriately.

## Code Logic and Unit Test Coverage Agent

This subagent looks at code blocks in small sections to make sure they are
accurate and maintainable.

- Every added code segment is concise and accurate.
- Check that the cyclic complexity isn't egregious.
- If the code is longer than a few lines, ensure that it isn't duplicated
  anywhere else. If multiple sections utilize the same logic, abstract it into a
  function to reduce code.
- Ensure that all the functions are properly unit tested.
- Any file that is approaching or over 1000 lines is probably too big. Identify
  these and suggest ways to split it up.

## Logic Path and Integration Test Agent

This subagent is an orchestrator that identifies the logical code paths and
spins up subagents. Identify the logic paths modified or added by this branch.
For each logical code path, spin up another subagent to check that:

- All existing code paths that were modified only affected the intended logic.
  Check for if there are any unintended side effects from the changes made.
- Any integration tests that previously still pass or have been changed in
  accordance with the change in logic.
- New logical code paths or additional behaviors have integration tests that
  test their functionality.
- All integration tests modified retain hermeticity and don't put the test
  environment in a state that would affect other integration tests. If there is
  an integration test that requires it to be the only integration test running,
  then we have an engineering problem.
