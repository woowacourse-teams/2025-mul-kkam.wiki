### Mood Convention

[[Team] 코드 리뷰 코멘트는 어떻게 작성하면 좋을까? 코드 리뷰 원칙 들여보기](https://mong-blog.tistory.com/entry/Team-%EC%BD%94%EB%93%9C-%EB%A6%AC%EB%B7%B0-%EC%BD%94%EB%A9%98%ED%8A%B8%EB%8A%94-%EC%96%B4%EB%96%BB%EA%B2%8C-%EC%9E%91%EC%84%B1%ED%95%98%EB%A9%B4-%EC%A2%8B%EC%9D%84%EA%B9%8C-%EC%BD%94%EB%93%9C-%EB%A6%AC%EB%B7%B0-%EC%9B%90%EC%B9%99-%EB%93%A4%EC%97%AC%EB%B3%B4%EA%B8%B0#google_vignette)

### Reviewee Convention

- 구현 방식에 대한 **상세한 설명을 함께 명시**한다.
- 코멘트 답변에서 반영 사항에 대한 **커밋 링크**를 함께 작성한다.
- 코드 변경 사항은 **700~800 (+)** 내외로 제출한다.
- 서로의 성장을 위해 **1명 이상의 안드로이드 구성원의 approve를 받으면** 머지할 수 있다.
    - 리뷰를 읽지 못한 사람이 있다면, 익일 데일리 미팅 전까지 코멘트를 완료한다.
    - 만약 완료하지 못한다면, 당일 첫 Task는 리뷰 업무로 할당된다.
- 리뷰가 끝나면, 리뷰이는 우선적으로 전체 코드 리뷰를 확인하고 Reaction 한다.
    - 최소한 이모지라도 남길 것 ‼️

### Reviewer Convention

- 주중에 작성된 PR은 **24시간 내**로 리뷰를 완료한다.
    - 공휴일 및 주말은 48시간 내로 리뷰를 완료한다.
- 리뷰의 Prefix로 `Pn`규칙을 사용한다.

```
p1: 꼭 반영해 주세요 (Request changes)
p2: 웬만하면 반영해 주세요 (Comment)
p3: 그냥 사소한 의견입니다 (Approve)
```

```kotlin
ex)
p1) 체체 지각하지 말아주세요. (?)
```

### References

[공통시스템개발팀 코드 리뷰 문화 개선 이야기 | 우아한형제들 기술블로그](https://techblog.woowahan.com/7152/)

[코드 리뷰 in 뱅크샐러드 개발 문화 | 뱅크샐러드](https://blog.banksalad.com/tech/banksalad-code-review-culture/)