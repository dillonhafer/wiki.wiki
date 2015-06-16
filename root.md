**This works for any flavor of *nix**

Steps 2-3 pertain to OSX specifically because default doesn't mount / as writable.

Once you have write access to the drive (on any platform) run step 4:

1. Enter single-user mode. (OSX CMD+s at startup, ubuntu is usually SHIFT)

2. ```fsck -y```

3. ```mount -uw /```

4. ```visudo```

Now just give your user the proper permissions.