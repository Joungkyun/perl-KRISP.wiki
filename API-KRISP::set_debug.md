## SYNOPSIS
```perl
user KRISP;

(void) KRISP::set_debug (handle, bool);
```

***handle***
> Return value of [[KRISP::open|API-KRISP::open]] method.

***bool***
>Default value is KRISP::true (1). Set KRISP::true or 1, search method is printed
debug messages to standard out. If you want to no debug messages, set KRISP::false or 0.
>
>If this method has not been called, Default value will be meaningless.

## DESCRIPTION
Print libkrisp debug messages to standard out.

## USAGE
```perl
use KRISP;

$kr = new KRISP;
$db = $kr->open (undef, $error);
$kr->set_debug ($db, $kr->true);
$kr->close ($db);
```

