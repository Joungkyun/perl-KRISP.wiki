## SYNOPSIS
```perl
use KRISP;

(string) KRISP::long2ip ((unsigned int) $longaddr);
```

***$longaddr***
> 32 bit positive integer about IPv4 address

## DESCRTIPTION
returns dotted ip address about 32 bit positive integer.

## EXAMPLE
```perl
use KRISP;

my $lip = 167772161;
print "$lip is " . KRISP::long2ip ($lip) . "\n";
```