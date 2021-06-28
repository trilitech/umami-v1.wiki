## Preparing a merge request

If you branch does not comply with following points, please rewrite/clean the history. 

- If it's too long and you expect it will be hard to read, please split it. If your branch contains refactoring, submitting them first is a good approach. 

- Give a meaningful and consistent name to the branch

- It is useful to prefix the name of the branch with the name of the developer to make it clear at a glance who is working on what: e.g. john@new-feature.

- Prefer small atomic commits over a large one that does many things.

- Don’t mix refactoring, reindentation, whitespace deletion, or other style changes with new features or other real changes.

- No peneloping: don’t do something in a commit just to undo it two commits later.

- Every commit should compile

- Follow the format of commit names, <Component>: <message>, with message in indicative or imperative present mood e.g. `Onboarding: fix derivation path (#13)` rather than `Onboarding: fixed derivation path (#13)`. Use multilines commit messages for important commits.

- Document your changes, in the MR description and commit messages. Imagine if somebody asked what your change was about in front of the coffee machine, write down your answer and put it in the MR.

(this is a subset of [Tezos guidelines](https://tezos.gitlab.io/developer/contributing.html) )
