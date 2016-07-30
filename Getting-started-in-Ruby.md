## Install RVM

First, install RVM in your home directory

```
gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
\curl -sSL https://get.rvm.io | bash -s stable
```

Once installed, you'll need to refresh your environment vars:

```
source ~/.rvm/scripts/rvm
```

You can also do this by reconnecting your SSH connection.

After which, install a ruby binary:

```
rvm install ruby-2.2.4
rvm use ruby-2.2.4 --default
```

Then, install bundler, since you are almost always going to need it:

```
gem install bundler
```

## SSH keys

You might want to create a new SSH key if you plan on cloning repos via Git.

NOTE: I do not recommend uploading your own private key here, since it might be read by other users in the machine. Then, it won't be private anymore. :(

NOTE2: If you have just created an SSH key to access this server, this is a separate set of keys, that you will only use from within this server. It will be removed together when we destroy the server.

To do that, do the following below. Note, if prompted for where to store file and passphrase, just skip them and hit 'Enter'.

```
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

Now that you have an SSH key, you can now do git cloning. If cloning a private repo, you can provide the newly generated public key, by doing the following:

```
less ~/.ssh/id_rsa.pub
```
