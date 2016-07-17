## SYNOPSIS
```perl
use KRISP;

(string) KRISP::prefix2mask ((int) $cidr);
```

***$cidr***
> Classless Inter-Domain Routing value ([CIDR](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing))

## DESCRTIPTION
returns dotted network mask about given [CIDR](https://en.wikipedia.org/wiki/Classless_Inter-Domain_Routing)

## EXAMPLE
```perl
use KRISP;

my $mask = KRISP::netmask ('10.0.0.2', '10.0.0.4'); // 255.255.255.248
# NETWORK=10.0.0.0
# BROADCAST=10.0.0.7
# NETMASK=255.255.255.248
# PREFIX=29
my $cidr = KRISP::mask2prefix ($mask);
my $rmask = KRISP::prefix2mask ($cidr);

if ( $mask == $rmask )
    print "Yes\n";
else
    print "No\n";
```