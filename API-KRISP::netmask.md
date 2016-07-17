## SYNOPSIS
```perl
use KRISP;

(string) KRISP::netmask ((string) $start, (string) $end);
```

***$start***
> first address of given range

***$end***
> last address of given range

## DESCRTIPTION
returns minimum network mask include ***start IP*** and ***end IP***.

## EXAMPLE
```perl
use KRISP;

my $mask = KRISP::netmask ('10.0.0.2', '10.0.0.4');
# NETWORK=10.0.0.0
# BROADCAST=10.0.0.7
# NETMASK=255.255.255.248
# PREFIX=29
print $mask . "\n";
```