## SYNOPSIS

```perl
use KRISP;

(string) KRISP::mod_version (void);
(string) KRISP::mod_uversion (void);
```

## DESCRIPTION
***mod_version*** method returns version of this modules. ***mod_uversion*** method returns numeric version of this modules.

## EXAMPLE

```perl
use KRISP;

print KRISP::mod_version ();
print KRISP::mod_uversion ();
```