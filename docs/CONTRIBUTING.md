# How we work

## Branches
- `main` always builds and passes tests. Nobody pushes to it directly.
- One branch per feature: `feature/core`, `feature/members`, `feature/meetings`, `feature/ui-common`, ...
- Open a pull request into `main`. Althaf reviews; one other teammate also reads it.

## Daily routine
```
git checkout main && git pull
git checkout feature/<yours>
git merge main
```
Before opening a PR: `mvn test` must pass.

## Code rules
- ui -> service -> repository. Only repository classes contain SQL.
- Money is `BigDecimal`, never `double`. DB dates are `YYYY-MM-DD`; screens show `DD-MM-YYYY`.
- Edit only your own files. Need a change in `core`? Ask Althaf.
- User-visible text goes in `messages_en.properties`.
- Every service gets JUnit tests.

## Commit messages
Short and clear, e.g. `Add member search`, `Fix passbook balance rounding`.
