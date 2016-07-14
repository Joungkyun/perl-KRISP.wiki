## 이름
***KRISP::set_time_interval*** - database 파일의 ***mtime*** 검사 주기 설정

## 사용법
```perl
user KRISP;

(void) KRISP::set_time_interval (handle, sec);
```

## 설명
***[libkrisp](https://github.com/Joungkyun/libkrisp)***는 database 파일이 변경 되었을 경우, database 파일을 재오픈 하는 기능이 있습니다. ***KRISP::set_time_interval*** api를 이용하여, ***mtime*** 검사 주기를 설정 할 수 있으며, 무한 루프를 돌거나 또는 데몬에서 사용할 경우, database 변경 시 재시작을 하지 않아도 됩니다.

기본값은 ***0***으로, database 변경을 검사하지 않습니다.

## 사용법
```perl
use KRISP;

$kr = new KRISP;
$db = $kr->open (undef, $error);
$kr->set_time_interval ($db, 5);
$kr->close ($db);
```

