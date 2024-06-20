[24-0619]
문자열 메소드
lower() = 소문자로 변경
upper() = 대문자로 변경
capitalize = 첫 글자만 대문자로
title() = 각 단어 첫 글자만 대문자로
swapcase() = 대소문자 상호 변환
split() = 문자열 분리
count() = 특정 단어의 수

[24-0620]
문자열 메소드
startswith() = ~ 로 시작하는지 (True & False)
endswith() = ~ 로 끝나는지 (True & False)
strip() = 앞뒤 불필요한 부분 제거
replace() = 단어 바꾸기
find() = 단어 위치 찾기
center() = 다른 문자들 사이 가운데

리스트 메소드
insert() = 원하는 위치에 값 추가
pop() = 원하는 위치(또는 마지막)의 값 삭제
clear() = 모든 값 삭제
sort() = 값 순서대로 정렬
reverse() = 순서 뒤집기
copy() = 리스트 복사
count() = 어떤 값이 몇 개 있는지
index() = 어떤 값이 어디에 있는지
extend() = 다른 리스트와 합치기

튜플 메소드
count() = 어떤 값이 몇 개 있는지
index() = 어떤 값이 어디에 있는지

세트 메소드(순서 X, 중복 X)
.intersection() = 교집합
.union() = 합집합
.difference() = 차집합
.add() = 값을 추가
.clear() 값을 모두 삭제
del 세트명 = 세트를 완전 삭제
.remove() = 값을 삭제
.copy() = 세트 복사
.discard() = 값 삭제(해당 값이 없어도 에러 발생X)
.isdisjoint() = 두 세트에 겹치는 값이 없는지 여부
.issubset() = 다른 세트의 부분집합인지 여부
.issuperset() = 다른 세트의 상위집합인지 여부
.updata() = 다른 세트의 값들을 더함

딕셔너리 (key와 value가 하나임 key = 중복 X)
.update() = 원하는 키와 몸무게를 수정하거나 추가 가능하다
.keys() = 어떤 key 들이 들어있는지 나온다
.values() = 어떤 값들이 들어있는지 나온다
.items() = 어떤 key:value 들이 들어있는지 나온다
.fromkeys() = 제공된 keys를 통해 새로운 딕셔너리 생성 및 반환
.popitem() = 마지막으로 추가된 데이터 삭제
.setdefault() = key에 해당하는 value 반환 / key 가 없다면 새로 만들고 default value 설정 및 반환

