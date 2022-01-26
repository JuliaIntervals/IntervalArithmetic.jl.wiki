# Interval Arithmetic dev

Wiki to track decision and discussion about IntervalArithmetic development

## Meetings

###

Luca & Benoît meeting

- Luca adds all updated ITF1788 tests to master, to keep track of what is already failing and avoid regression
  - tests use `===`
  - use `@test_broken` for failing tests instead of `@test_skip`, easier to update tests as fixed
  - for the moment, disregard warning issues and come back to those later
  - IntervalContractors added as test target, to see how changes in IA affect that (left for later discussion if moving it here or not)

- Benoît strips #271 of everything that is "controversial" or breaking so that the PR just restructures the package and can be safely merged
- next sprint 31.01.2021 14:00 CET

## Things to discuss
(in no particular order)

- What to do with rational intervals
- `..` behavior
- complex intervals
- promotion/conversion mechanism
- type hierarchy
- go through issues / PRs and close what is not relevant anymore
