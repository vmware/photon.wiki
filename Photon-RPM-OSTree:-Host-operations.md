### 4.1 Upgrade
To check if there are any updates available, one would execute:
```
root@photon-host-def [ ~ ]# rpm-ostree upgrade
Updating from: photon:photon/tp2/x86_64/minimal


No upgrade available.
```  
It's good idea to check periodically for updates. Let's assume that Photon OS has a release version 1 for this branch that contains new packages:   
To check if there are any new updates without actually applying them, we will pass the --check-diff flag, that would list the different packages as added, modified or deleted:
```

```
We like what we see and now let's upgrade. This command will apply the commit and deploy a new bootable filetree.
```

```   
Now let's reboot. Grub will list the new filetree as the first (default), bootable image.  


Once booted, this will be obvious. The star marks the default bootable image.
```

``` 

A repeated upgrade will delete the older image and bring a new one, that will become the new default image.

### 4.2 Rollback
If we want to go back to the previous image, we can rollback. The order of the images will be changed, so the old filetree is now the default bootable image. 
In fact, I can repeat the rollback operation as many times as I want. On each execution, it's going to change the order. It will not delete any image. 
However, an upgrade will keep the current default image and will eliminate the other image, whichever that is. So if Photon installation rolled back to an older build, an upgrade will keep that, eliminate the newer version and will replace it with an even newer version. 

### 4.3 Deleting a deployed filetree
It is possible however to delete a deployed tree. The only supported index is 1. You cannot delete the default bootable filetree, so passing 0 will result in an error.
```

```

### 4.4 File installation query    
### 4.5 Package installation query    
### 4.6 Switching to a different repo 

[[Back to main page|Photon-RPM-OSTree:-a-simple-guide]] | [[Previous page|Photon-RPM-OStree:-Concepts-in-action]] | [[ Next page >|Photon-RPM-OSTree:-Installing-a-host-against-default-server-repo]]