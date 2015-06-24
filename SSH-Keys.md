There are two main user accounts on a bedrock-ansible provisioned server: `root` and `web` (the default user for the `web_user` variable).

* `root` => `server.yml` playbook (used to initially provision server)
* `web` => `deploy.yml` (used to deploy sites)

## `root`

We assume that when you first create your server you've already added your SSH key to the `root` account. Digital Ocean will add this for you when you create a droplet if you use them.

If you don't want to use an SSH key, you can just run `ansible-playbook` with the `--ask-pass` option. But you'll need to do this every time you run the `server.yml` playbook.

## `web`

The `web_user` is defined in the list of `users` in `group_vars/all`: 
```yaml
web_user: web
⋮
users:
  - name: "{{ web_user }}"
    groups:
      - "{{ web_group }}"
    keys:
      - "{{ lookup('file', '~/.ssh/id_rsa.pub') }}"
      # - https://github.com/username.keys
```
Be sure the `web_user` is always included in the list of `users` and has `"{{ web_group }}"` as its first value for `groups` (needed for nginx and php configs). You may add more users to the list, and each user may have multiple values for `groups` and `keys`. The first value under `groups` will be the user's primary group. 

Use the `keys` list to specify public SSH keys to load on the server per user. You may list local paths to key files, but ideally you would list urls where the keys may be found. The default will attempt to load a local key from `~/.ssh/id_rsa.pub` for `web_user`.

The `deploy.yml` playbook connects to the remote server as `web_user`, so be sure that the `web_user` has been assigned the public SSH keys belonging to anyone who will be deploying. Here's an example of my public keys I have hosted on GitHub: https://github.com/swalkinshaw.keys

The example below adds the SSH keys of GitHub users `swalkinshaw` and `retlehs` to `~/.ssh/authorized_keys` for `web_user`. This enables `swalkinshaw` and `retlehs` to deploy.

```yaml
users:
  - name: "{{ web_user }}"
    groups:
      - "{{ web_group }}"
    keys:
      - https://github.com/swalkinshaw.keys
      - https://github.com/retlehs.keys
  - name: admin
    groups:
      - sudo
      - some_other_group
    keys:
      - https://github.com/swalkinshaw.keys
```
The example above also demonstrates the option of creating additional users. In this case, it creates the user named `admin`, who is primarily in the `sudo` group, but also in `some_other_group`. You can give this user a password (e.g., for `sudo` operations) by adding an entry to `sudoer_passwords` (see the [Security wiki](https://github.com/roots/bedrock-ansible/wiki/Security#configuration) for how to create these passwords). 

If needed, you may redefine the `users` in any given `group_vars` environment file, overriding the `users` list in `group_vars/all`.

Now that your SSH keys are added on the `web_user` account, SSH forwarding enables your server to connect to your private Git repositories without having to mess around with either auth tokens or generating private keys for the `web_user`. See https://developer.github.com/guides/using-ssh-agent-forwarding/ for more details how to make sure this is working correctly on your machine. OSX users should make note of the recommendation to import your SSH keys into Keychain by running
`/usr/bin/ssh-add -K yourkey`

## FAQ

**Q. How does `root` connect to the remote server (e.g., to run `server.yml` playbook)?**<br>
A. 'root' uses public SSH key you added when initially spinning up your DO droplet.

**Q. How does the `web` user connect to the remote server (e.g., to run `deploy.yml` playbook)?**<br>
A. 'web' user uses public SSH key that was added to the remote server for the `web` user.

**Q. Wait, how was a public SSH key added to the remote server for the 'web' user?**<br>
A. Any public SSH `keys` you list for `web_user` in the list of `users` will be loaded on the server for the `web` user.

**Q. How does my remote server make the connection to a private repo (GitHub or other) to clone/install?**<br>
A. The `keys` in `users` actually don't have anything to do with this because they are used to connect to your server as `web`. They are not used to connect to your private repo. Rather, you should have [SSH Forwarding](https://developer.github.com/guides/using-ssh-agent-forwarding/) set up, which allows the remote server to use your local machine's credentials to connect to the private repo. It forwards your local machine's SSH credentials through the remote server to your remote private repo.