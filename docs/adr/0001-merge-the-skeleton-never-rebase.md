---
type: DecisionRecord
status: stable
state: closed
resolution: done
---

# Repositories merge their skeleton, never rebase onto it or squash it

A repository takes its skeleton by adding a remote named after the skeleton (`git-skeleton`, never `skeleton`) and merging it: `git merge --allow-unrelated-histories <skeleton>/main` the first time, a plain `git merge <skeleton>/main` for every update. We used to rebase onto the skeleton, but a rebase rewrites the repository's own published history on every update, and a squash or a copy leaves no common ancestor, so every later update conflicts on every shared file. A merge keeps both histories, so a conflict shows only where the repository has deliberately diverged.

This is plain git, and it holds for any repository built on another. A repository that forks or extends other work has an upstream remote for each repository it builds on (laravel-skeleton merges laravel/laravel from `upstream`), just as a repository built on a skeleton has a remote for each skeleton.
