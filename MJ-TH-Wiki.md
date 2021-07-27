# Commit Message Convention

커밋 메시지는 **제목, 본문, 꼬리말**로 나뉘어지고, 각 파트는 한 줄을 띄워서 구분한다.

```bash
type(필수): [#issueNumber - ]Subject  // -> 제목
body(선택) //  -> 본문 
footer(선택) // -> 꼬리말
```

## 1. 제목

### type : 어떤 의도로 커밋을 했는지 명시

### subject : 제목의 내용

- 최대 50자 넘지 않을 것
- 마침표 찍지 말 것

## 2. 본문(optional)

1. 본문은 한 줄 당 70자 내로 작성한다.
2. 본문 내용은 양에 구애받지 않고 최대한 상세히 작성한다.
3. 본문 내용은 어떻게 변경했는지 보다 무엇을 변경했는지 또는 왜 변경했는지를 설명한다.

## 3. 꼬리말(optional)

1. 꼬리말은 선택이고 이슈 트래커 ID를 작성한다.

2. 꼬리말은 "유형: #이슈 번호" 형식으로 사용한다.

3. 여러 개의 이슈 번호를 적을 때는 쉼표로 구분한다.

4. 이슈 트래커 유형

- Fixes: 이슈 수정중 (아직 해결되지 않은 경우)

- Resolves: 이슈를 해결했을 때 사용

- Ref: 참고할 이슈가 있을 때 사용

- Related to: 해당 커밋에 관련된 이슈번호 (아직 해결되지 않은 경우)

## 4. 예시

```html
Feat: 무한 스크롤 구현
Intersection Observer API를 활용하여 무한 스크롤을 구현
```

```html
Feat: 추가 로그인 함수
로그인 API 개발
Resolves: #123
Ref: #456
Related to: #48, #45
```

## 5. 참고

[https://overcome-the-limits.tistory.com/entry/협업-협업을-위한-기본적인-git-커밋컨벤션-설정하기](https://overcome-the-limits.tistory.com/entry/%ED%98%91%EC%97%85-%ED%98%91%EC%97%85%EC%9D%84-%EC%9C%84%ED%95%9C-%EA%B8%B0%EB%B3%B8%EC%A0%81%EC%9D%B8-git-%EC%BB%A4%EB%B0%8B%EC%BB%A8%EB%B2%A4%EC%85%98-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0)

# 
