**To get xdebug working on Laravel Homestead:**

1. Install VS Code extension
2. Run `xon`
3. `sudo nano /etc/php/7.3/cli/conf.d/20-xdebug.ini` or your specific version
4. Paste this text
    ```
    zend_extension=xdebug.so
    xdebug.remote_autostart=1
    xdebug.remote_enable = 1
    xdebug.remote_port = 9000
    xdebug.max_nesting_level = 512
    xdebug.remote_host=10.0.2.2
    ;xdebug.remote_connect_back = 1
    ;xdebug.remote_log=/home/vagrant/code/xdebug-log.txt
    ```
5. `sudo service php7.3-fpm restart`
6. Listen using the VSCode [PHP Debug](https://marketplace.visualstudio.com/items?itemName=felixfbecker.php-debug)

## Note

Don't forget to port map your project in the `launch.json` config for the PHP Debug plugin. Here's my working example:

```json
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Listen for XDebug",
            "type": "php",
            "request": "launch",
            "port": 9000,
            "pathMappings": {
                "/home/vagrant/houseable": "${workspaceRoot}",
            },
        },
        {
            "name": "Launch currently open script",
            "type": "php",
            "request": "launch",
            "program": "${file}",
            "cwd": "${fileDirname}",
            "port": 9000
        },
        {
            "name": "Listen for XDebug on Homestead",
            "type": "php",
            "request": "launch",
            "pathMappings": {
                "/home/vagrant/code": "C:/Users/Braunson/Documents/GitHub/project",
            },
            "port": 9000
        }
    ]
}
```