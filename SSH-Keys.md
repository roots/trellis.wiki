There are two main user accounts on a bedrock-ansible provisioned server: `root` and `web` (the default user for the `web_user` variable).

* `root` => `server.yml` playbook (used to initially provision server)
* `web` => `deploy.yml` (used to deploy sites)

## `root`

We assume that when you first create your server you've already added your SSH key to the `root` account. Digital Ocean will add this for you when you create a droplet if you use them.

If you don't want to use an SSH key, you can just run `ansible-playbook` with the `--ask-pass` option. But you'll need to do this every time you run the `server.yml` playbook.

## `web`

Unlike the root user, you can't use `--ask-pass` option here by default. We don't provide a way of setting the `web_user` password. That means you need to add the SSH keys of anyone who will be deploying to the `web_user`.

We provide one default method of doing this: the `github-ssh-keys` role. This will take **public** keys from a GitHub user and add them to user accounts on the server.

Here's an example of my GitHub keys: https://github.com/swalkinshaw.keys

For example, to allow all the SSH keys of GitHub users `swalkinshaw` and `retlehs` to be able to deploy, add the following to `group_vars/all`:

```yaml
github_ssh_keys:
  - username: swalkinshaw
    authorized:
      - "{{ web_user }}"
  - username: retlehs
    authorized:
      - "{{ web_user }}"
      - another_user
```

`authorized` is an array so you could add those keys to other user accounts as well.

You can customize the SSH keys per environment by adding them to a specific `group_vars` environment file.

Now that your SSH keys are added on the `web_user` account, SSH forwarding enables your server to connect to your private Git repositories without having to mess around with either auth tokens or generating private keys for the `web_user`. See https://developer.github.com/guides/using-ssh-agent-forwarding/ for more details how to make sure this is working correctly on your machine.

## FAQ

**Q. How does `root` connect to remote (e.g., to run `server.yml` playbook)?**
A. 'root' uses pub key you added when initially spinning up DO droplet

**Q. How does `web` user connect to remote (e.g., to run `deploy.yml` playbook)?**
A. 'web' user uses pub key added to remote for `web` user.

**Q. Wait, how was a pub key added to remote for 'web' user?**
A. If you defined the `github_ssh_key`s dictionary, the `server.yml` playbook used that info to retrieve the public key from GitHub and load it on your remote for `web` to use.

**Q. Why not just have bedrock-ansible copy up my pub key instead going to GitHub to get it?**
A. It's a mere convenience, but also, what if you want to add a pub key for 'randomguy' user so he can deploy too, but you don't have that key on your local machine? Just add randomguy's GitHub username to the `github_ssh_keys` list and bedrock-ansible will get it for you (courtesy of the exceptionally intelligent @austinpray here).

**Q. Err... but if I don't have my pub key on GitHub and don't want to add it... how do I get a pub key on remote server for `web` user to use?**
A. Manually load up your pub key on the remote for `web` user (e.g., after running `server.yml`. Lots of searchable info out there on how.

**Q. How does my remote server make the connection to a private repo (GitHub or other) to clone/install?**
A. `github_ssh_keys` actually doesn't have anything to do with this. You should have SSH Forwarding set up, which allows the remote server to use your local machine's credentials to connect to the private repo.

**Q. So, what's with the name `github_ssh_keys` again?**
A. It's not that you use these keys to connect to a GitHub repo (`deploy.yml` will use ssh forwarding to connect to private repo). Rather, bedrock-ansible will conveniently fetch any pub ssh keys from GitHub that you specify, then load them on the server for users to use (like for `web` user).