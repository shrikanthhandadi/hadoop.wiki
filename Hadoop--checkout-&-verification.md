### Checkout

* Make sure hadoop is in your path
```
sh -c 'echo "#hadoop related entries\nPATH=/usr/local/hadoop/current/bin:\$PATH\n"' >> .bash_profile
source .bash_profile

```
* Start the fully or pseudo server depending on your preference. Not that you should have sudo access.

```
/usr/local/hadoop/bin/start-pseudo
or
/usr/local/hadoop/bin/start-fully

```

* Create the root 