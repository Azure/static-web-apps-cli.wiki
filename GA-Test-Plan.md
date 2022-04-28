Before running each test plan, install the latest source from the GA branch:
1. `git clone -b ga http://github.com/Azure/static-web-apps-cli.git`
1. `cd static-web-apps-cli`
1. `npm install`
1. `npm run build`
1. `npm test`
1. `npm link`

### `swa init`

TODO

### `swa login`

Test plan:

1. make sure there are no issues during `npm install`
1. make sure there are no issues during `npm run build`
1. make sure there are no issues during `npm test`
1. login using keychain: `node ./dist/cli/bin.js login --use-keychain`
   - you might be asked to enter your system password.
   - the browser window will open 
   - login with your Azure account
1. login without keychain: `node ./dist/cli/bin.js login --no-use-keychain`
   - the browser window will open 
   - login with your Azure account
1. make sure the file `​.env` ​has been created with the right project credentials
```
AZURE_SUBSCRIPTION_ID=00000000-0000-0000-0000-000000000000
AZURE_TENANT_ID=00000000-0000-0000-0000-000000000000
```
1. make sure the `.gitignore` file got updated with the `.env` entry.
   - only applicable if you are in a git project.
1. run `node ./dist/cli/bin.js login --use-keychain false` again, the `.env` file will be used (no prompts)
1. run `node ./dist/cli/bin.js login --use-keychain true` again, the `.env` file will be used (no prompts)
1. try a different combination of flags (see `swa login -h`)

### `swa start`

TODO

### `swa build`

TODO

### `swa deploy`

TODO