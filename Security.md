#  A chain is only as strong as it's weakest link is a metaphor

Since PRemoteM is designed snappy and fast for work, it is not easy to make it balance between convenience and safety. Considering that our users are probably IT industry personnel with more or less of security awareness, we decided to pay more attention to convenience, leaving security to the system, security software, and good user habits to protect. Therefore, we will only provide the most basic information security, and will not provide functions such as activation lock.

## Why PRemoteM don't need a activation password

Since this program is a resident background app that starts a session through the launcher (Alt + M). If you have to enter a password every time you turn on the launcher, the experience will be greatly reduced. Or if the password is only required when the program is started, then the security cannot actually be properly guaranteed. Taking these into account, we believe that it is bette for security guaranteed by the system, security software, and good user habits in long-term solution. As long as the user realizes that he should lock the system when he/she leaves the computer, PRemoteM does not have to put add any activation protect.And if the user does not have such security awareness, then even if we adds the activation password, the information may still be leaked through other ways.

## What we provide

Therefore we only provide the RSA encryption for database (account, password, etc.), and it is recommended to enable hard disk encryption (like [Bitlocker](https://docs.microsoft.com/en-us/windows/security/information-protection/)etc.). This is to ensure that when the PRemoteM database is leaked or even the computer hard disk is cracked physically, the theft will still get notthings.

### Note
**That the encryption function is disabled by default, you need to manually create your own RSA key in the settings to enable the encryption function.**

A more recommended approach is to keep the database and key in a encrypted USB flash drive, and insert that USB flash drive before opening the software.

## Summary

- Lock Windows when you left your computer.
- (Recommanded) Using BitLocker in Windows 10 to keep hard drive safe.
- (Recommanded) Using RSA private key for password protection.
- Take care of your RSA private key.

## Append: How to enable RSA encryption

1. In <kbd>Setting</kbd> -> <kbd>Data & Security</kbd> page
2. click <kbd>Encrypt</kbd> button and select a proper place to store your **Key File**.

<p align="center">
    <img src="https://github.com/VShawn/PRemoteM/raw/Doc/DocPic/Encryption.jpg" width="300"/>
</p>