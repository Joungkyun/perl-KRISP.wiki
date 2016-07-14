## 이름

***KRISP::open*** - krisp database handle을 생성

## 사용법

```perl
use KRISP;

(object) KRISP::open (database, error)
```

## 설명

krisp database handle을 생성 합니다.

첫번째 인자는 krisp database file을 지정 합니다. 값을 ***undef***로 지정할 경우, ***[libkrisp](https://github.com/Joungkyun/libkrisp)***의 기본 database file을 사용 합니다.

두번째 인자는 database 실패 시의 에러 메시지가 저장이 됩니다.

## 예제

```perl
user KRISP;

my $kr = new KRISP;
my $db = $kr->open (undef, $err);
if ( ! defined $db ) {
    printf "Error: %s\n", $err;
    exit (1);
}
```