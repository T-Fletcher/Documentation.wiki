**Originally authored by Yi Jiang, 2022**

## Config in Lagoon

### Manual instruction.

 1. Enable DOCKERHOST in `.env`.

```
# Enable static dockerhost DNS
DOCKERHOST=host.docker.internal
```

2. Rebuild docker images 

`ahoy build cli` OR `ahoy build`

3. Enable Xdebug in docker image

`ahoy debug`

Equivalent custom command (Optional, instead of the manual instruction above, the following command is an equivalent).

`ahoy my debug`

## Configure Visual Studio Code.

1. Install the [PHP Debug extension](https://marketplace.visualstudio.com/items?itemName=xdebug.php-debug) by Felix Becker.
2. [Follow the instructions](https://marketplace.visualstudio.com/items?itemName=xdebug.php-debug#vs-code-configuration) to create a basic `launch.json` for PHP.
3. Add correct path mappings. For a typical GovCMS SaaS project, an example would be:

```
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Listen for Xdebug",
      "type": "php",
      "request": "launch",
      "port": 9000,
      "hostname": "localhost",
      "pathMappings": {
        "/app/config": "${workspaceFolder}/config",
        "/app/web/sites/default/files": "${workspaceFolder}/files",
        "/app/web/themes/custom/custom": "${workspaceFolder}/themes/custom"
      }
      // "stopOnEntry": true,
      // "log": true,
    }
  ]
}

```

4. In the Run tab of Visual Studio Code, click the green arrow next to “Listen for Xdebug”.
5. Enable Chrome Xdebug plugin on the listening page.
6. Load a webpage or run a Drush command.

Optional: Sync application folder out from `cli` image into workspace folder.

`ahoy my sync-app`

Mapping app folder in `launch.json` pathMapping entries.

`  "/app" : "${workspaceFolder}/app",`

## Reference: 

- https://docs.lagoon.sh/using-lagoon-advanced/setting-up-xdebug-with-lagoon/#configure-visual-studio-code 
- https://stackoverflow.com/questions/62104199/issues-when-debugging-php-in-vscode-using-docker-and-wsl2 

