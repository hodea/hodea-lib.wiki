# Git HOWTO

## Configuration

### User name and e-mail

```
git config --global user.name "FIRST_NAME LAST_NAME"
git config --global user.email "MY_NAME@example.com"
```

### Credential helper

#### Linux

```
sudo apt-get install libsecret-1-0 libsecret-1-dev
cd /usr/share/doc/git/contrib/credential/libsecret
sudo make
git config --global credential.helper /usr/share/doc/git/contrib/credential/libsecret/git-credential-libsecret
```

#### Windows

```
git config --global credential.helper manager
```
### difftool

```
git config --global diff.tool kdiff3
git config --global difftool.prompt false
```


