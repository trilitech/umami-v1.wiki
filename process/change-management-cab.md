<div align="center" >
Quick links (change creation from template) :

|change requests creation :| [Configuration Change](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/issues/new?issue[assignee_id]=&issuable_template=Change%20Configuration) | [Regular Change](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/issues/new?issue[assignee_id]=&issuable_template=Change%20Regular) | [Schedule Change](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/issues/new?issue[assignee_id]=&issuable_template=Change%20Scheduled) | [Emergency Change](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/issues/new?issue[assignee_id]=&issuable_template=Change%20Emergency) | [Dependency Change](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/issues/new?issue[assignee_id]=&issuable_template=Change%20Dependency)
|---|---|---|---|---|---| 

Quick links (issues boards for CAB meetings) :

|Review Board :| [CAB Review Board](https://gitlab.com/groups/nomadic-labs/umami-wallet/-/boards/5139987?label_name[]=CAB%3A%3Ato-review) | Approval Board :| [CAB Changes Board](https://gitlab.com/groups/nomadic-labs/umami-wallet/-/boards/5139907?label_name[]=Change) |
|---|---|---|---|

</div>

----------------

### How to determine which type of change ?
<div align="center">

```mermaid
graph TD

ci[cf. Incident Management process]
ce[open Emergency Change]
cr[open Regular Change]
cs[open Scheduled Change]
cc[open Configuration Change]
cd[open Dependency Change]

cno[No need to file a Change issue]

qinc(Is the production currently impaired ?)
qinc -->|yes| ci
qinc -->|no| qstart

qstart(change affecting production ?)
qstart -->|no| cno
qstart -->|yes it impacts the prod| qnow

qnow(can it wait ?)
qnow  -->|no| ce
qnow -->|yes| qwhen

qwhen(does it have a fixed date for application ?)
qwhen -->|yes it has to be performed on a specific date| cs
qwhen  -->|no| qdep

qdep(does it impacts dependencies)
qdep -->|yes there is a dependency change| cd
qdep -->|no| qbiz

qbiz(does it have business impact ?)
qbiz -->|yes it has business impacts| cr
qbiz  -->|no| cc


  classDef incident_process fill:red,stroke:#333,stroke-width:1px
  class ci,qinc incident_process

  classDef nocab_process fill:green,stroke:#333,stroke-width:1px
  class cno nocab_process


  classDef cab_process fill:#f96,stroke:#333,stroke-width:1px
  class ce,cr,cc,cs,cd cab_process
```

</div>

----------------

<div align="center">
Quick links (change creation from template) :

|change requests creation :| [Configuration Change](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/issues/new?issue[assignee_id]=&issuable_template=Change%20Configuration) | [Regular Change](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/issues/new?issue[assignee_id]=&issuable_template=Change%20Regular) | [Schedule Change](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/issues/new?issue[assignee_id]=&issuable_template=Change%20Scheduled) | [Emergency Change](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/issues/new?issue[assignee_id]=&issuable_template=Change%20Emergency) | [Dependency Change](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/issues/new?issue[assignee_id]=&issuable_template=Change%20Dependency)
|---|---|---|---|---|---| 

Quick links (issues boards for CAB meetings) :

|Review Board :| [CAB Review Board](https://gitlab.com/groups/nomadic-labs/umami-wallet/-/boards/5139987?label_name[]=CAB%3A%3Ato-review) | Approval Board :| [CAB Changes Board](https://gitlab.com/groups/nomadic-labs/umami-wallet/-/boards/5139907?label_name[]=Change) |
|---|---|---|---|

</div>

# Change Management & Change Advisory Board process

[[_TOC_]]


## Context

To ensure security and stability, we are putting the following process in place to validate changes that may (or have) affected the usability.

The main focus of the changes are to maintain the production environments in optimal running state.

We describe here the different categories of changes and the way they should be processed

* **Responsibility** : Each change is be under the responsability of users under the issue *Assignee* field.
* **Accountability** : The Umami Team *Change Advisory Board* (CAB) is accountable for the changes.

### "CAB" Change Advisory Board 

Changes are validated by the _Change Advisory Board_ who is accountable as a whole for their validation.

Members of the CAB : @sagotch @leoparis89 @comeh @philippewang.info @SamREye 

For Umami, the CAB team is defined so that it covers the 3 main areas of the project :
- **Development** :  @sagotch or @leoparis89 (formerly @picdc , @remyzorg) 
- **Operation** : @comeh or @philippewang.info 
- **Business** : @SamREye 

Each template contains the following check-boxes to note the approvals or reviews. 
Ticking the box directly from the _view_ interface traces the actions in the issue history. The CAB members can also trace their choice by their `@user` gitlab user handle or by adding a comment to the issue.

```
<!-- [ Approvals | Reviews] : check the box [x], you may also add your @user handle at the end of the line -->
[Approvals / Reviews ] required :
- [ ] Development
- [ ] Operation
- [ ] Business
```


## Types of changes
We trace all changes affecting the production environments using gitlab issues, differentiating them with labels to account for the differences.

Templates are in place to help creating each change type: https://gitlab.com/nomadic-labs/umami-wallet/umami/-/tree/master/.gitlab/issue_templates

All changes should have the ~"Change" label in order to trace them in the [CAB Changes Board](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/boards/2742590?&label_name[]=Change)  (gitlab limitation).

All provided templates contain 2 parts :
* **General** change description (including context, step by step procedure, rollback, etc.)
* **Metadata** : for project management
   * setting appropriate labels using gitlab quick actions `/label ~"label"`
   * setting assigned users using gitlab quick actions  `/assign @user` for each CAB team member
   * fields to record CAB validation (approvers or reviewers) using check-boxes or `@user` gitlab handles.
```
<!-- METADATA for project management, please leave the following lines --> 
[...]
<!-- METADATA - end -->
```

| Criteria | [Configuration Change](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/issues/new?issue[assignee_id]=&issuable_template=Change%20Configuration) | [Regular Change](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/issues/new?issue[assignee_id]=&issuable_template=Change%20Regular) | [Schedule Change](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/issues/new?issue[assignee_id]=&issuable_template=Change%20Scheduled) | [Emergency Change](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/issues/new?issue[assignee_id]=&issuable_template=Change%20Emergency) | [Dependency Change](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/issues/new?issue[assignee_id]=&issuable_template=Change%20Dependency)
| ---                                | ---                  | ---            | ---              | ---              |---  |
| Validated **before** application ? | yes                  | yes            | yes              | no               | yes |
| Reviewed  **after**  application ? | no                   | no             | no               | yes              | no  |
| Val. or Rev. by Development ?      | yes                  | yes            | yes              | yes              | yes |
| Val. or Rev. by Operations ?       | yes                  | yes            | yes              | yes              | yes |
| Val. or Rev. by Business ?         | (optional)           | yes            | yes              | yes              | yes |



| change requests creation :| [Configuration Change](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/issues/new?issue[assignee_id]=&issuable_template=Change%20Configuration) | [Regular Change](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/issues/new?issue[assignee_id]=&issuable_template=Change%20Regular) | [Schedule Change](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/issues/new?issue[assignee_id]=&issuable_template=Change%20Scheduled) | [Emergency Change](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/issues/new?issue[assignee_id]=&issuable_template=Change%20Emergency) | [Dependency Change](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/issues/new?issue[assignee_id]=&issuable_template=Change%20Dependency)|
|---|---|---|---|---|---| 


### Step by step process 
The following diagram describes the step by step process from _ideation_ to _change type_ decision, approbation, reviews and actual change application.

```mermaid
graph LR
   id{idea} --> cr[fa:fa-ticket-alt Regular Change] 
   dev{dev} --> cr[fa:fa-ticket-alt Regular Change] & cd
   
   ext{schedule} --> cs[fa:fa-ticket-alt Scheduled Change]
   id --> cc[Configuration Change] 
   id --> cd[Dependency Change]


    cr & cs & cc & cd --> a>CAB approval] --> perform  --> close

perform>Actual change application]


     classDef issue fill:#f96,stroke:#333,stroke-width:1px
     class cr,cc,cs,cd issue

     classDef cab fill:red,stroke:#333,stroke-width:4px
     class a cab
```


```mermaid
graph LR
   perform>Actual change application]
   i{incident} --> perform --> ce
   i{incident} --> ce[fa:fa-ticket-alt Emergency Change]  --> a>CAB review] --> close

     classDef issue fill:#f96,stroke:#333,stroke-width:1px
     class ce issue

     classDef cab fill:red,stroke:#333,stroke-width:4px
     class a cab

```


### Configuration Change

Configuration change, to be approved by the CAB before applying.

- **Validation** : Configuration changes should not have impact on the business / availability thus making the  *Business* CAB validation optional. Configuration changes should be validated by Development and Operations before beeing applied.

* Creation from template direct link : https://gitlab.com/nomadic-labs/umami-wallet/umami/-/issues/new?issue[assignee_id]=&issuable_template=Change%20Configuration
* Template : https://gitlab.com/nomadic-labs/umami-wallet/umami/-/blob/master/.gitlab/issue_templates/Change%20Configuration.md
* Change type identification label : ~"Change::Configuration"
* Labels to add at creation for change management : ~Change ~"CAB::to-approve"

Configuration Change Objectives :
- communicate with the whole CAB on the change
- ensure that all aspects are planned and taken into account

### Regular Change
Regular change, to be approved by the CAB *before* applying.

- **Validation** : Regular changes should be validated by Development, Operation and Business before beeing applied.

* Creation from template direct link : https://gitlab.com/nomadic-labs/umami-wallet/umami/-/issues/new?issue[assignee_id]=&issuable_template=Change%20Regular
* Template : https://gitlab.com/nomadic-labs/umami-wallet/umami/-/blob/master/.gitlab/issue_templates/Change%20Regular.md
* Change type identification label : 
~"Change::Regular" 
* Labels to add at creation for change management : ~Change ~"CAB::to-approve"

Regular Change Objectives :
- communicate with the whole CAB on the change
- ensure that all aspects are planned and taken into account
- if synchronization is required, ensure that a proper order is set to avoid disruptions

### Scheduled Change

Scheduled change, to be approved by the CAB before due date.

A scheduled change is usually set on external dependencies.

- **Due date**   : All scheduled changes should have a set **due date** (either manually or with the gitlab quick action `/due <date>` )
- **Validation** : Scheduled changes should be validated by Development, Operation and Business before beeing applied.

* Creation link : https://gitlab.com/nomadic-labs/umami-wallet/umami/-/issues/new?issue[assignee_id]=&issuable_template=Change%20Scheduled
* Template : https://gitlab.com/nomadic-labs/umami-wallet/umami/-/blob/master/.gitlab/issue_templates/Change%20Scheduled.md
* Change type identification label : ~"Change::Scheduled"
* Labels to add at creation for change management : ~Change ~"CAB::to-approve"

Scheduled Change Objectives :
- plan and organize the change so that the various dependencies are properly accounted for in the proper order for this change, at the proper time
- communicate with the whole CAB on the change
- ensure that all aspects are planned and taken into account

### Emergency Change

Emergency change should be filed whenever an incident caused a required change. 
It has be reviewed by the CAB afterward, this will help identify issues in the system.

It is usally created in case of an incident (which you can linke to the change request), and should be filed so that the change be analysed as part of the incident response (ideally, to prevent it from re-happening).

- **Review** : Emergency changes should be reviewed by Development, Operations and Business after having been applied.

* Creation from template direct link  : https://gitlab.com/nomadic-labs/umami-wallet/umami/-/issues/new?issue[assignee_id]=&issuable_template=Change%20Emergency
* Template : https://gitlab.com/nomadic-labs/umami-wallet/umami/-/blob/master/.gitlab/issue_templates/Change%20Emergency.md
* Change type identification label : ~"Change::Emergency"
* Labels to add at creation for change management :  ~Change ~"CAB::to-review"

Emergency Change Objectives:
- communicate with the whole CAB on the emergency change that happened
- ensure that all aspects are taken into account, even afterwards if required.
- provide a place where to note the fix(es) or workaround in case the issue arise again (and avoid re-investigation)
- record the occurrence of recurring issues to raise the attention on specific issues or faulty component (a recurring failure will have more importance)

* Creation from template direct link  : https://gitlab.com/nomadic-labs/umami-wallet/umami/-/issues/new?issue[assignee_id]=&issuable_template=Change%20Emergency
* Template : https://gitlab.com/nomadic-labs/umami-wallet/umami/-/blob/master/.gitlab/issue_templates/Change%20Emergency.md
* Change type identification label : ~"Change::Emergency"
* Labels to add at creation for change management :  ~Change ~"CAB::to-review"

### Dependency Change
Dependency Change should be filed whenever a dependency is either added, removed or has a major modification for the application, either from the client application point of view or from the back-end aspects.

* Creation from template direct link  : https://gitlab.com/nomadic-labs/umami-wallet/umami/-/issues/new?issue[assignee_id]=&issuable_template=Change%20Dependency
* Template : https://gitlab.com/nomadic-labs/umami-wallet/umami/-/blob/master/.gitlab/issue_templates/Change%20Dependency.md
* Change type identification label : ~"Change::Dependency"
* Labels to add at creation for change management :  ~Change ~"CAB::to-review"

Dependency Change Objective : 
- communicate with the whole CAB on the emergency change that happened
- ensure that all aspects are taken into account, even afterwards if required.
- ensure that the documentation is updated accordingly
- ensure that the monitoring is updated accordingly
- ensure that the risks in case of failure are asserted


## Review and Approval process

All changes should be examined by the *CAB* either before or after the change is applied, and the *reviewal status* is validated with the following labels :
* ~"CAB::to-approve" (default) : This change has not yet been approved by the CAB. [(find matching issues here)](https://gitlab.com/groups/nomadic-labs/umami-wallet/-/issues?label_name%5B%5D=CAB%3A%3Ato-approve).
* ~"CAB::to-review" : This change was performed without approval by the CAB and has not yet been reviewed. [(find matching issues here)](https://gitlab.com/groups/nomadic-labs/umami-wallet/-/issues?label_name%5B%5D=CAB%3A%3Ato-review).
* ~"CAB::to-perform" : All validations have been received, change can be applied. [(find matching issues here)](https://gitlab.com/groups/nomadic-labs/umami-wallet/-/issues?label_name%5B%5D=CAB%3A%3Ato-perform) 
* ~"CAB::refusal" : This change was explicitly refusal [(find matching issues here)](https://gitlab.com/groups/nomadic-labs/umami-wallet/-/issues?scope=all&state=opened&label_name[]=CAB%3A%3Arefusal)

The process progression can either done manually by removing  and adding the labels, or directly moving from one column to the other in the *CAB* / *Change Board* : [CAB Change Board](https://gitlab.com/groups/nomadic-labs/umami-wallet/-/boards/5139907?label_name[]=Change)

### Actions by the CAB 
The [CAB Changes](https://gitlab.com/groups/nomadic-labs/umami-wallet/-/boards/5139907?label_name[]=Change) issue board is configured to ease this approval process :
* issues created from the template contain labels that will push issues to either the [(CAB::to-approve)](https://gitlab.com/groups/nomadic-labs/umami-wallet/-/issues?label_name%5B%5D=CAB%3A%3Ato-approve) or [(CAB::to-review)](https://gitlab.com/groups/nomadic-labs/umami-wallet/-/issues?label_name%5B%5D=CAB%3A%3Ato-review) column, and the CAB members should push them to either [(CAB::to-perform)](https://gitlab.com/groups/nomadic-labs/umami-wallet/-/issues?label_name%5B%5D=CAB%3A%3Ato-perform)  or "Close" depending on the case.


**Actions by the last CAB approver** :
* Once all CAB validations have been received any change should be processed from ~"CAB::to-approve" to ~"CAB::to-perform". 
Whoever is in charge of this change (usually remaining issue *Assignee*) can be notified that the operation can be performed. 
`/label ~"CAB::to-perform"`
Once the change has been performed, the issue can be closed without further action from the CAB.


**Actions by the last CAB reviewer** :
* Once all CAB validations have been received any change should be processed from ~"CAB::to-review" to ~"closed".

### CAB meetings
During the _CAB meeting_ :
* Review remaining issues in the "CAB Review" board : https://gitlab.com/groups/nomadic-labs/umami-wallet/-/boards/5139987?label_name[]=CAB%3A%3Ato-review
   * **Goal** : empty this board, including the "closed" column, by removing all the "CAB::to-review" labels; 
   * **Quick action** : `/unlabel ~"CAB::to-review"` should be done once all reviews checkboxes are checked (cf. metadata section of each issue).

* Approve / discuss "CAB Changes" board  in https://gitlab.com/groups/nomadic-labs/umami-wallet/-/boards/5139907?label_name[]=Change
   * **Goal** : go through each issue in the list ~"/CAB::to-approve" and move them to ~"CAB::to-perform" once all approvals are granted (cf. metadata section).


----------------

<div align="center">
Quick links (change creation from template) :

|change requests creation :| [Configuration Change](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/issues/new?issue[assignee_id]=&issuable_template=Change%20Configuration) | [Regular Change](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/issues/new?issue[assignee_id]=&issuable_template=Change%20Regular) | [Schedule Change](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/issues/new?issue[assignee_id]=&issuable_template=Change%20Scheduled) | [Emergency Change](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/issues/new?issue[assignee_id]=&issuable_template=Change%20Emergency) | [Dependency Change](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/issues/new?issue[assignee_id]=&issuable_template=Change%20Dependency)
|---|---|---|---|---|---| 

Quick links (issues boards for CAB meetings) :

|Review Board :| [CAB Review Board](https://gitlab.com/groups/nomadic-labs/umami-wallet/-/boards/5139987?label_name[]=CAB%3A%3Ato-review) | Approval Board :| [CAB Changes Board](https://gitlab.com/groups/nomadic-labs/umami-wallet/-/boards/5139907?label_name[]=Change) |
|---|---|---|---|

</div>