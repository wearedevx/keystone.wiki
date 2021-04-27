## Get remote moifications:
```
$ ks fetch
```

-> sync dossier .keystone

## Load keystone env, before start your program:
```
$ eval(ks source)
```

- create digest output by current system (load env vars, show warings)
- if missing files :
  - write file
- if existing files, but same:
  - do nothing
- if existing files, and different:
  - show warnings