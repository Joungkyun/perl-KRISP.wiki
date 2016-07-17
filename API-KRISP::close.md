## SYNOPSIS

```perl
use KRISP;

(void) KRISP::close ((object) $handle)
```

***$handle***
> Return value of ***[[KRISP::open|API-KRISP::open]]*** method.

## DESCRIPTION

Close the krisp database handle.

## EXAMPLE

```perl
user KRISP;

my $kr = new KRISP;
my $db = $kr->open (undef, $err);
if ( ! defined $db ) {
    printf "Error: %s\n", $err;
    exit (1);
}
$kr->close ($db);
```