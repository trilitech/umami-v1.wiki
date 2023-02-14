# How to create a new FAQ
[[_TOC_]]

## Problem

A new _Knowledge Base_ or _FAQ_ page would be useful for users regarding a certain problem observed.

## Cause

The FAQ page is missing but could be created.

## Workaround

Contact the Umami team through one of the existing channels : [FAQ/Ask-for-help](FAQ/Ask-for-help)

## Solution : write a new FAQ page using the suggested template

### **Step 1** : navigate to Umami public wiki https://gitlab.com/nomadic-labs/umami-wallet/umami/-/wikis/home
### **Step 2** : select the top-right "New Page"

> <img src="uploads/cd5d7df958dc7314dd2d1c453ce9e2cb/image.png" width="150"  size="auto" alt="new page button"> 


### **Step 3** : Start the title with `FAQ/` This makes sure that the page is correctly classified on the wiki.


> <img src="uploads/ba93588664400c8c3fd5cb13613c0fb9/image.png" width="75%"  size="auto" alt="faq folder in name"> 


### **Step 4** : Write your page
#### **Step 4.1** template suggestion

Use the following template to structure your wiki FAQ pages :

```markdown
# <title of the knowledge-base page>
[[_TOC_]] 
## Problem
<!-- Describe the problem observed, maybe including error or logs extracts to confirm the FAQ case this is about.-->

## Cause
<!-- If the cause to this issue is know, you can add such paragraph. For example : external dependency failure, outdated version, ... -->

## Resolutions
### Workaround
 <!-- remove if not relevant-->
<!-- if workardound(s) are known, it can is helpful to document it  for users to try -->
<!-- ### workaround 1 : ... -->

### Solution
<!-- If a solution is known, step by step how to resolve the problem -->

<!-- Always leave the following section in all pages-->
## Ask for help
[FAQ/Ask-for-help](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/wikis/FAQ/Ask-for-help)
```

#### **Step 4.2** : How to use the template 
 
Edit in `source mode`/`markdown` and copy the template before).

> <img src="uploads/806ee5c319d2df5831ffd224d2981522/image.png" width="45%"  size="auto" alt="source and markdown mode"> 

#### **Step 4.3** : Edit relevant parts of the page
* A new FAQ can be created as soon as at least 1 workaround of 1 solution is found.
* If any of the template sections is not relevant, delete or comment it with `<!-- what is to be hidden -->`.
* If multiple solutions or multiple workarounds are known for the same problem and cause, add them to the same FAQ page (edit an already existing page if the problem and cause already have their FAQ).

### Common questions
#### image & image size

To include an image, you can drag and drop it to the editing zone, gitlab should automatically include it.

To resize it, you can use either one or the other syntax :

```
![alt description of the image](uploads/1e9058329816701b551112cb9beaa7dd/image.png){width=10%}
<img src="uploads/1e9058329816701b551112cb9beaa7dd/image.png"  width="30" alt="alt description of the image">
```

### **Step 5** : add an entry to the list of FAQ pages 

  * Go to the root page of the FAQ/ directory : [faq](faq) 
  * Edit it to add a new link to the newly created page.



## References

You might want to read the following pages for more details on how to write a wiki page :

- [General gitlab markdown documentation](https://docs.gitlab.com/ee/user/markdown.html)
- [Gitlab markdown specific to the wiki pages](https://docs.gitlab.com/ee/user/markdown.html#wiki-specific-markdown)
- [Documentation about gitlab wikis](https://docs.gitlab.com/ee/user/project/wiki/)
