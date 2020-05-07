instructions tirées de [ce site](https://docs.gitlab.com/ee/gitlab-basics/start-using-git.html)

# Install Git

Open a command shell and run the following command to check if Git is already installed in your computer:

```
git --version
```

If you have Git installed, the output will be:

```
git version X.Y.Z
```

If your computer doesn’t recognize git as a command, you’ll need to [install Git](https://docs.gitlab.com/ee/topics/git/how_to_install_git/index.html). After that, run git --version again to verify whether it was correctly installed.

# Configure Git

To start using Git from your computer, you’ll need to enter your credentials (user name and email) to identify you as the author of your work. The user name and email should match the ones you’re using on GitLab.

In your shell, add your user name:

```
git config --global user.name "your_username"
```

And your email address:

```
git config --global user.email "your_email_address@example.com"
```

To check the configuration, run:

```
git config --global --list
```

The --global option tells Git to always use this information for anything you do on your system. If you omit --global or use --local, the configuration will be applied only to the current repository.