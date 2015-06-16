## Use ab (Apache Bench)

```
ab -c 2 \
   -n 200 \
   -k \
   -H 'Cookie: copy and paste authenticated cookie values here' \
   https://www.boondockwalker.com
```