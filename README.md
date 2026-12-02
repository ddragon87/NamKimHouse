# 우리집 생활비 - 부부 공동 가계부

## 현재 구현된 기능
- 월별 생활비 예산 (초기 기본값 1,000,000원)
- 지출 입력 시 해당 월 사용액 및 잔액 자동 계산
- 남편/아내별 지출 합계
- 기본 카테고리 10개 및 카테고리별 통계
- 월별 지출 내역 조회 및 삭제
- Firebase Authentication(구글 로그인) + Cloud Firestore 실시간 동기화 구조

## 1. Firebase 프로젝트 만들기
1. https://console.firebase.google.com/ 에서 프로젝트 생성
2. 프로젝트 설정 > 내 앱 > 웹 앱 추가
3. 표시되는 `firebaseConfig` 값을 복사
4. `index.html`의 `firebaseConfig` 안에 YOUR_... 값을 실제 값으로 교체
5. Authentication > Sign-in method에서 Google 로그인 활성화
6. Firestore Database 생성

## 2. Firestore 보안 규칙
중요: 아래 규칙은 앱 사용자의 인증 여부만 검사하는 개발용 기본 예시가 아닙니다. 실제 부부 공동 사용 시에는 household 멤버십을 서버에서 검증해야 합니다.

가장 안전한 다음 단계는 `households/{householdId}/members/{uid}` 문서를 만들고, 남편과 아내 UID만 멤버로 등록한 뒤, Firestore Rules에서 해당 멤버 문서 존재 여부를 검사하는 것입니다. 임의의 householdId를 아는 것만으로 접근할 수 있게 두면 안 됩니다.

Firestore Rules 예시:
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function isMember(householdId) {
      return request.auth != null &&
        exists(/databases/$(database)/documents/households/$(householdId)/members/$(request.auth.uid));
    }
    match /households/{householdId}/members/{uid} {
      allow read: if request.auth != null &&
        exists(/databases/$(database)/documents/households/$(householdId)/members/$(request.auth.uid));
      allow write: if false;
    }
    match /households/{householdId}/expenses/{expenseId} {
      allow read, create, update, delete: if isMember(householdId);
    }
    match /households/{householdId}/budgets/{monthId} {
      allow read, create, update: if isMember(householdId);
      allow delete: if false;
    }
  }
}
```

멤버 문서는 Firebase Console에서 직접 생성하거나, 다음 단계에서 초대 기능/관리자 등록 기능으로 만들면 됩니다.
경로 예: `households/가족공동코드/members/남편의FirebaseUID`
경로 예: `households/가족공동코드/members/아내의FirebaseUID`
각 문서의 필드는 `{ "role": "member" }` 정도면 됩니다.

## 3. 배포
- `index.html`을 GitHub 저장소에 업로드
- Settings > Pages에서 배포 브랜치와 폴더 선택
- Firebase Authentication > Settings > Authorized domains에 GitHub Pages 도메인 추가
- 배포 URL을 부부가 각자 아이폰 홈 화면에 추가

## 현재 주의사항
- 아직 Firebase 프로젝트 설정값이 들어있지 않아 로그인/클라우드 저장은 작동하지 않습니다.
- 공동 가계부 코드는 데이터 경로를 구분하는 값일 뿐, 인증/권한을 대신하지 않습니다.
- 앱에서 '삭제'는 실제 Firestore 데이터 삭제입니다.
- 예산은 월별 문서로 저장되며, 새 달은 기본 100만 원으로 시작합니다. 잔액 이월은 하지 않습니다.
- 월별 통계는 선택한 월의 지출을 기준으로 계산합니다.
