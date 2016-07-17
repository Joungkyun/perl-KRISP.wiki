## SYNOPSIS
```perl
use KRISP;

(string) KRISP::mask2prefix ((string) $mask);
```

***$mask***
> dotted network mask

## DESCRTIPTION
returns [CIDR](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing) value about given network mask.

## EXAMPLE
```perl
use KRISP;

my $mask = KRISP::netmask ('10.0.0.2', '10.0.0.4'); // 255.255.255.248
# NETWORK=10.0.0.0
# BROADCAST=10.0.0.7
# NETMASK=255.255.255.248
# PREFIX=29
my $cidr = KRISP::mask2prefix ($mask);
print $cidr . "\n"; // 29
```