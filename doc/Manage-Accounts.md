[TOC]

## Getting Started

### :desktop: Desktop

During your first installation of Umami desktop or following an offboarding, you will have to select one of the following options:

- [Create a New Secret](#desktop-desktop-1)
- [Import a Secret with a Recovery Phrase](#desktop-desktop-2)
- [Restore from Backup File](#desktop-restore-from-backup-file)
- [Connect a Ledger Device](#desktop-connect-a-ledger-device)
- [Sign up or Sign in with Google](#desktop-sign-up-or-sign-in-with-your-google-account)

You will be guided through each process if you select it.

   ![KB_-_Desktop_-_Options_first_onboarding](uploads/f4073d4c8e054192725329f2c18ce5e3/KB_-_Desktop_-_Options_first_onboarding.png)

You will also be able to create or import additional secrets and accounts at any other point:

1. In the side navigation bar, click the **Accounts** tab.
2. At the top right corner of the screen, click **Management View**.
3. Click **Create or Import Secret**. <br>

   ![KB_-_Desktop_-_Create_or_import_secret](uploads/f80e9cb819abfe5643fd0526066a1d52/KB_-_Desktop_-_Create_or_import_secret.png)

4. Select the desired option.

   ![KB_-_Desktop_-_Onboarding_choice](uploads/7745fb2da7bd68dceaecca0c48107a27/KB_-_Desktop_-_Onboarding_choice.png)

----

### :iphone: Mobile

During your first installation of Umami mobile or if you have offboarded Umami mobile previously, you will have to select one of the following options:

- [Create a New Secret](#iphone-mobile-1)
- [Import a Secret with a Recovery Phrase](#iphone-mobile-2)
- [Import a Secret into Umami Mobile](#desktop-import-a-secret-into-umami-mobile)
 
![mobile_-_onboarding.svg](uploads/6027d51e03c7532a7df595c7a77ef3f8/mobile_-_onboarding.svg)

<br>

## Create a New Secret

### :desktop: Desktop

1. Click **Create New Secret**.

2. Record your 24-words recovery phrase. <br> 
   
   ![KB_-_Desktop_-_Recovery_phrase_censored.svg](uploads/a1cc7f21b646a0fc7c459bba9849905d/KB_-_Desktop_-_Recovery_phrase_censored.svg)

3. Verify that you have properly recorded your recovery phrase by entering the words corresponding to each sequence number. <br> 

   ![KB_-_Desktop_-_Create_new_secret_-_verify.svg](uploads/87c132041db42228f9b147158ab90301/KB_-_Desktop_-_Create_new_secret_-_verify.svg)

4. Specify a [custom derivation path](#desktop-set-a-custom-derivation-path) or leave as it is and click **Continue**. <br> 

   ![KB_-_Desktop_-_Create_new_secret_-_Derivation_path.svg](uploads/c39d8596298c384cf3dd22ca20683554/KB_-_Desktop_-_Create_new_secret_-_Derivation_path.svg)

5. Optional. Select a storage location for a backup file. You can either click **Browse for folder** or enter the folder’s pathname. Click **Continue**. You may also skip this step by clicking **Set up later in settings**. You will be able to create a backup file later on in the Settings tab. <br> 

   ![KB_-_Desktop_-_Create_new_secret_-_Storage_location.svg](uploads/0a8582dfe91d297c97f36a811bd5514f/KB_-_Desktop_-_Create_new_secret_-_Storage_location.svg)

6. Set a password to secure your wallet.<br> 

   ![KB_-_Desktop_-_Create_new_secret_-_Password.svg](uploads/50f355670de4ddf347f2607b78a45fd3/KB_-_Desktop_-_Create_new_secret_-_Password.svg)

----

### :iphone: Mobile

1. Tap on **Create New Secret**.

2. Record your 24-words recovery phrase. <br> 

   ![mobile_-_record_reco_phrase.svg](uploads/3ecca370a7dc8c5594f5e72f99eaee42/mobile_-_record_reco_phrase.svg)

3. Verify that you have properly recorded your recovery phrase by selecting the word corresponding to each sequence number. <br> 
   
   ![mobile_-_reco_phra_check_x4.svg](uploads/9aa6915d4d6e354f7efc205e6fed25bb/mobile_-_reco_phra_check_x4.svg)

4. Set a password to secure your wallet and decide if you want to use biometric authentication with your wallet by switching the toggle on/off. <br> 

   ![mobile_-_set_password.svg](uploads/27a8700ab027d2a41323a66ad5c04b2a/mobile_-_set_password.svg)

<br>

## :desktop: Import a Secret with a Recovery Phrase
Umami support various recovery phrase lengths: 12, 15, 18, 21 or 24 words. This enables users to import secrets from other Tezos wallets.

### :desktop: Desktop

1. Click **Import Secret with Recovery Phrase**.

2. In the entry form, select the correct recovery phrase format. <br>
 
   ![KB_-_Desktop_-_Recovery_phrase_format.svg](uploads/668ca615b50370b05fa1ad6e3d42e885/KB_-_Desktop_-_Recovery_phrase_format.svg)

3. Enter the words that compose the recovery phrase.

4. Optional. Click **Customize Derivation Path** if you want to specify a [custom derivation path](#desktop-set-a-custom-derivation-path).

5. Set a password that will protect your wallet.

----

### :iphone: Mobile

1. Tap on **Import Secret with Recovery Phrase**.

2. Enter the words that compose the recovery phrase and tap on **Continue**. <br> 

   ![mobile_-_import_secret_-_reco_phrase.svg](uploads/df3406df3eb4eac0453113e66d8a5c0a/mobile_-_import_secret_-_reco_phrase.svg)

3. Set a password to secure your wallet and decide if you want to use biometric authentication with your wallet by switching the toggle on/off.

<br>

## :desktop: Restore from Backup File

This option is available only during your first installation of Umami or if you have offboarded Umami previously. Umami also supports backup files from Galleon.

1. Click **Restore from Backup**.

2. Select your backup file. You can either click **Upload File** or enter the file’s pathname.

3. Enter the password used to encrypt the file. <br> 

   ![KB_-_Desktop_-_Restore_from_backup_1](uploads/e513fe3be4faef564e2bbe7fb34ceb8a/KB_-_Desktop_-_Restore_from_backup_1.png)

4. Click **Access wallet**. <br> 
   Umami wallet opens with your keys displayed.

<br>

## :desktop: Connect a Ledger Device

> **Before you Start**
> - [ ] Plug the Ledger into the computer using a USB cable.
> - [ ] Unlock your Ledger.
> - [ ] Make sure your Ledger has the latest firmware version.
> - [ ] Install and open the Tezos Wallet app on your Ledger.
<br/>

1. In Umami desktop, click **Connect Ledger**.

2. Click the **Export Public Key** button.

3. On the Ledger device, confirm the public key export.

5. In Umami desktop, a popup displaying the list of accounts opens. <br> 

   ![KB_-_Desktop_-_Ledger_-_Accounts_list](uploads/72b6a60e99ab992525e9d2eb31779d73/KB_-_Desktop_-_Ledger_-_Accounts_list.png)

6. Optional. Click **Advanced Options** if you want to [select a derivation scheme](#desktop-set-a-derivation-scheme) or specify a [custom derivation path](#set-a-custom-derivation-path-%EF%B8%8F). Then click **Verify Accounts** and check the accounts you are about to import.

7. Click **Import**.

<br>

## :desktop: Sign up or Sign in with your Google account

This method will load a seedless account. As such, there is no recovery phrase associated to this account.

1. Click the **Google** button.

2. Choose the Google account you want to use.

3. Allow Umami to access your Google account.

<br>

## Show Recovery Phrase

### :desktop: Desktop

1. In the side navigation bar, click the **Accounts** tab.

2. At the top right corner of the screen, click **Management View**.

3. Next to a secret, on the right, click the **More** button. In the menu, click **Show**. <br> 

   ![KB_-_Desktop_-_Reveal_1_3](uploads/2bbd954a815a2bc68e8c9641924ba21c/KB_-_Desktop_-_Reveal_1_3.png)

4. Enter your password to reveal your recovery phrase. <br/>
   Your recovery phrase is displayed in a popup window.

----

### :iphone: Mobile

1. Tap the **Settings** icon at the top right corner of the screen. <br> 

   ![mobile_-_settings_icon.svg](uploads/6a0f4b205f420a90b06f358c4daa1fde/mobile_-_settings_icon.svg)

2. Select **Show recovery phrase**. <br> 

   ![mobile_-_settings_list_reco_phra.svg](uploads/d8de22a0c18f86847c0cfda12a4d2d32/mobile_-_settings_list_reco_phra.svg)

3. Authenticate to reveal the recovery phrase.

<br>

## :desktop: Import a Secret into Umami Mobile 

This option is available only during your first installation of Umami mobile or if you have offboarded Umami mobile previously.

1. In Umami desktop, in the side navigation bar, click the **Accounts** tab.

2. At the top right corner of the screen, click **Management View**.

3. Next to a secret, on the right, click the **Export** button. <br> 

   ![KB_-_Desktop_-_Export_to_mobile_1](uploads/93cd7d1430f365f0932e748958a4e954/KB_-_Desktop_-_Export_to_mobile_1.png)<br/> 

   A popup displaying a QR code opens. <br> 

   ![KB_-_Desktop_-_Export_to_mobile_2](uploads/955d783a2994d1391afe16ffb40a740e/KB_-_Desktop_-_Export_to_mobile_2.png)

4. Open Umami wallet on your mobile and tap **Import Secret** with Umami desktop.

5. Tap **Scan QR** and scan the QR code displayed in Umami desktop. 
<br/> Umami mobile opens with your secret imported.

<br>

## :desktop: Create a Backup File

With a backup file generated in Umami, you will only be able to restore your accounts on another installation of Umami. Galleon backup files are also supported. Please note that the backup file can only contain secrets that have a recovery phrase.

1. In the side navigation bar, at the bottom, click the **Settings** icon button.

2. In the Settings tab, find the **Wallet Backup** section near the bottom of the page.

3. Switch the **toggle** on and select the file’s path. You can either click **Browse for folder** or enter the folder’s pathname. Click **Save**. <br> 

   ![KB_-_Desktop_-_Backup_file_1](uploads/0b0d183776161f5cb878be3c454a3a65/KB_-_Desktop_-_Backup_file_1.png)
   
   ![KB_-_Desktop_-_Backup_file_2](uploads/4f25a469cae8dadc3c562fc5100123bc/KB_-_Desktop_-_Backup_file_2.png)
   
   ![KB_-_Desktop_-_Backup_file_3](uploads/dbfe4900191a3469c70392d2b17b7a72/KB_-_Desktop_-_Backup_file_3.png)

4. Click **Save**.

:warning: Please note that the backup file is a password-protected. If you want to restore your wallet from a backup, you will need both the backup file and the password used to encrypt it.

<br>

## Derive an Account from a Secret

### :desktop: Desktop

1. In the side navigation bar, click the **Accounts** tab.

2. At the top right corner of the screen, click **Management View**.

3. Next to a secret, on the right, click the **Add Account** button. <br> 

   ![KB_-_Desktop_-_Add_account](uploads/a2a3486273cd34c466a8f379a1323ac3/KB_-_Desktop_-_Add_account.png)

4. Enter a name for the account and click **Add**.

5. Enter your password and click **Confirm**.

----

### :iphone: Mobile

1. Tap on the **Swap** icon button at the top right corner of the screen. <br> 

   ![mobile_-_add_account_-_swap_icon.svg](uploads/23eea7ded3c57ac086d843dccb59ec91/mobile_-_add_account_-_swap_icon.svg)

2. Tap on the **Add** icon button at the top right corner of the screen. <br> 

   ![mobile_-_add_account_-_add_icon.svg](uploads/aefef88970b2259cfc64b02762327027/mobile_-_add_account_-_add_icon.svg)

3. Choose a name for the account you are about to create.

4. Authenticate to reveal the recovery phrase.

<br>

## :desktop: Remove a Secret or an Account

1. In the side navigation bar, click the **Accounts** tab.

2. At the top right corner of the screen, click **Management View**.

3. Next to a secret or a Google account, on the right, click the More button. In the menu, click **Delete**. <br> 

   ![KB_-_Desktop_-_Delete](uploads/08c101512354cb2772241ddd1ab4326b/KB_-_Desktop_-_Delete.png)

4. Confirm and click **Delete**.

<br>

## :desktop: Scan a Secret

If an account is not displayed in your wallet, you can run a scan of the secret. This will retrieve all the derived accounts active on the blockchain.

1. In the side navigation bar, click the **Accounts** tab.

2. At the top right corner of the screen, click **Management View**.

3. Next to a secret, on the right, click the **More** button. In the menu, click **Scan**.

4. Enter your password and click **Confirm**.

5. A list of active derived accounts is displayed, click **Import** to add them to your wallet. <br> 

   ![KB_-_Desktop_-_Scan_-_List](uploads/ab1480c5e12150bfb030dd0542f203b2/KB_-_Desktop_-_Scan_-_List.png)

<br>

## :desktop: Edit a Secret

1. In the side navigation bar, click the **Accounts** tab.

2. At the top right corner of the screen, click **Management View**.

3. Next to a secret, on the right, click the **More** button. In the menu, click **Edit**. <br> 

   ![KB_-_Desktop_-_Edit_secret](uploads/33a297ac0c3f94cd054c7622d6a57c93/KB_-_Desktop_-_Edit_secret.png)

4. Enter the new name of the secret.

5. Click **Update**.

<br>

## Edit an Account 

### :desktop: Desktop

1. In the side navigation bar, click the **Accounts** tab.

2. At the top right corner of the screen, click **Management View**.

3. Next to an account, on the right, click the **Pencil** button. <br> 

   ![KB_-_Desktop_-_Edit_account](uploads/10d71a3ca276367f0e54b933fa41555f/KB_-_Desktop_-_Edit_account.png)

4. Enter the new name of the account.

5. Click **Update**.

----

### :iphone: Mobile

1. Next to an account, on the right, tap on the **Swap** icon button. <br> 

   ![mobile_-_add_account_-_swap_icon.svg](uploads/119381ed608b136ac52124b386c74cbb/mobile_-_add_account_-_swap_icon.svg)

2. Next to an account, on the right, tap on the **Pencil** icon button. <br> 

   ![mobile_-_edit_account_-_edit_icon.svg](uploads/d76ba3666a8d53ab5c1e66800e8e99b6/mobile_-_edit_account_-_edit_icon.svg)

3. Enter the new name of the account and tap **Save**.

<br>

## :desktop: Set a Custom Derivation Path

This is an advanced feature available during the creation and the importation of a secret. This feature allows users to access different account addresses and create new addresses. 
 
By default, Umami uses the following path `m/44'/1729'/?'/0'` and the default key. This path is slightly different from the [BIP-44 specification](https://github.com/bitcoin/bips/blob/master/bip-0044.mediawiki). The wildcard `?'` stands for the account index, which is incremented as Umami scans for a secret’s derived accounts as well as whenever a user creates a new address in Umami.
 
The derivation path is made up of 5 levels and indexes, each with a special meaning:

| Level | Index | Meaning |
|---|---|---|
| 1 | `m` | Refers to the master key. |
| 2 | `purpose'` | A constant set to `44'`. |
| 3 | `coin_type'` | A constant set for each blockchain. For Tezos, the number is `1729'`. |
| 4 | `account'` | Splits the key space into independent user identities, so the wallet never mixes the coins across different accounts. Users can use these accounts to organize the funds in the same fashion as bank accounts; for saving purposes, for company purposes, for common expenses, etc. <br/> Accounts are numbered from index 0 in sequentially increasing manner. |
| 5 | `address_index'` | Addresses are numbered from index 0 in sequentially increasing manner. <br/> This number is used as a child index in [BIP32 derivation](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki). |

<br>

***Steps***

1. As you are importing a secret, click **Customize Derivation Path**.

2. Enter a custom derivation path. Please note that Umami will not accept paths that do not begin with `m/44'/1729'`. Here are examples of derivation paths and the keys derived in Umami.

| Level | Index |
|---|---|
| `m/44'/1729'/?'/0'` | All of the revealed addresses with a positive balance (`m/44'/1729'/0'/0'`, then `m/44'/1729'/1'/0'` , `m/44'/1729'/2'/0'` and so on) |
| `m/44'/1729'/0'/0'` | First address |
| `m/44'/1729'/1'/0'` | Second address |
| `m/44'/1729'/1'/1'` | ⚠️ None - Invalid path in Umami |
| `m/44'/1729'/2'/0'` | Third address |

<br>

## :desktop: Set a Derivation Scheme

This is an advanced feature available only if you connect a Ledger device to Umami wallet. The derivation scheme (or elliptic curve) doesn’t need to be changed. This feature concerns the creation of new addresses. 

Umami supports 3 derivation schemes. Depending on the one you choose, the new implicit account addresses you create will start with either `tz1`, `tz2`, or `tz3`.

| Derivation Scheme | Address Prefix |
|---|---|
|Ed25519|`tz1`|
|Secp256k1|`tz2`|
|P-256|`tz3`|

<br>

***Steps***

1. As you are connecting a Ledger device to Umami, click **Advanced Options** to select a derivation scheme or specify a custom derivation path. <br> 

   ![KB_-_Desktop_-_Ledger_-_Advanced_options](uploads/d1ffcc3a9cd25ea19b13a4f275e55daa/KB_-_Desktop_-_Ledger_-_Advanced_options.png)

   ![KB_-_Desktop_-_Ledger_-_Advanced_options__menu_open_](uploads/8560d8ca032896cae0d8a942d9e64dc1/KB_-_Desktop_-_Ledger_-_Advanced_options__menu_open_.png)

2. Click **Verify Accounts** and check the accounts you are about to import.

3. Click **Import**.

<br>

## Offboard Wallet

Offboarding will permanently delete any data from your computer or mobile. 

Your accounts are still available to be imported in the future. 

⚠️ In order to regain access to your accounts, please make sure that you keep the recovery phrase.

### :desktop: Desktop

1. In the side navigation bar, at the bottom, click the **Settings** icon button.

2. In the Settings tab, find the **Danger Zone** section at the bottom of the page.

3. Click on **Offboard**.

4. Acknowledge that you have read and understood the disclaimer. Click **Confirm**. <br> 

   ![KB_-_Desktop_-_Offboard_wallet](uploads/60d4d19ed3e051e6d60d71e85088ef5a/KB_-_Desktop_-_Offboard_wallet.png)

----

### :iphone: Mobile

1. Tap the **Settings** icon at the top right corner of the screen. 

2. Select **Offboard Wallet**.

3. Acknowledge that you have read and understood the disclaimer. Tap **Confirm**.

<br />

---
<br />

Need further assistance? We're happy to help! 

* :e-mail: [Send an e-mail to Umami support](mailto:umami-support@nomadic-labs.com)
* :open_file_folder: [Open a support issue on Gitlab](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/issues/new?issuable_template=support)
* :speech_balloon: [Ask your question on Umami Slack channel](https://tezos-dev.slack.com/archives/C01TT28QR18)
<br />