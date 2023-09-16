## Pre-Lab

**Disable SSH connections for the Root user**

```FILE = /etc/ssh/sshd_config```

```LINE = PermitRootLogin = Yes```

## Two Factor Authentication (GoogleAuthenticator) (2FA)

Use the following resource to **configure 2FA** Google Auth on Web01 **for SSH connections**: 

https://www.digitalocean.com/community/tutorials/how-to-set-up-multi-factor-authentication-for-ssh-on-centos-7

## Commands Below:

```sudo yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm```

```sudo yum install google-authenticator```

```google-authenticator```

- Answer yes for all prompts.

Scan the QR code and follow directions

_**Add the following line to the following file**_

```FILE = /etc/pam.d/sshd```

```LINE = auth required pam_google_authenticator.so nullok```

**Change two lines** in the _/etc/ssh/sshd_config_ file. 

**Uncomment:** ```"ChallengeResponseAuthentication yes"``` 

**Comment:** ```"ChallengeResponseAuthentication no"```

**Restart SSH and 2FA** 

Attempt to **SSH to the machine that you just configured 2FA on**: Should be **successful and require an Auth token**

