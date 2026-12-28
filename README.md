# wp-plugin-devcontainer
A simple dev container template for WordPress plugin development.


# Features
- WP-CLI
- Composer
- Apache2
- Mock SMTP (Mailpit)
- PHP_CodeSniffer
- Ready to use NodeJS (NVM)
- Ready to use Playwright or Selenium (novnc)
- Xdebug
- phpinfo (http://localhost/phpinfo.php)


# How to use

> [!IMPORTANT]
> Strongly recommend: if you use Linux, your `uid` should be `1000`. Else docker may cause permission problems.

 1. Install requirements:
    * [Visual Studio Code](https://code.visualstudio.com/)
    * [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)
    * [Docker environment](https://code.visualstudio.com/docs/devcontainers/containers#_installation) (Linux PC is recommend)

    Remote Development:

       1. Prepare Linux PC. Recommended RAM is 4GB or higher.
       1. Install requirements in your terminal PC:
          * [Remote Development Extension Pack](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack)
       1. Configure server.
          * [Install docker](https://code.visualstudio.com/docs/devcontainers/containers#_installation:~:text=tricks%20for%20troubleshooting.-,Linux,-%3A).
          * Setup [Remote Tunnels](https://code.visualstudio.com/docs/remote/tunnels) or SSH (configure your router for forwarding ssh port).
          * Setup WoL or remote power-on method, if you need.
       1. Connect to server.
       1. Recommended: Install [Container Tools](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-containers) in server.

 1. Create your project directory.
 1. Open terminal and `cd /path/to/your-project`.
 1. Clone this repository. `git clone https://github.com/chrono-meter/wp-plugin-devcontainer.git .devcontainer`
 1. Create sub directories. `mkdir mariadb wp-content`
 1. Open your project directory in Visual Studio Code.
 1. Edit [wp-config-extra.php](wp-config-extra.php), [devcontainer.json](devcontainer.json), [docker-compose.yml](docker-compose.yml), [wordpress-base.Dockerfile](wordpress-base.Dockerfile) or others as necessary.
 1. Open dev container: `Ctrl+Shift+P` (Command pallete) → `Dev Containers: Open Folder in Container...`.
 1. Check or open WordPress via forward port: `Ctrl+Shift+P` (Command pallete) → `Forward a Ports` → `WordPress (80)` → open link in `Forwarded Address` column ![img](doc/vscode-open-forward-port.png)
 1. Login into WordPress. Default username is `admin`, password is `password` (If not set by environment variable).


# Mock SMTP

To see emails that sent from WordPress, `Ctrl+Shift+P` (Command pallet) → `Forward a Ports` → Find forwarded `8025` port and open it in your browser.


## Mailpit

See [https://mailpit.axllent.org/](https://mailpit.axllent.org/).


## MailHog

To check emails in your test, use [MailHog API v1](https://github.com/mailhog/MailHog/blob/master/docs/APIv1.md) or [MailHog API v2](https://github.com/mailhog/MailHog/blob/master/docs/APIv2.md).
[There are NodeJS and PHP client libraries.](https://github.com/mailhog/MailHog/blob/master/docs/LIBRARIES.md)


# References
 * WordPress Image
    * [Environment variables](https://hub.docker.com/_/wordpress#:~:text=How%20to%20use%20this%20image)
    * [docker-entrypoint.sh](https://github.com/docker-library/wordpress/blob/master/docker-entrypoint.sh)
    * [wp-config-docker.php](https://github.com/docker-library/wordpress/blob/master/wp-config-docker.php)
 * [devcontainer.json](devcontainer.json)
 * `devcontainer` service in [.devcontainer/common.yml](common.yml)
 * [docker-compose.yml](docker-compose.yml)


# Tips
 * Enter dev container console (shell): `Shift+Esc` or `Ctrl+Shift+@` (new console)
 * Forward a Ports: `Ctrl+Shift+P` (Command pallet) → `Forward a Ports`
 * Exit/Reopen/Rebuild dev container: `Ctrl+Shift+P` (Command pallet) → type `reopen` ![img](doc/vscode-cp-reopen.png)
 * Select and run task: `Shift+Alt+F10` → Select task
 * Run test: `Ctrl+Shift+P` (Command pallet) → `Tasks: Run Test Task`
 * Run build tasks: `Ctrl+F9`
 * [Find your favorite key bindings.](https://marketplace.visualstudio.com/search?target=VSCode&category=Keymaps&sortBy=Installs)
 * Reload apache (if you don't want to restart dev container): Run `/etc/init.d/apache2 reload` in dev container's console


## Unable to download Playwright browser binary.
Playwright uses "storage.googleapis.com" for downloading browser binaries. When you enabled controling outgoing connections, the default configuration will not allow connections to "storage.googleapis.com.". This is because of concerns regarding the significant scope of the impact.

Please locate the lines related to `storage.googleapis.com` within [coredns.caddyfile](coredns.caddyfile) and uncomment them.


## Xdebug
 1. Install [Xdebug Helper by JetBrains](https://chromewebstore.google.com/detail/xdebug-helper-by-jetbrain/aoelhdemabeimdhedkidlnbkfhnhgnhm).
     Alternatively, you can use this bookmark. (Though, nowadays, JavaScript saved in a bookmark cannot be executed directly...): `javascript:(function() {document.cookie='XDEBUG_TRIGGER='+'VSCODE'+';path=/;';document.location.reload();setTimeout(function() {document.cookie='XDEBUG_TRIGGER='+''+';expires=Mon, 05 Jul 2000 00:00:00 GMT;path=/;';}, 100);})()`
 2. Set breakpoint.
 3. Start Xdebug: `Shift+Alt+F9` or `Run and Debug` in Left sidebar → `Listen for Xdebug`
 4. Open WordPress page that you want to debug.
 5. Open bookmarked JavaScript.

### Why don't my Xdebug breakpoints work?
Do you get frustrated when your breakpoints don't work in Xdebug? First, calm down, before you waste your precious time.

 1. Install [browser extension](https://xdebug.org/docs/step_debug#browser-extensions), then enable on your site.
 2. Unfortunately, the breakpoint that you set will be never reached on your request or execute condition. Set new breakpoint on prior line or upper function calling.
 3. Do `` ping `php -r 'echo ini_get("xdebug.client_host");'` `` to check Xdebug client is reachable. 
 4. Finally, try to call `\xdebug_break();` on the breakpoint. If this method doesn't work then your Xdebug configuration is broken.

### Triggering Xdebug in Visual Studio Code integrated browser.
As of December 2026, there is no functionality to add values ​​to request headers.

Please insert [`xdebug_break()`](https://xdebug.org/docs/all_functions#xdebug_break) at the line where you wish to trigger a breakpoint.


## I can't access http://localhost or https://localhost.
Please check if another vscode or devcontainer is occupying the port 80/443.


## Configuration is not being reflected in CoreDNS.
Try to rebuild devcontainer.


## `wp db ...` commands failed.
Add option `--defaults` for avoid [wp db commands add `--no-defaults` option](https://github.com/wp-cli/db-command/blob/v2.1.4/src/DB_Command.php#L2083-L2104).

NOTE: This devcontainer adds `ssl-verify-server-cert=FALSE` into `/etc/mysql/conf.d/ignore-ssl.cnf`.


## [User Role Editor](https://wordpress.org/plugins/user-role-editor/) activation failure via wp-cli installation.
There are lacking caps:
 * ure_create_roles
 * ure_delete_roles
 * ure_create_capabilities
 * ure_delete_capabilities
 * ure_manage_options  # URE_KEY_CAPABILITY
 * ure_reset_roles

So, we need to activate it manually:
```sh
wp plugin install --activate user-role-editor
wp eval 'do_action("activate_user-role-editor/user-role-editor.php");'
```


# Links
 * https://wordpress.org/plugins/tags/debug/
 * https://wordpress.org/plugins/tags/development/
