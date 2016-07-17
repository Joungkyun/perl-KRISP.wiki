## SYNOPSIS
```perl
use KRISP;

(unsigned int) KRISP::ip2long ((string) $ipaddr);
```

***$ipaddr***
> IPv4 address

## DESCRTIPTION
returns 32 bit positive integer about given IPv4 address.

## EXAMPLE
```perl
use KRISP;

my $ip = '10.0.0.1';

if ( KRISP::ip2long ($ip) == 167772161 )
    print "Long value is 167772161\n";
else
    printf "Something wrong\n";
```