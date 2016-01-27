## Importing Distribution Certificates

You'll need to get your iPhone Distribution certificate onto your build machine.  You can do this as follows:

```bash
security import <exported-certificate>.p12 -k /Users/<user>/Library/Keychains/login.keychain -t priv -P <password> -T /usr/bin/codesign -T /Applications/Utilities/Keychain\ Access.app
```

Note that you are importing the certificate and the private key and setting the allowed apps on the private key.

The reason for using the command line security tools is that if you remote desktop to your iOS build machine, you will not be able to click on the security prompts that appear when you attempt to give access to specific apps.