
## How to Fix Your Ruby Version

1. Open the Terminal

2. Install [Homebrew](https://brew.sh) (if not already installed)
    
    ```sh
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
    ```

3. Install [rbenv](https://github.com/rbenv/rbenv/blob/master/README.md#using-package-managers) (or any other ruby version manager)

4. Once `rbenv` is installed you can simply install another Ruby version by running this:

    ```sh
    rbenv install 2.7.4 && rbenv global 2.7.4
    ```

## How to Setup SSH for GitHub

   > **Note** Check for any existing keys to reuse via `ls -al ~/.ssh`

1. Create a new SSH key

    ```sh
    ssh-keygen -t ecdsa -f ~/.ssh/${USER}-GitHub -C ${USER}@propertyfinder.ae
    ```

2. Add this key to the SSH agent

    ```sh
    ssh-add -K ~/.ssh/${USER}-GitHub
    ```

3. Add `github.com` to the known hosts

    ```sh
    ssh-keyscan -H github.com >> ~/.ssh/known_hosts
    ```

4. Add the following snippet to `~/.ssh/config`

    ```plain
    Host *
	    IdentitiesOnly yes
	    ForwardAgent yes
	    UseKeychain yes
	    AddKeysToAgent yes
	    IdentityFile ~/.ssh/marcel-GitHub
    ```

    > Do not forget to change `IdentityFile` accordingly! Run `echo $USER` to find out your username.

5. Put your public key into the pasteboard

    ```sh
    pbcopy < ~/.ssh/${USER}-GitHub.pub
    ```

6. Go to https://github.com/settings/keys

7. Hit `New SSH key`

8. Press `CMD` + `V` to paste your public key

9. Test your SSH connection via

    ```sh
    ssh -T git@github.com
    ```

    You should see something similar to this:

    ```sh
    Hi hoppsen! You've successfully authenticated, but GitHub does not provide shell access.
    ```