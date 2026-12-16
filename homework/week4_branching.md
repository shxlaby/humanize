# Week 4: Branching and conflict resolution

Shared line: both branch proposals were reviewed and reconciled.

## Commands used

```sh
git switch -c week4-feature-a
git add homework/week4_branching.md
git commit -m "Start Week 4 branch exercise"
git switch main
git switch -c week4-feature-b
git add homework/week4_branching.md
git commit -m "Add alternate Week 4 branch edit"
git switch main
git merge --no-ff week4-feature-a -m "Merge Week 4 feature A"
git merge --no-ff week4-feature-b -m "Merge Week 4 feature B"  # conflict
# Resolve the shared line and remove all conflict markers.
git add homework/week4_branching.md
git commit -m "Merge Week 4 feature B"
.venv/bin/tox -e py
```

## Branch diagram

```text
             A1 ------------------\
            /                      M1 -------- M2 (main)
base ------+----------------------/             /
            \                                  /
             B1 ------------------------------/
```

`A1` and `B1` are the feature commits; `M1` merges feature A and `M2`
merges feature B after resolving the same-line conflict.

## Why test after a conflict?

<!-- Write this explanation yourself. -->
