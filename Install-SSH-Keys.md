To make it easier to log into a remote system, we can install SSH keys.  In this example I will generate keys on a MacBook to login to a Raspberry Pi.  This will make it possible to connect to the raspberry pi without having to enter password each time we connect over SSH.

Generate public and private keys on the host system (example: MacBook)

```
ssh-keygen
```

Give the file a name. Name it something meaningful such as rasp_pi. 

_example_:
```
/Users/myaccount/.ssh/rasp_pi
```

When it asks for a **passphrase**, you can leave this **empty**.  (If you enter a passphrase, you will also need to enter this each time along with the key.)

Keys will now be generated with the name provided at the location entered earlier. 

_example_:
```
/Users/myaccount/.ssh/rasp_pi
/Users/myaccount/.ssh/rasp_pi.pub
```

Install the public key onto the Raspberry Pi.  (Point to the public key and set the login credentials for the raspberry pi we are installing the key onto):
```
ssh-copy-id -i /Users/myaccount/.ssh/rasp_pi.pub pi@rasp_pi.local
```

You can now log into the pi with the key instead of a password.  (Point to the private key, and use the user credentials for the raspberry pi):
```
ssh -i /Users/myaccount/.ssh/rasp_pi pi@rasp_pi.local
```

Finally, we can configure our host system (MacBook) so we no longer need to specify the keyhole each time we connect:
```
nano /Users/myaccount/.ssh/config
```

Append the **IdentityFile** path to the file or add it it it does not exist: 

_example_:
```
Host rasp_pi.local
  HostName rasp_pi.local
  User pi
  IdentityFile /Users/myaccount/.ssh/rasp_pi
```

Now you can login without entering password or key path: 

_example_:
```
ssh pi@rasp_pi.local
```

