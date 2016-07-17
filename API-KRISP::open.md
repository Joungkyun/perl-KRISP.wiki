## SYNOPSIS

```perl
use KRISP;

(object) KRISP::open ([(string) $database[, (string) &$error]])
```

***$database***
> Specifies krisp database file path. If you give empty value or ***undef***,
[libkrisp](https://github.com/Joungkyun/libkrisp) is executes by default value that set [libkrisp](https://github.com/Joungkyun/libkrisp) compile times.

***$error*** (optional)
> Set this variable, if occurs error on open method, allocates error messages on this variable.

## DESCRIPTION

Open the krisp database and return database handle.

## EXAMPLE

```perl
user KRISP;

my $kr = new KRISP;
my $db = $kr->open (undef, $err);
if ( ! defined $db ) {
    printf "Error: %s\n", $err;
    exit (1);
}
```