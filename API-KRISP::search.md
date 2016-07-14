## 이름
***KRISP::search*** - ***krisp*** database에서 IP에 대한 정보를 검색하여 반환

## 사용법
```perl
user PERL

(hashref) KRISP::search (handle, host)
```

## 설명
주어진 ip 또는 호스트 이름에 대한 정보를 검색 합니다. ***KRISP::search*** API는 기본적으로,
database의 krisp table을 검색 합니다.

krisp table 외에 다른 table을 생성하여 관리하기 위해서는 ***[[KRISP::search_ex|API-KRISP::search_ex]]***를 사용할 수 있습니다.

## 예제
```perl
use KRISP;
use Data::Dumper;

my $kr = new KRISP;
my $db = $kr->open (undef, $error);

if ( ! defined $db ) {
    printf "ERROR: %s\n", $error;
    exit (1);
}

my $info = $kr->search ($db, 'naver.com');
print Dumper ($info);

$kr->close ($db);
```