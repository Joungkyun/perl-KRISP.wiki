## SYNOPSIS
```perl
use KRISP;

(hashref) KRISP::search ((object) $handle, (string) $host[, (string) &$error])
```

***$handle***
> Return value of ***[[KRISP::open|API-KRISP::open]]*** method.

***$host***
> Searching host or IP address

***$error*** (optional)
> Set this variable, if occurs error on open method, allocates error messages on this variable.

## DESCRIPTION
Returns network information about given host that includes network information, country information and ISP information.

Basically, this method search at ***krisp*** table. If you want to search at other table, you can use ***[[KRISP::search_ex|API-KRISP::search_ex]]*** method.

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

my $info = $kr->search ($db, 'naver.com');
print Dumper ($info);

$kr->close ($db);
```