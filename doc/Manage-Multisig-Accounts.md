[[_TOC_]]

## What is a multisig contract?

A Multisig (multiple-signature) contract is a smart contract that requires multiple valid signatures to execute actions. <br>
This is useful for avoiding single points of failure for contracts holding substantial amounts of tez or other tokens. <br>
Multisigs also divide responsibility for contract execution and key management between multiple authorized parties and prevent that the loss of a single private key leads to an irreversible loss of funds. 

Multisigs behave similarly to implicit accounts, except that they implement an M-of-N requirement. M of N (where M ≤ N, and N ≥ 1) represents the threshold of the wallet, with M being the required number of signatures or keys to execute actions and N being the total number of signatures or keys involved. For instance, a 2 out of 4 multisig requires two out of four possible valid signatures. This means the funds are still retrievable even if two signatures are lost. It also means that the majority of key-holders must agree and sign in order for the contract to execute actions.

Here's the workflow for a multisig owned by implicit accounts:

1. A co-owner prepares (`{propose}`) a transaction.<br>
    When a user prepares a transaction, it is automatically signed (`{approve}`).
2. M co-owners sign the operation (`{approve}`) until the threshold is met.
3. A co-owner submits (`{execute}`) the transaction. 

The multisig contract currently used in Umami allows the following actions:
- Receiving tez and tokens (FA1.2 and FA2)
- Transfer tez and tokens (FA1.2 and FA2) owned by the contract
- Delegate the tez balance owned by the contract

**<ins>Note</ins>:** Receiving tez and tokens does not require the agreement of the multisig co-owners, anybody can send assets to the contract. You can also execute the operations listed above in a batch.



## Create a new multisig contract

1. Go to the Contracts tab and click the **Multisig** subtab.
1. At the top left, click **Create new multisig**.
1. Add a contract name.
1. Add owners to the contract.
1. Set a threshold —the number of signatures required for an operation to be injected into the blockchain.
1. Review the contract’s details and click the **Submit** button.
1. Review the operation details, enter your password and click **Confirm**.

**<ins>Note</ins>:**  You won’t be able to change the multisig owners nor the threshold afterwards. 


## Register a multisig contract

1. Go to the Contracts tab and click the **Multisig** subtab.
1. At the top left, click **Register Contract**.
1. Add the KT1 address of a multisig contract.
1. Click **Validate**.
1. Add a contract name.
1. Click **Register**.
1. Review the contract details and click **Add**. <br>
   The multisig contract is added to the list.


## Prepare a multisig transaction 

