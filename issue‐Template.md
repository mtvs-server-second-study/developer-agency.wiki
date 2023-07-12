# Entity
##Description
Entity 를 개발하였을 경우 사용하는 이슈 템플릿입니다.

---

## 필드 정의
해당 엔티티의 필드를 모두 정의합니다.  
예시)

| 정의  | 타입  |이름 |
|-----|-----|--------|
| 시퀀스 | int | sequence |

---

## 주요 사용할 클래스
해당 엔티티를 주로 사용할 클래스를 입력합니다.   
예시)
 - ``ItemDB``
 - ``ItemRepository``

---

## TODO

---
- [ ]  할일 목록을 작성한다.
- [ ]  할일 목록을 작성한다.
- [ ]  할일 목록을 작성한다.

---

## ETC
* 기타사항을 작성한다.
* 기타사항을 작성한다.
* 기타사항을 작성한다.

# HTML
## Description
HTML 을 개발하였을 경우 사용하는 이슈 템플릿입니다.

---

## TODO

---
- [ ]  할일 목록을 작성한다.
- [ ]  할일 목록을 작성한다.
- [ ]  할일 목록을 작성한다.

---

## ETC
* 기타사항을 작성한다.
* 기타사항을 작성한다.
* 기타사항을 작성한다.

---

* 변경된 이미지를 넣어주세요.

# Repository
## Description
Repository 를 개발하였을 경우 사용하는 이슈 템플릿입니다.

---

## 주요 메서드
해당 클래스의 주요 메서드를 입력합니다.
예시)
- ``findAllItems()`` (모든 아이템을 조회하는 메서드)
- ``searchItemBySequence`` (item `sequence` 를 매개변수로 받아 아이템 1개를 조회하는 메서드)
- ``etItemTier`` (item `sequence` 를 매개변수로 받아 해당 아이템의 티어를 반환하는 메서드)
---

## TODO
- [ ]  할일 목록을 작성한다.
- [ ]  할일 목록을 작성한다.
- [ ]  할일 목록을 작성한다.

---

## ETC

---
* 기타사항을 작성한다.
* 기타사항을 작성한다.
* 기타사항을 작성한다.

# Service
## Description
Service 를 개발하였을 경우 사용하는 이슈 템플릿입니다.   
### 아래 항목 중 해당하는 Service의 패키지를 선택해주세요.
- [ ] Application
- [ ] Domain
---
## 주요 서비스 로직
위 Service 종류 중 Application 일 경우 주요 서비스 로직을 작성해주세요.  
(추후 업데이트 예정)
## 주요 비즈니스 로직
위 Service 종류 중 Domain 일 경우 주요 서비스 로직을 작성해주세요.

예시)

1. 아이템 강화 로직
2. 현재 강화 상태 체크 로직

---

## 주요 메서드
해당 클래스의 주요 메서드를 입력합니다.   
예시)
- ``calculateUpgradeItem``    
(item `upgradeLevel` 를 매개변수로 받아 강화 성공 여부를 조회하는 메서드)
~~~
private / pulbic : pulbic
parameter : int upgradeLevel
return : upgradeLevel + 1 OR 0 
~~~

---

## TODO
- [ ]  할일 목록을 작성한다.
- [ ]  할일 목록을 작성한다.
- [ ]  할일 목록을 작성한다.

---

## ETC

---
* 기타사항을 작성한다.
* 기타사항을 작성한다.
* 기타사항을 작성한다.

**Additional context**
Add any other context or screenshots about the feature request here.

# Test
## Description
테스트에 관한 이슈 템플릿입니다.

예시)
### 테스트할 클래스 : upgradeService
테스트할 클래스명을 적어주세요.   

---

## 주요 테스트 내용
클래스에서 테스트할 주요 내용을 입력합니다.
예시)
- ``testCheckUpgrade``    
  (domain의 upgradeService의 checkUpgrade 메서드 테스트)
~~~
테스트 메서드 : checkUpgrade
input : int money , int itemSequence 
assert : true / false
~~~

---

## TODO
- [ ]  할일 목록을 작성한다.
- [ ]  할일 목록을 작성한다.
- [ ]  할일 목록을 작성한다.

---

## ETC

---
* 기타사항을 작성한다.
* 기타사항을 작성한다.
* 기타사항을 작성한다.

# Update
## Description
특정 클래스의 메서드를 수정할 경우 작성하는 이슈 템플릿입니다.

### 아래 항목 중 해당하는 메서드를 수정을 선택해주세요.
- [ ] Create
- [ ] Update
- [ ] Delete
---

## 주요 메서드 로직
새로 업데이트되는 메서드 로직을 작성해주세요.  

예시)

1. 아이템 강화 로직
2. 현재 강화 상태 체크 로직

---

## 메서드
해당 클래스의 주요 메서드를 입력합니다.   
예시)
- ``calculateUpgradeItem``    
  (item `upgradeLevel` 를 매개변수로 받아 강화 성공 여부를 조회하는 메서드)
~~~
private / pulbic : pulbic
parameter : int upgradeLevel
return : upgradeLevel + 1 OR 0 
~~~

---

## TODO
- [ ]  할일 목록을 작성한다.
- [ ]  할일 목록을 작성한다.
- [ ]  할일 목록을 작성한다.

---

## ETC

---
* 기타사항을 작성한다.
* 기타사항을 작성한다.
* 기타사항을 작성한다.


