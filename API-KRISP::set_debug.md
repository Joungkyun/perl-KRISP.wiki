## SYNOPSIS
```perl
user KRISP;

(void) KRISP::set_debug ((object) $handle[, (bool) $bool]);
```

***$handle***
> Return value of ***[[KRISP::open|API-KRISP::open]]*** method.

***$bool***
>Default value is KRISP::true (1). Set KRISP::true or 1, search method is printed debug messages to standard out. If you want to no debug messages, set KRISP::false or 0.
>
>If this method has not been called, Default value will be meaningless.

## DESCRIPTION
Print libkrisp debug messages to standard out.

## EXAMPLE
```perl
use KRISP;
use Data::Dumper;

my $kr = new KRISP;
my $db = $kr->open (undef, $error);

if ( ! defined $db ) {
    printf "ERROR: %s\n", $error;
    exit (1);
}

$kr->set_debug ($db, $kr->true);

my $info = $kr->search ($db, 'naver.com');
print Dumper ($info);

$kr->close ($db);
```

