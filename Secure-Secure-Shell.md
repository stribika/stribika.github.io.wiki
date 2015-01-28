This is the wiki page for my [Secure Secure Shell](https://stribika.github.io/2015/01/04/secure-secure-shell.html) post.

If you know how to configure old OpenSSH versions, different SSH implementations running on various OSes (Linux distros, BSDs other Unix variants, Windows, etc), then please describe them here.
The same goes for host specific configuration of popular SSH services.
I cannot include every single special case in the main document but I think it is important to have them somewhere.
My private environment consists exclusively of up to date OpenSSH versions running on Linux, with a few Dropbear servers for embedded stuff.
I don't have the resources to test anything else.

# SSH implementations

## AbsoluteTelnet extension

[AbsoluteTelnet](https://www.celestialsoftware.net/absolutetelnet-telnet-ssh-and-sftp-client.html) requires a DH-SHA1 Key Exchange, an AES128-CBC cipher, and HMAC-SHA1 MAC's.  Sad face.  I needed to add the following to my sshd_config:

    # Only allow secure key exchanges.  AbsoluteTelnet requires dhg14-sha1; remove when possible
    KexAlgorithms curve25519-sha256@libssh.org,diffie-hellman-group-exchange-sha256,diffie-hellman-group14-sha1
    
    # Only allow secure ciphers.  AbsoluteTelnet requires aes128-cbc; remove when possible
    Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com,aes128-gcm@openssh.com,aes256-ctr,aes192-ctr,aes128-ctr,aes128-cbc
    
    # Only allow Encrypt-then-MAC Message Authentication Codes.  AbsoluteTelnet requires HMAC-SHA1; remove when possible
    MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com,hmac-ripemd160-etm@openssh.com,umac-128-etm@openssh.com,hmac-sha2-512,hmac-sha2-256,hmac-ripemd160,umac-128@openssh.com,hmac-sha1

-- [Rhyven](https://github.com/rhyven)

## Chrome ssh extension

The [Chrome SSH extension](https://chrome.google.com/webstore/detail/secure-shell/pnhechapfaindjhompbnflcldabbghjo) on ChromeBook works with sshd as configured according to the article.

Specifically, `sshd_config` contains:

```
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com,aes128-gcm@openssh.com,aes256-ctr,aes192-ctr,aes128-ctr
MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com,hmac-ripemd160-etm@openssh.com,umac-128-etm@openssh.com,hmac-sha2-512,hmac-sha2-256,hmac-ripemd160,umac-128@openssh.com
KexAlgorithms curve25519-sha256@libssh.org,diffie-hellman-group-exchange-sha256
HostKey /media/state/etc/ssh/ssh_host_rsa_key
HostKey /media/state/etc/ssh/ssh_host_ed25519_key
```

For the server, I use a [hardened ssh jump host docker container](https://github.com/jumanjihouse/wormhole) configured with an [sshd_config](https://github.com/jumanjihouse/wormhole/blob/master/wormhole/sshd_config) and the settings shown above.

For the client, I use a ChromeBook with the [Chrome SSH extension](https://chrome.google.com/webstore/detail/secure-shell/pnhechapfaindjhompbnflcldabbghjo).

You can test yourself using the repo at https://github.com/jumanjihouse/wormhole.

# Services using SSH

## Heroku

Heroku needs HMAC-SHA1 and 1024 bit DH. Use at your own risk.

```
Host heroku.com
  KexAlgorithms curve25519-sha256@libssh.org,diffie-hellman-group-exchange-sha256,diffie-hellman-group14-sha1,ecdh-sha2-nistp521,ecdh-sha2-nistp384,ecdh-sha2-nistp256,diffie-hellman-group1-sha1
  MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com,hmac-ripemd160-etm@openssh.com,umac-128-etm@openssh.com,hmac-sha2-512,hmac-sha2-256,hmac-ripemd160,umac-128@openssh.com,hmac-sha1
```