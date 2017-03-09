## Silverlight not installed

Netflix-browser requires pipelight and silverlight.

1. Locate pipelight (or pipelight-plugin) for your distro and install it.
  * Ubuntu: PPA https://launchpad.net/~pipelight/+archive/ubuntu/stable
  * Arch: AUR https://aur.archlinux.org/packages/pipelight/
2. Run (as root):
  
  ```
  # pipelight-plugin --update
  # pipelight-plugin --enable silverlight5.1
  # pipelight-plugin --create-mozilla-plugins
  ```

3. Open netflix-browser, wait for wine dialog to finish, and close netflix-browser.

4. Silverlight should work now on netflix-browser (and any other browser supporting NPAPI <sup>[1](npapi-support)</sup>)

## DRM Errors

Sometimes, silverlight generates a corrupt **mspr.hds** file. 

1. Ensure netflix-browser is not running.
2. Locate your pipelight wine prefix, usually at ~/.wine-pipelight (~ is your home directory).
3. Locate and remove **mspr.hds** files. (TODO)