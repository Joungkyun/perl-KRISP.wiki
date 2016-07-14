## SYNOPSIS

```perl
use KRISP;

(string) KRISP::version (void);
(string) KRISP::uversion (void);
```

## DESCRIPTION
***version*** method returns version of ***[libkrisp](https://github.com/Joungkyun/libkrisp)*** that linked. ***uversion*** method returns numeric version of ***[libkrisp](https://github.com/Joungkyun/libkrisp)*** that linked.

## EXAMPLE

```perl
use KRISP;

print KRISP::version ();
print KRISP::uversion ();
```