## Importing Distribution Certificates

You'll need to get your iPhone Distribution certificate onto your build machine.  You can do this as follows.  The reason for using the command line security tools is that if you remote desktop to your iOS build machine, you will not be able to click on the security prompts that appear when you attempt to give access to specific apps.

```bash
security import <exported-certificate>.p12 -k /Users/xcodeuser/Library/Keychains/login.keychain -P <password>
```

Now delete the private key from the entry in Keychain (I don't know of a way to do that using the command line).  Then:

```bash
security import <exported-certificate>.p12 -k "/Users/<user>/Library/Keychains/login.keychain" -t priv -P <password> -T /usr/bin/codesign -T /Applications/Utilities/Keychain\ Access.app
```