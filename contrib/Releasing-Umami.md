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
curl 
  --header "PRIVATE-TOKEN: <PRIVATE-TOKEN>" 
  --upload-file umami-<VERSION>.<EXT> 
  "https://gitlab.com/api/v4/projects/nomadic-labs%2Fumami-wallet%2Fumami/packages/generic/umami/<VERSION>/umami-<VERSION>.<EXT>?status=default"
```