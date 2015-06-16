### Aptitude / apt-get

How to prevent a package from being updated
```
sudo aptitude hold postgresql
sudo aptitude hold postgresql-contrib
```

How to release a package to be updated
```
sudo aptitude unhold postgresql
sudo aptitude unhold postgresql-contrib
```