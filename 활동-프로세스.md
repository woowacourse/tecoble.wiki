## 진행 방법
- 2주를 한 주기로 진행한다.
- 1주차: 이슈 선정 및 글 작성
- 2주차: 리뷰 및 배포

### 이슈 선정
- 글 주제를 이슈에 등록
- 여러 개 주제를 미리 등록해도 좋음
- 이슈로 등록된 주제 중 하나를 선택하여 글 주제로 선정

### 글 작성
- 개인별 브랜치 생성 후 해당 브랜치에서 작업
- 브랜치 이름은 기능의 성격을 나타내기
  - ex) doc/method_naming, fix/class_naming
- 글 작성은 [블로그 관련 설정](https://github.com/woowacourse/javable/wiki/%EB%B8%94%EB%A1%9C%EA%B7%B8-%EA%B4%80%EB%A0%A8-%EC%84%A4%EC%A0%95) 문서를 참고하기
- pull request를 보낼 때 master 브랜치로 보내기
- merge 후 개인별 브랜치 삭제
- 몇 기인지 닉네임 앞에 써준다
    - 예) 3기_파노

### 리뷰 요청
- 매칭된 리뷰어에게 슬랙으로 리뷰 요청을 한다.(지금은 수동이지만 언젠간 자동화를...)
- 슬랙 채널은 `3기-글쓰기-근로` 채널을 활용한다.

```
@주모, @파노 
카일 님께서 https://github.com/woowacourse/javable/pull/283 로 리뷰요청을 보냈습니다.
```

### 리뷰 방법
- `Files changed` 탭으로 이동하여 코멘트 남길 라인에 코멘트를 추가한다.
- `Start a review` 버튼을 통해 코멘트 남기기를 시작한다.
- `Add review comment` 버튼을 통해 이어서 코멘트를 남긴다.
- 우측 상단에 `Finish your review` 버튼을 통해 리뷰를 종료 한다.
- 개선 요청을 하는 경우는 `Request changes`, 개선 요청 사항이 없으면 `Approve`를 선택한다.

### 코치 리뷰 요청
- 두 리뷰어에게 모두 approve를 받으면 코치에게 리뷰 요청을 한다.
```
@포코
카일 님께서 https://github.com/woowacourse/javable/pull/283 로 리뷰요청을 보냈습니다.
```

### merge 이후

- 분기한 자신의 branch를 삭제한다.
- issue에 작성한 글 주제를 삭제한다.

