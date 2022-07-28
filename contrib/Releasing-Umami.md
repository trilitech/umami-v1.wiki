[[_TOC_]]

## Compile a binary on your system

- Run the command:

```
yarn electron:build
```

### MacOs

**Doc TODO**


### Linux

- Install snap (from your package manager) and snapcraft from snap:
```
snap install snapcraft
```

- @picdc comment: I recommend using [LXD](https://snapcraft.io/docs/build-on-lxd) as backend to build the snap:
```
snap install lxd
sudo lxd init
```

- Install `rpmbuild` from your package manager (on fedora, the packages are `fedora-packager rpmdevtools`).

- Once everything is in order, simply use `make dist`: it will generate the packages in the `dist` folder.

#### Snap upload

- Install the `review-tools`
```
sudo snap install review-tools
```

- _First time only_ Login with snap using the credentials:
```
snapcraft login
```

- Upload the newly built snap
```
snapcraft upload dist/umami_x.y.z.snap
```

- On [umami release page](https://snapcraft.io/umami/releases), drag and drop the newly uploaded binary into the `stable` channel and save. Note this can be done directly during the upload.
![image](uploads/50088616741f5c80b35cc06021ed3e78/image.png)

### Windows

Currently nothing particular as we don't sign the app on windows.

## Upload a binary to gitlab package registry

See here [Umami's package registry documentation](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/wikis/contrib/Umami-packages-registry)

- [Generate a private token](https://gitlab.com/-/profile/personal_access_tokens)

With auto update, all files should be located under the same directory called `update`.

```
curl 
  --header "PRIVATE-TOKEN: <PRIVATE-TOKEN>"
  --upload-file umami-<VERSION>.<EXT> 
  "https://gitlab.com/api/v4/projects/nomadic-labs%2Fumami-wallet%2Fumami/packages/generic/umami/update/umami-<VERSION>.<EXT>?status=default"
```

Then, the `lastest.yml` must be uploaded in the same place. After uploading, previous `lastest.yml` must be removed.

```
curl 
  --header "PRIVATE-TOKEN: <PRIVATE-TOKEN>" 
  --upload-file latest-linux.yml "https://gitlab.com/api/v4/projects/nomadic-labs%2Fumami-wallet%2Fumami/packages/generic/umami/update/latest-linux.yml?status=default"
```

:warning: For MacOS, the `umami-<version>-mac.zip` has to be uploaded too.

```
curl 
  --header "PRIVATE-TOKEN: <PRIVATE-TOKEN>" 
  --upload-file umami-<version>-mac.zip "https://gitlab.com/api/v4/projects/nomadic-labs%2Fumami-wallet%2Fumami/packages/generic/umami/update/umami-<version>-mac.zip?status=default"
```

## Create a release (gitlab)

1. Close [all the issues labeled](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/issues?sort=updated_desc&state=opened&label_name[]=state::latest+release) ~19703685
2. Open a [new release](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/releases)

3. Add the files using the links from the [package registry](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/packages)

4. Add the patch note. Use [issues tagged](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/issues?sort=updated_desc&state=opened&label_name[]=state::develop+branch) ~19659929 as source of truth

5. Set all issues above to ~19703685


### Communication 

* Coordinate with DRI for umamiwallet.com link update

* Coordinate with the communication and DRI for the following :
  * Add a mention in the [Nomadic-labs Weekly staff meet](https://docs.google.com/document/d/1gb4ItySuMP0zO67tFgfcipA37qwZkfG4/edit#heading=h.b8060i5csbt) 
  * Add mention in [slack tezos-dev #umami](https://tezos-dev.slack.com/archives/C01TT28QR18) (public)
  * Add mention in [twitter umamiwallet](https://twitter.com/UmamiWallet)