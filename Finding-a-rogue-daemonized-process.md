## Finding a rogue(daemonized) process

1. Find the process by name
```
ps -ef | grep *somename*
```

2. To create a manageable way of keeping track of daemons:
```
screen -L -dmS thin start -e production -p 3635
```