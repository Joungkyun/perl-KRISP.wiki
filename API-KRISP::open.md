## SYNOPSIS

```perl
use KRISP;

(object) KRISP::open (database[, error])
```

***database***
> ***(optional)*** Specifies krisp database file path. If don’t given this value,
libkrisp is excutes by default value that set libkrisp compile times.

***error***
> ***(optional)*** Set this variable, if occures error on open method,
allocates error messages on this variable.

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