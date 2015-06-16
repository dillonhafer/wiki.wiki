# **Different windows commands**

### **To hide your computer from being browsed in Network Neighborhood**

open a command prompt by clicking on  Start \ Run… and typing the following:

```
net config server /HIDDEN:YES
```

If the command was executed successfully, you should see "The command completed successfully." or you 
can verify with the following command :
```
net config server
```
and check that the  "Server hidden" status is Yes: