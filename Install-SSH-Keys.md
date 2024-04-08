To make it easier to log into a remote system, we can install SSH keys.  In this example I will generate keys on a MacBook to login to a Raspberry Pi.  This will make it possible to connect to the raspberry pi without having to enter password each time we connect over SSH.

Generate public and private keys on the host system (example: MacBook)

```
ssh-keygen
```

Give the file a name. Name it something meaningful such as rasp_pi. \
example:
```
/Users/myaccount/.ssh/rasp_pi
```

When it asks for a **passphrase**, you can leave this **empty**.  (If you enter a passphrase, you will also need to enter this each time along with the key.)

Keys will now be generated with the name provided at the location entered earlier. \
example:
```
/Users/myaccount/.ssh/rasp_pi
/Users/myaccount/.ssh/rasp_pi.pub
```
