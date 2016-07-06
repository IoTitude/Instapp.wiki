## Testing Ionic app with the browser

Robot Framework with extendedselenium2library was used to test the Ionic application in the browser.

Testing was overall very simple, but Ionic's side menu didn't work with selenium as expected. The problem was that selenium didn't "see" the menu button and so was not able to simulate a click on it. It was likely caused by styling that was applied by Ionic (transform3d?). The solution was to force a click on the element using javascript. There was a Robot Framework keyword that allowed the following command to be issued:

```
Execute Javascript    document.getElementById('menu-button-id').click()
```

More about testing can be found in other repos under this [organization](https://github.com/IoTitude).


## How to commit a file and ignore further changes

This was useful with the BaasBox configuration file. This way it was easy to have a template in the repo and then locally change the configuration without having git suggest you commit the changes.

To ignore:

```shell
git update-index --assume-unchanged [<file> ...]
```

To unignore:

```shell
git update-index --no-assume-unchanged [<file> ...]
```

List all ignored files:

```shell
git ls-files -v | grep '^[[:lower:]]'
```
