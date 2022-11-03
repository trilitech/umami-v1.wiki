[[_TOC_]]

## Problem

A new _Knowledge Base_ or _FAQ_ page would be useful for users regarding a certain problem observed.

## Cause

The FAQ page is missing but could be created.

## Workaround

Contact the Umami team through one of the existing channels : [FAQ/Ask-for-help](FAQ/Ask-for-help)

## Solution : write a new FAQ page

* **Step 1** : navigate to Umami public wiki https://gitlab.com/nomadic-labs/umami-wallet/umami/-/wikis/home
* **Step 2** : select the top-right "New Page"

> ![image](uploads/cd5d7df958dc7314dd2d1c453ce9e2cb/image.png)

* **Step 3** : Start the title with `FAQ/` This makes sure that the page is correctly classified on the wiki.

> ![image](uploads/ba93588664400c8c3fd5cb13613c0fb9/image.png)

* **Step 4** : Write your page
  * **Step 4.1** template suggestion

You can use the following template to structure your wiki FAQ page :

```
[[_TOC_]] 
## Problem
<!-- describe the problem observed, maybe including error or logs extracts to confirm the FAQ case this is about.-->
## Cause
<!-- if the cause to this issue is know, you can add such paragraph. For example : external dependency failure, outdated version, ... -->

## Workaround
<!-- if workardound(s) are known, it can is helpful to document them for users to try -->
<!-- ### workaround 1 : ... -->

## Solution
<!-- If a solution is known, step by step how to resolve the problem -->
```

* **Step 4.2** : How to use the template 
 
Edit in `source mode`/`markdown` and copy the template before).

> ![image](uploads/806ee5c319d2df5831ffd224d2981522/image.png)

* **Step 4.3** : Edit relevant parts of the page
* A new FAQ can be created as soon as at least 1 workaround of 1 solution is found.
* If any of the template sections is not relevant, delete or comment it with `<!-- what is to be hidden -->`.
* If multiple solutions or multiple workarounds are known for the same problem and cause, add them to the same FAQ page (edit an already existing page if the problem and cause already have their FAQ).