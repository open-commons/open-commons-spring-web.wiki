## 어노테이션 정의

@AuthorizedObject
- 대상: 타입
- 항목
  - name: 이름
  - descr: 설명
  - authorityBean: 권한 판단 서비스 (Field에 @AuthorizedField이 선언된 경우 @AuthorizedField이 적용됨)
  - fieldHandle: 권한이 없는 경우 데이터를 변경하는 서비스 (Field에 @AuthorizedField이 선언된 경우 @AuthorizedField이 적용됨)

@AuthorizedField
- 대상: 필드
- 항목
  - name: 이름
  - descr: 설명
  - authorityBean: 권한 판단 서비스 (타입에 @AuthorizedObject이 선언된 경우 @AuthorizedField이 적용됨)
  - fieldHandle: 권한이 없는 경우 데이터를 변경하는 서비스 (타입에 @AuthorizedObject이 선언된 경우 @AuthorizedField이 적용됨)

## 기능정의 인터페이스

**AuthorityProvider (권한판단 서비스)**
- 파라미터
  - type:  타입에 대한 Qualified path 정보. (예: a.b.c.User)
  - field: 필드이름 (예: name)
``` java
package a.b.c
public class User {
  private Strig name;
}
```
- 제공데이터
  - (boolean): 권한 소유 여부
  - (int): 권한이 없는 경우 데이터 처리방식 식별정보.

**FieldHandle (데이터 처리 서비스)**
- 파라미터
  - handle: 처리방식
  - object: 데이터
- 제공데이터
  - 변환된 데이터