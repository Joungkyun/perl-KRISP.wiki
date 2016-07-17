## SYNOPSIS
```perl
use KRISP;

(void) KRISP::set_time_interval ((object) $handle, (int) $sec);
```

***$handle***
> Return value of ***[[KRISP::open|API-KRISP::open]]*** method.

***$sec***
> Peroid of database modified time check. If you set 0, ***libkrisp*** don’t check changes of database.

## DESCRIPTION
From ***[libkrisp](https://github.com/Joungkyun/libkrisp)*** 3.1.0, ***[libkrisp](https://github.com/Joungkyun/libkrisp)*** is periodically to detect database changes. If ***[libkrisp](https://github.com/Joungkyun/libkrisp)*** detects database changes, internally to close database and will open database again.

***[libkrisp](https://github.com/Joungkyun/libkrisp)*** checks change of database per 3600 seconds. This method is enabled to change check-peroid of database.

## EXAMPLE
```perl
use KRISP;

$kr = new KRISP;
$db = $kr->open (undef, $error);
$kr->set_time_interval ($db, 5);
$kr->close ($db);
```

