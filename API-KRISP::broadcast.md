## SYNOPSIS
```perl
use KRISP;

(string) KRISP::broadcast ((string) $ipv4, (string) $mask);
```

***$ipv4***
> dotted IPv4 address

***$mask***
> dotted network mask

## DESCRTIPTION
returns dotted broadcast address about given IPv4 address and network mask.

## EXAMPLE
```perl
use KRISP;

my $mask = KRISP::netmask ('10.0.0.2', '10.0.0.4'); // 255.255.255.248
# NETWORK=10.0.0.0
# BROADCAST=10.0.0.7
# NETMASK=255.255.255.248
# PREFIX=29
my $bcast = KRISP::broadcast ('10.0.0.2', $mask);
print $bcast . "\n"; # print 10.0.0.7
```