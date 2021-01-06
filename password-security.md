#  A chain is only as strong as it's weakest link is a metaphor

Since PRemoteM is designed snappy and fast for work, it is not easy to make it balance between convenience and safety. PRemoteM choose the **convenience**, and safety is pinned on Windows 10 OS and good user habits

## Why PRemoteM don't need a password protection

I did have considered about password protection, but PRemoteM is an alway-background application. Therefore, if the password is only required when the program is started, the safty will decrease.Then if we required password every time you open the interface/launcher, the convenience will decreases.

Taking these considerations, we believe it will be better that security is guarded by Windows and good using habit. Our user will make sure Windows is locked when he/she left his/her device. In terms of password protection, PRemoteM provides an RSA private key to encrypt the stored password. So if the database is leaked, your password will be safe after encryption. 

It is recommended to enable Windows Bitlocker to prevent the hard disk from being physically cracked. And if you need a higher security level our RSA private key can be stored in a secure portable USB flash drive, you need to insert this USB drive everytime before using PRemoteM.

## Recommand

- Always using BitLocker in Windows 10.
- Lock Windows when you left your computer.
- Using RSA private key for password protection.
- Take care of your RSA private key.

## How to use RSA private key

By encrypting data, no one can get your remote password by open database directly.

1. In <kbd>Setting</kbd> -> <kbd>Data & Security</kbd> page
2. click <kbd>Encrypt</kbd> button and select a proper place to store your **Key File**.

<p align="center">
    <img src="https://github.com/VShawn/PRemoteM/raw/Doc/DocPic/Encryption.jpg" width="300"/>
</p>