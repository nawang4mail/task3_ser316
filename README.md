# Branch Structure
This section include the list of branch and it's short description.
* main: Initialize the basic version of the guessing game.
* feature1: add version comment, improve user feedback message for guesses.
* feature2: Implement a maximum attempts and game over conditions logics.
* feature3: Give hint
* hotfix: Fix bug to generate random value for maximum value range.
* dev: Adds encouraging message for players.
* documentation: Create documentation of the program.

# Learning Summary
This section summary of my learning through out the project.

## Difference between merge, rebase, squash, and cherry-pick
* Merge: It combines two branches by creating a new merge commit that ties the two histories together. 
* Rebase: It moves an entire branch to begin on the tip of another. It rewrites the project history by replaying commits one by one, resulting linear and clean log.
* Squash: It combines multiple messy commits into single, meaningful commit. This is done by using interactive rebase ("rebase -i") to clean up a feature branch's history before merging.
* cherry-pick: It copies a single, specific commit from one branch and applies it directly onto another. It grab individaul changes without taking the entire branch's history. like in the project "cherry-pick <commit-hash>".

## Observations on Feature Branch Histories
* feature1 : This branch was merged directly, resulting in a merge commit in the dev history.
* feature2 : This branch was rebased onto dev. This create a clean, linear history, but the history on feature2 was removed.
* feature3: This branch's messy history was first squased into a single commit, which was then rebased onto dev, this approach gave the cleanest linear and simplified history.

## When to use each strategy?
* merge is used when we want to preserve the exact, unaltered history of a branch.
* Rebase is uesd when we are working on a private feature branch and want to keep its history clean and linear before merging it. 
* Squash is used when branch has many small, messy commits. Squashing them before merging creates a single, clean commit that is easy to understand. 
* Chery-pick is used when we need an urgent bug to fix from a feature branch applied to main immediately, without merging the entire unfinished feature.

