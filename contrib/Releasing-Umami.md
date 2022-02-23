## Compile a binary on your system

- Run the command:

```
yarn electron:build
```

### MacOs

### Linux

### Windows

## Upload the binary to package registry

- [Generate a private token](https://gitlab.com/-/profile/personal_access_tokens)


- Run the following command: 

```
curl --header "PRIVATE-TOKEN: <PRIVATE-TOKEN>" 
  --upload-file umami-<version>.<ext> 
  "https://gitlab.com/api/v4/projects/nomadic-labs%2Fumami-wallet%2Fumami/packages/generic/umami/<version>/umami-<version>.<ext>?status=default"
```