1. At the top left in the menu bar, click **Send**.
1. Enter an amount.
1. (Optional) Select a token.
1. Select a multisig contract as Sender account.
1. Select the recipient.
1. Click **Prepare Transaction**.
1. (Optional) Select which of your implicit account owning the multisig contract will sign the operation proposal and click **Continue**. If you want to use a multisig and an implicit account, please refer to the [Nesting multisigs](#nesting-multisigs) section for more details.
1. Review the details of the operation, enter your password and click **Confirm**. <br>
1. Go to the Operations tab and select the Multisig subtab to follow the operation’s status updates.  <br>

**<ins>Note</ins>:** This step actually combines the preparation and the signature of the operation.

## Sign a multisig operation

1. Go to the Operations tab and click the **In Preparation** subtab.
1. Select a pending operation and expand it. Go to the left of your implicit account, then click **Sign**.

**<ins>Tip</ins>:** If there's only one signature missing to a proposed operation, you can combine the signature and submission of the operation by directly clicking the **Submit** button. You will be presented with a batch operation (`[approve,execute]`), enter your password and click **Confirm**.


## Submit a multisig operation

1. Go to the Operations tab and click the **In Preparation** subtab.
1. Select a pending operation that has met the signature threshold and expand it. Go to the left of your implicit account, then click **Submit**.
1. Review the details of the operation, enter your password and click **Confirm**.

**<ins>Tip</ins>:** If there's only one signature missing to a proposed operation, you can combine the signature and submission of the operation by directly clicking the **Submit** button. You will be presented with a batch operation (`[approve,execute]`), enter your password and click **Confirm**.


## Prepare a multisig batch transaction

1. At the top left in the menu bar, click the **Send** button.
2. Enter an amount.
3. (Optional) Select a token.
4. Select a multisig contract as Sender account.
5. Add a recipient. 
6. Click **Add to Batch**.  <br>
   Use this method to add as many token transfer as you like in the batch. 
7. Go to the Batch Tab and select the Multisig account at the top left.  <br>
   All the operation batched up until now will be listed.
8. At the top right, click **Prepare Batch**.
9. Review the details of the operation, enter your password and click **Confirm** to sign and propose the batch to the multisig contract's co-owners. <br>
   The batch is ready to be reviewed, signed and eventually submitted by any co-owner of the multisig contract.
10. Go to the Operations tab and click the **In Preparation** subtab to follow the operation’s status updates.  <br> 


## Add multisig accounts operations into a batch transaction

1. Go to the Contracts tab, select a multisig account at the top left and click the **In preparation** subtab.
2. Select a pending operation that has met the signature threshold and expand it. Go to the left of your implicit account, then click **Add to Batch**.  <br>
   The operation will be added to the batch of your implicit account that is a co-owner of the multisig contract.


## Delegate a multisig contract

1. Go to the Accounts tab an click the subtab **Multisig Accounts**. Next to a multisig account, to the right, click the **Delegate** button.
2. In the delegate form, select a baker by clicking the See list button or paste a baker’s tz address.
3. Click Confirm delegation.
4. (Optional) Select which of your implicit account owning the multisig contract will sign the operation proposal and click **Continue**.
5. Review the details of the operation, enter your password and click **Confirm**.
6. Go to the Operations tab and select the **In Preparation** subtab to follow the operation’s status updates.


## Nesting multisigs

You can nest multisigs within multisigs and use a multisig as co-owner. <br>
Imagine there’s a Multisig 2 `M2` which is co-owned by Multisig 1 `M1` which is itself co-owned by Alice's implicit account (tz...). And Alice wants to send 1 tez to Bob from `M2`.
The workflow would look like this:
1. Alice opens the Send form and prepares (`{propose}`) a transaction of 1 tez with `M2` as source and Bob as a recipient. <br>
Umami will detect `M2` is co-owned by `M1` which is co-owned by Alice's implicit account. What Alice is actually doing is creating a proposal `Propose to M1 to (Propose to M2 to (Transfer 1 tez to Bob))`. Let's call this operation P1.
1. M co-owners of `M1` sign (`{approve}`) P1 until the threshold is met.
1. A co-owner of `M1` submits (`{execute}`) P1. <br>
   Once P1 is executed, M1 creates a proposal `Propose to M2 to (Transfer 1 tez to Bob)`. We'll call that operation P2.
1. M co-owners of `M2` sign (`{approve}`) P2 until the threshold is met.
1. A co-owner of `M2` submits (`{execute}`) P2.


## Current limitations

* You cannot (propose to) originate a new multisig with a multisig using Umami.
* Once a multisig contract is originated, you won’t be able to change the multisig owners nor the threshold afterwards. 
* You cannot create a proposal to call a custom entrypoint or pass a parameter (This feature is available for implicit accounts only via .csv files in the Batch tab. We were not able to extend it to multisig as we cannot generate the lambda at this point). Exceptions are the following combinations of entrypoint/parameter type:

  ```
  %propose lambda(unit, list(operation))
  %execute nat
  %approve nat
  ```

   That's because Umami does have a special case for the multisig's entrypoint, so if your contract is using the same interface, then it's going to work out.


<br />

---

<br />

Need further assistance? [Ask for help.](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/wikis/FAQ/Ask-for-help) 

<br>