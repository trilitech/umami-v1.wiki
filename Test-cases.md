
## Process description
1. Copy the template below
2. Open a [new testcase] (https://gitlab.com/nomadic-labs/umami-wallet/umami/-/quality/test_cases/new)
3. Put the template in and fill it up
4. Write the title: `OS TAG TESTNUMBER` (the `TESTNUMBER` is the occurence of the test done with the same os/tag)

## Template

```
# Umami Wallet - [OS TAG TESTNUMBER]

**Date**: [YYYY-MM-DD]

## Test Parameters

### OS

| Setting | Value |
|--|--|
| Operating System | [Mac or Linux] |
| Flavor (if applicable) | [N/A for Mac] |

### Components

| Component | Tag or Branch |
|--|--|
| umami | [TAG] |
| tezos-indexer | [TAG] |
| mezos | [TAG] |
| tezos | [TAG] |

### Settings

| Setting | Value |
|--|--|
| Node | [VALUE] |
| Mezos | [VALUE] |

## Checklist

> Legend: ticking the box means: (1) it completed successfully; or (2) completed partially without defect; or (3) failed but was recoverable. If an issue comes up that is not severe and is recoverable: file an issue, but still tick the box as successful.

### Onboarding
- [ ] Create new account
- [ ] Import account

### Accounts and Operations
- [ ] Send tez simple transaction
- [ ] Send token simple transaction
- [ ] Select Advanced Options
- [ ] Observe block count and confirmation in Operations tab
- [ ] Observe explorer, use explorer link in Operations tab
- [ ] Send transaction to or from a derived Account
- [ ] Send a Batch transaction tez only
- [ ] Send a Batch transaction single token
- [ ] Send a Batch transaction multi token
- [ ] Import a csv file to send a Batch transaction mono token
- [ ] Import a csv file to send a Batch transaction multi token
- [ ] Use link to csv spec
- [ ] Edit a transaction within a Batch
- [ ] Delete a transaction within a Batch
- [ ] Import account
- [ ] Export a secret
- [ ] Rename a secret
- [ ] Delete a secret
- [ ] Create derived Account
- [ ] Rename derived Account
- [ ] Add contact from list item in Operations tab
- [ ] Navigate through pages of Operations

### Beacon
- [ ] Request Permission
- [ ] Send 1 mutez to myself
- [ ] Connect and Delegate
- [ ] Sign Payload (Operation)
- [ ] Sign Payload (Micheline)
- [ ] Contract Call
- [ ] Batch
- [ ] Reset and Refresh
- [ ] Observe peer & permission in Settings

### Address Book
- [ ] Create alias
- [ ] Observe Copy&Paste 
- [ ] Observe QR code
- [ ] Rename alias
- [ ] Observe alias in Send form
- [ ] Delete alias

### Delegations
- [ ] Delegate an Account
- [ ] Observe the delegation
- [ ] Change baker
- [ ] Delete delegation

### Tokens
- [ ] Register token FA1.2 contract
- [ ] Delete token contract


### Settings
- [ ] Change verification blocks setting 
- [ ] Observe new blocks setting in Operations
- [ ] Change dark/light mode
- [ ] Connect to DApp with QR code scanning
- [ ] Connect to DApp with pairing request
- [ ] Remove Peer / Permission
- [ ] Add custom network
- [ ] Edit custom network
- [ ] Delete custom network
- [ ] Reset settings
- [ ] Offboard wallet

### Issues to Verify

 * [ ] [ISSUE_NUM - Example: #117]

## Issues Found

 * [ISSUE_NUM - Example: #117]

```
