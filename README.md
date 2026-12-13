# 물건의 비밀 · Secret of Things

인스타그램 `@itemsecret_daily` · 네이버 클립 채널 **물건의 비밀**의 모바일 상품 큐레이션 페이지입니다.
프로필 링크 하나로 연결되며, GitHub Pages에서 무료로 돌아갑니다.

- 주소: <https://niceguy830623.github.io/itemsecret/>
- 홈페이지 파일: `index.html` (한 장으로 완결 — 빌드 과정 없음)

## 새 상품 추가하는 법

`index.html`에서 `<article class="card"> … </article>` 블록을 통째로 복사해 아래에 붙이고,
다음 네 곳만 바꾸면 됩니다.

1. `<span class="badge"><b>02</b> · 카테고리</span>` — 편 번호와 카테고리
2. `<h2 id="p02">상품명</h2>` — 제목 (`id`도 함께 바꿔 주세요)
3. `<p class="keyline">한 줄 핵심</p>` — 카드에서 가장 눈에 띄는 문장
4. 두 버튼의 `href` — 쿠팡/네이버 링크

사진은 `img/` 폴더에 넣고 `<img src="./img/파일명.jpg">`로 연결합니다. (정사각 1000×1000 권장)

## 쿠팡 파트너스 단축 링크로 교체하는 법

`index.html`의 이 주석을 찾으면 됩니다.

```html
<!-- ▼ 쿠팡 파트너스 링크: 파트너스 단축 링크를 받으면 아래 href 값만 바꾸면 됩니다 ▼ -->
```

`https://link.coupang.com/a/xxxxxx` 형태의 단축 링크를 받으면 `href="..."` 값만 교체하세요.
문구·버튼 디자인은 그대로 두면 됩니다.

## 꼭 지켜야 하는 것

- 하단 고정 고지 문구(쿠팡 파트너스 대가성 문구)는 **절대 지우지 마세요.** 빠지면 파트너스 활동이 정지될 수 있습니다.
- 링크에는 `rel="sponsored nofollow noopener noreferrer"`가 붙어 있어야 합니다.
