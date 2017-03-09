## Silverlight not installed

Netflix-browser requires pipelight and silverlight.

1. Locate **pipelight** (or **pipelight-plugin**) for your distro and install it.

  * Ubuntu: PPA https://launchpad.net/~pipelight/+archive/ubuntu/stable
  * Arch: AUR https://aur.archlinux.org/packages/pipelight/

2. Run (as root):
  
  ```
  # pipelight-plugin --update
  # pipelight-plugin --enable silverlight5.1
  # pipelight-plugin --create-mozilla-plugins
  ```

3. Open **netflix-browser**, wait for all wine dialogs to finish, and close **netflix-browser**.

4. Silverlight should work now on **netflix-browser** (and any other browser [supporting NPAPI](NPAPI))

## DRM Errors

Sometimes, silverlight generates a corrupt **mspr.hds** file. 

1. Ensure **netflix-browser** is not running.

2. Locate your pipelight wine prefix, usually at **~/.wine-pipelight** (**~** means your home directory).

3. Locate and remove **mspr.hds** files (as non-root user):

   ```
   $ find ~/.wine-pipelight/drive_c -iname 'mspr.hds' -delete
   ```