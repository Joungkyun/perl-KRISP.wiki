## SYNOPSIS
```perl
use KRISP;

(hashref) KRISP::search_ex (
    (object) $handle,
    (string) $host,
    (string) $table[, (string) &$error]
)
```

***$handle***
> Return value of ***[[KRISP::open|API-KRISP::open]]*** method.

***$host***
> Searching host or IP address

***$table***
> Searching table on krisp database

***$error*** (optional)
> Set this variable, if occurs error on open method, allocates error messages on this variable.

## DESCRIPTION
If you want to search your table that makes by you in krisp database, you can use this method.

Search on given table and returns network information about given host that includes network information, country information and ISP information.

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

my $info = $kr->search_ex ($db, 'naver.com', 'my_table');
print Dumper ($info);

$kr->close ($db);
```