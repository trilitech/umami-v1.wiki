## Preparing a merge request

If you branch does not comply with following points, please rewrite/clean the history. 

- Isolate complicated parts of your patch in their own commits.

- Put simple, non-controversial commits first. For instance: commits that fix typos, improve documentation, or are simple enough that we may want to merge them even without the rest of the merge request. Even better put them in a separate MR which can be merged easily.

- Divide and conquere: If it's too long and you expect it will be hard to read, please split it. If your branch contains refactoring, submitting them first is a good approach. 

- Give a meaningful and consistent name to the branch

- It is useful to prefix the name of the branch with the name of the developer to make it clear at a glance who is working on what: e.g. john@new-feature.

- Prefer small atomic commits over a large one that does many things.

- Don’t mix refactoring, reindentation, whitespace deletion, or other style changes with new features or other real changes.

- No peneloping: don’t do something in a commit just to undo it two commits later.

- Every commit should compile

- Follow the format of commit names, <Component>: <message>, with message in indicative or imperative present mood e.g. `Onboarding: fix derivation path (#13)` rather than `Onboarding: fixed derivation path (#13)`. Use multilines commit messages for important commits.

- Document your changes, in the MR description and commit messages. Imagine if somebody asked what your change was about in front of the coffee machine, write down your answer and put it in the MR.

## Creating the merge request

- If the work is ongoing, add `Draft:` in your MR's title. If the work is done, update the status of the corresponding issue on the [board](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/boards/1918673) to _being reviewed_

- Give it an appropriate title.

- Give context: _why was this patch written_ ?  

- Does it fix a bug, add a feature or refactor existing code?

- Is there an open issue on GitLab, or a post from an angry user somewhere? If so link it using `fixes #<issue>` syntax in the description.

- Must it be merged before/after another merge request? Add dependencies informations.

-  Anticipate questions: explain anything which may look surprising, as comments in the code itself if it has value to future readers, or in the MR description.

- When implementing remarks from reviewers, prefer using [fixups](https://git-scm.com/docs/git-commit#Documentation/git-commit.txt---fixupamendrewordltcommitgt) instead of bare new commits, and squash them when the thread is resolved.

(this is a subset of [Tezos guidelines](https://tezos.gitlab.io/developer/contributing.html))
