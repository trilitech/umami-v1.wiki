### package.json

Autoupdate uses `electron-updater` internally. In order to use our own server - or a gitlab page - the `provider` must be marked as `generic`. The `url` parameters must point to where the binaries are located.
When building an application, `electron-builder` will provide both the binary, and a file called `latest{, -linux, -mac}.yml`, which contains the version number of the latest version. This is how electron knows which version to download.

### render/main thread problems

The autoupdater code can not be called from the render thread. We must then create a way of communicating between the react code, and the main thread.
For this, we use `IPC`. While `IPC` allows to send complex messages through a channel, we chose to model such as a message in a channel corresponds to an event. We thus open multiple channels. Following are different scenarios.


## Scenarios

#### From the button

###### No update available
```mermaid
sequenceDiagram
    participant Render thread
    participant Main thread
    Render thread ->>+ Main thread: check for updates
    Note right of Main thread: checks
    Main thread ->>- Render thread: update not available

```

<details><summary>Click to expand</summary>

```
[Render thread]                     [main thread]
       |                                 |
       | ------ check-for-updates -----> |
       |                                 |
       |                              (checks)
       |                                 |
       | <---- update-not-available ---- |
       |                                 |

```


</details>



###### Update available, quit and install

```mermaid
sequenceDiagram
    participant Render thread
    participant Main thread

    Render thread ->>+ Main thread: check and asks
    Note right of Main thread: checks
    Main thread ->>- Render thread: update available


    Render thread ->>+ Main thread: download update

    loop download
         Main thread --> Render thread: download progress 0 to 100
    end

    Main thread   ->>- Render thread: update downloaded
    Render thread ->> Main thread: quit and install

```

<details><summary>Click to expand</summary>

```
[Render thread]                     [Main thread]
       |                                 |
       | -------- check-and-ask -------> |
       |                                 |
       |                              (checks)
       |                                 |
       | <------ update-available ------ |
       |                                 |
       | ------- download-update ------> |
       |                                 |
       | <---- download-progress(0) ---- |
       |                                 |
                       ...
       |                                 |
       | <--- download-progress(100) --- |
       |                                 |
       | <------ update-downloaded ----- |
       |                                 |
       |                                 |
       |  ------ quit-and-install -----> |
       |                                 |
```


</details>


##### Update Server unavailable

```mermaid
sequenceDiagram
    participant Render thread
    participant Main thread
    Render thread ->>+ Main thread: check for updates
    Note right of Main thread: checks
    Note right of Main thread: errors
    Main thread ->>- Render thread: check update error

```


<details><summary>Click to expand</summary>

```
       |                                 |
       | ------ check-for-updates -----> |
       |                                 |
       |                              (checks)
       |                                 |
       |                              (errors)
       |                                 |
       | <----- check-update-error ----- |
       |                                 |

```

</details>

##### Error during download

```mermaid
sequenceDiagram
    participant Render thread
    participant Main thread

    Render thread ->>+ Main thread: check and asks
    Note right of Main thread: checks
    Main thread ->>- Render thread: update available


    Render thread ->>+ Main thread: download update

    loop download
         Main thread --> Render thread: download progress 0 to n
         Note right of Main thread: errors
    end

    Main thread   ->>- Render thread: update error (msg)

```




<details><summary>Click to expand</summary>

```
[Render thread]                     [Main thread]
       |                                 |
       | ------ check-for-updates -----> |
       |                                 |
       |                              (checks)
       |                                 |
       | <------ update-available ------ |
       |                                 |
       | ------- download-update ------> |
       |                                 |
       | <---- download-progress(0) ---- |
       |                                 |
       |                              (errors)
       |                                 |
       | <----- update-error(msg) ------ |
       |                                 |
```

</details>

</details>

Umami will poll the server for updates at start, and every consecutive hour. 
Updates can be downloaded in the background, if the user did not deactivate
the option.


## Testing

Firstly, build umami on the platform of your choice, and install it.
Then, change the version number in `package.json`, and rebuild the app.
After that, put both the `latest*.yml` and the built app on a web server.
When developing this feature, I used `http-server` to create a local server (`yarn http-server dist -p 8080`).
If you use a different url, you need to change the `build.publish.url` in `package.json`.
Launch umami, go to settings, and check for updates.
