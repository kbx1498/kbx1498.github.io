---
title: "카카오 로그인 버튼, 디자인 가이드대로 고치기"
date: 2026-12-06 13:00:00 +0900
categories: [Frontend, CSS]
tags: [css, kakao, oauth, design-guide, zipfit]
---

ZIPFIT은 카카오 로그인을 주 로그인 방식으로 쓴다. 기능은 이미 동작했는데, 버튼이 회색 배경에 "카카오로 로그인"이라는 글자만 있었다. 소셜 로그인 버튼은 각 서비스가 정한 **디자인 가이드**가 있고, 가이드와 다르면 사용자가 카카오 버튼인지 바로 알아보기 어렵다. 그래서 가이드에 맞게 고쳤다 (기능 ID AUTH-02, PR #56).

## 카카오 로그인 버튼 가이드에서 확인한 것

카카오 개발자 문서의 로그인 디자인 가이드를 보고 이 항목들을 맞췄다.

| 항목 | 가이드 | 기존 |
|---|---|---|
| 배경색 | `#FEE500` (카카오 노랑) | 회색 |
| 글자색 | 검정 85% 투명도 | 테마 글자색 |
| 모서리 | 12px | 6px |
| 심볼 | 말풍선 심볼 필수 | 없음 |
| 문구 | "카카오 로그인" | "카카오로 로그인" |

## 바꾼 CSS

```css
.auth-button--kakao {
  /* 카카오 로그인 디자인 가이드: 배경 #FEE500, 글자 #000000 85%, 모서리 12px, 말풍선 심볼 필수 */
  color: rgba(0, 0, 0, 0.85);
  background: #fee500;
  border: none;
  border-radius: 12px;
  transition: filter 0.15s;
}

.auth-button--kakao::before {
  content: '';
  width: 18px;
  height: 18px;
  background: url('../assets/kakao-symbol.svg') no-repeat center / contain;
}

.auth-button--kakao:hover {
  filter: brightness(0.96);
}
```

### 심볼은 `::before`로

말풍선 심볼을 `<img>`로 넣으면 이 버튼을 쓰는 화면마다 마크업을 고쳐야 한다. `::before` 가상 요소로 넣으면 클래스만 붙어 있으면 어디서든 심볼이 같이 나온다. 버튼이 이미 flex 정렬이라 심볼과 글자가 자연스럽게 한 줄에 놓였다.

심볼 SVG는 가이드에 있는 말풍선 모양을 `viewBox`만 심볼 크기에 맞게 잘라서 `src/assets/kakao-symbol.svg`로 넣었다.

### hover는 색 대신 `filter`

기존 hover는 배경을 다른 회색으로 바꾸는 방식이었다. 노란색을 기준으로 hover 색을 따로 정하면 색이 하나 더 늘어나서, `filter: brightness(0.96)`로 지금 색을 살짝 어둡게만 했다. 배경색이 바뀌어도 hover 규칙은 그대로 쓸 수 있다.

## 레이아웃 정리

로그인 화면에는 이메일 로그인 폼 아래에 "또는"이라는 구분 문구가 있었는데, 노란 버튼이 생기면서 구분이 충분히 돼서 빼버렸다. 대신 폼 바로 아래에 붙지 않게 여백만 줬다.

```css
/* 로그인 화면: '또는'을 뺀 뒤 로그인 버튼과 붙지 않게 */
form + .auth-button--kakao {
  margin-top: 12px;
}
```

인접 형제 선택자(`+`)를 써서 **폼 바로 다음에 오는 경우에만** 여백이 생기게 했다. 다른 화면에서 같은 버튼을 쓸 때는 영향이 없다.

## 정리

- 소셜 로그인 버튼은 기능만큼 **가이드 준수**도 챙겨야 한다.
- 심볼은 `::before`, hover는 `filter`로 처리해서 마크업과 색 정의를 늘리지 않았다.
- 작은 PR이지만 로그인 화면의 첫인상이 확실히 달라졌다.

코드: [MockData-Capstone/Frontend PR #56](https://github.com/MockData-Capstone/Frontend/pull/56)
