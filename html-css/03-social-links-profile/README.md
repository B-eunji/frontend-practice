# Frontend Mentor - Social Links Profile Solution

Frontend Mentor의 [Social Links Profile 챌린지](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ)를 HTML과 CSS로 구현한 프로젝트입니다.

제공된 디자인 이미지와 Style Guide를 기준으로 반응형 프로필 카드를 구현했습니다.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

사용자는 다음 기능을 사용할 수 있어야 합니다.

- 소셜 링크의 Hover 및 Focus 상태 확인
- 모바일과 데스크톱에서 프로필 카드 확인
- 키보드로 소셜 링크 탐색

### Screenshot

![Social Links Profile 완성 화면](./assets/images/screenshot.png)

### Links

- Live Site URL: [GitHub Pages](https://b-eunji.github.io/frontend-practice/html-css/03-social-links-profile/)

## My process

### Built with

- Semantic HTML5
- CSS3
- Flexbox
- CSS Custom Properties
- CSS Media Queries
- CSS Pseudo-classes (`:hover`, `:focus-visible`)
- Variable Fonts (`@font-face`)

### What I learned

**1. Figma 없이 디자인 이미지 분석하기**

이번 프로젝트에서는 Figma 파일 없이 데스크톱과 모바일 디자인 이미지를 비교하며 구현했습니다.

처음에는 카드의 정확한 크기를 파악하기 어려웠습니다. 디자인 이미지의 요소 간 비율을 확인하고, 브라우저에서 실제 구현 화면과 비교하며 너비와 Padding을 조절했습니다.

데스크톱에서는 카드의 내부 Padding을 40px로 설정했습니다. 모바일에서는 24px로 조정해 버튼 너비와 텍스트 영역을 확보했습니다.

**2. CSS 사용자 정의 속성 활용**

이전 Blog Preview Card에서 학습한 CSS 변수를 이번 프로젝트에서는 처음부터 적용했습니다.

Style Guide의 색상 5개를 `:root`에서 정의하고 `var()`로 재사용했습니다.

```css
:root {
  --color-green: hsl(75, 94%, 57%);
  --color-white: hsl(0, 0%, 100%);
  --color-grey-700: hsl(0, 0%, 20%);
  --color-grey-800: hsl(0, 0%, 12%);
  --color-grey-900: hsl(0, 0%, 8%);
}
```

**3. Variable Font 직접 적용**

제공된 Inter Variable Font 파일을 `@font-face`로 등록했습니다.

처음에는 `src`에 파일 경로만 작성했지만, 폰트 파일을 불러올 때 `url()`이 필요하다는 점을 배웠습니다.

```css
@font-face {
  font-family: 'Inter';
  src: url("./assets/fonts/Inter-VariableFont_slnt,wght.ttf");
  font-weight: 100 900;
  font-style: normal;
}
```

Chrome DevTools의 Computed → Rendered Fonts에서 Inter가 실제로 적용된 것을 확인했습니다.

**4. 반응형 레이아웃과 자연스러운 줄바꿈**

카드에 `width`와 `max-width`를 사용하고, 모바일에서는 미디어 쿼리로 내부 여백을 변경했습니다.

320px, 375px, 390px, 430px 화면에서 레이아웃을 확인했습니다.

320px 화면에서는 자기소개가 두 줄로 표시됐습니다. 콘텐츠가 잘리거나 레이아웃이 깨진 것이 아니라 정상적인 줄바꿈이라는 점을 확인했습니다.

**5. 링크 상호작용과 접근성**

소셜 링크를 `ul`, `li`, `a`로 구성했습니다.

마우스를 올리면 배경색과 글자색이 변경되도록 `:hover`를 적용했습니다. 키보드 포커스는 `:focus-visible`과 `outline`으로 표시했습니다.

### Continued development

- 반응형 전환 구간 검증: 현재 미디어 쿼리 기준인 432px를 중심으로 400~460px 구간을 1px 단위로 확인하고, 카드 Padding 변경 시 콘텐츠의 줄바꿈이나 높이가 갑자기 달라지는지 점검하기
- CSS 간격 관리 개선: 카드와 프로필, 소셜 링크에서 사용하는 `padding`, `gap`, `margin` 값을 비교하고, 반복되는 값은 CSS 사용자 정의 속성으로 정리하기

### Useful resources

- [Frontend Mentor](https://www.frontendmentor.io/) - 챌린지 디자인 이미지와 Style Guide 참고
- [MDN - CSS Custom Properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties) - CSS 변수 개념 복습
- [MDN - @font-face](https://developer.mozilla.org/en-US/docs/Web/CSS/@font-face) - 로컬 폰트 등록 문법 참고

### AI Collaboration

ChatGPT를 HTML/CSS 학습과 코드 리뷰에 활용했습니다.

- 직접 HTML 구조를 설계하고, 시맨틱 태그의 적절성을 검토받았습니다.
- Flexbox, CSS 변수, Variable Font의 개념과 사용 방법을 질문했습니다.
- 데스크톱과 모바일 구현 화면을 비교하고 개선할 부분을 확인했습니다.
- 반응형 레이아웃과 Hover·Focus 스타일의 구현 방식을 검토받았습니다.

완성 코드를 생성하는 방식보다는 직접 작성한 코드를 바탕으로 피드백을 받는 방식으로 진행했습니다.

## Author

- GitHub - [B-eunji](https://github.com/B-eunji)
