[[_TOC_]]

We describe here how to update Umami gitlab package registry

 Warnings : 
 * :warning:  **Do not** use the _upload api_ as gitlab does not allow to clean those files later on.
 * :white_check_mark: Use only the _projects/packages_ api : gitlab does not currently allow to remove uploads : https://docs.gitlab.com/ee/user/packages/generic_packages/
 * :lock:  access_token : find or generate your acess token https://docs.gitlab.com/ee/api/index.html#personalproject-access-tokens


### send hidden package

add 1 specific file `$file`  as a package for `umami/$version`
```
curl --header "PRIVATE-TOKEN: [private access token]" --upload-file ./$file "https://gitlab.com/api/v4/projects/nomadic-labs%2Fumami-wallet%2Fumami/packages/generic/umami/$version/$file?status=hidden"
```


### send public package
add 1 specific file `$file`  as a package for `umami/$version`
```
curl --header "PRIVATE-TOKEN: [private access token]" --upload-file ./$file "https://gitlab.com/api/v4/projects/nomadic-labs%2Fumami-wallet%2Fumami/packages/generic/umami/$version/$file?status=default"
```

### list all packages (public and hidden)
* View all **public** packages
[https://gitlab.com/nomadic-labs/umami-wallet/umami/-/packages](https://gitlab.com/nomadic-labs/umami-wallet/umami/-/packages)
* List all **public** packages
```
curl --header "PRIVATE-TOKEN: [private access token]" "https://gitlab.com/api/v4/projects/nomadic-labs%2Fumami-wallet%2Fumami/packages" | jq
```

* List all **hidden** packages 
```
curl --header "PRIVATE-TOKEN: [private access token]"  "https://gitlab.com/api/v4/projects/nomadic-labs%2Fumami-wallet%2Fumami/packages?status=hidden" | jq
```


### delete a specific package

* Step 1 : find the **delete URL** from the list of packages :

```
curl --header "PRIVATE-TOKEN: [private access token]"  "https://gitlab.com/api/v4/projects/nomadic-labs%2Fumami-wallet%2Fumami/packages" | jq 
```
(or add `?status=hidden"` at the end of the URL to get the hidden packages )


#### delete a public package (curl)
* Step 1 : find the **delete URL** (cf. [step 1](#delete-a-specific-package))

* Step 2 :
 find the jpath `'.[]._links.delete_api_path'` corresponding to the package to remove

* Step 3 : call the deletion
```
curl --header "PRIVATE-TOKEN: [private access token]"  --request DELETE "<delete_api_path from step 2>"
```


#### delete an hidden package (web)
(there seems to be a bug using the `delete_api_path` for hidden packages)

* Step 1 : find the **delete URL** (cf. [step 1](#delete-a-specific-package))

* Step 2 :
 find the jpath `'.[]._links.web_path'` corresponding to the package to remove

* Step 3 : visit the url 
```
https://gitlab.com/<value from step 2>
```
and use the delete action.
