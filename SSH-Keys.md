There's two main user accounts on a bedrock-ansible provisioned server: `root` and `web` (the default user for the `web_user` variable).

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
```

`authorized` is an array so you could add those keys to other user accounts as well:

```yaml
github_ssh_keys:
  - username: my_github_username
    authorized:
      - "{{ web_user }}"
      - another_user
```

You can customize the SSH keys per environment by adding them to a specific `group_vars` environment file.

