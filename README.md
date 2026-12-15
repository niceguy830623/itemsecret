# 오늘 꿀템 · Today's Hidden Gem

인스타그램 `@itemsecret_daily` · 네이버 클립 채널 **오늘 꿀템**의 모바일 상품 큐레이션 페이지입니다.
(2026-12-14 채널명을 `물건의 비밀`에서 **`오늘 꿀템`**으로 변경했습니다. 주소·계정 핸들은 그대로입니다.)
프로필 링크 하나로 연결되며, GitHub Pages에서 무료로 돌아갑니다.

- 주소(실제 서빙): <https://modelh.kr/itemsecret/>
  - `https://niceguy830623.github.io/itemsecret/` 은 GitHub 계정에 `modelh.kr` 도메인이 연결돼 있어 위 주소로 301 리다이렉트됩니다. 그래서 canonical·OG 태그도 `modelh.kr/itemsecret/` 기준입니다.
  - 쇼핑 전용 도메인을 따로 연결하면 그때 canonical·og:url·og:image 주소만 바꾸면 됩니다.
- 홈페이지 파일: `index.html` (한 장으로 완결 — 빌드 과정 없음)

## 새 상품 추가하는 법

`index.html`에서 `<article class="card"> … </article>` 블록을 통째로 복사해 아래에 붙이고,
다음 네 곳만 바꾸면 됩니다.

1. `<span class="badge"><b>02</b> · 카테고리</span>` — 편 번호와 카테고리
2. `<h2 id="p02">상품명</h2>` — 제목 (`id`도 함께 바꿔 주세요)
3. `<p class="keyline">한 줄 핵심</p>` — 카드에서 가장 눈에 띄는 문장
4. 두 버튼의 `href` — 쿠팡/네이버 링크

사진은 `img/` 폴더에 넣고 `<img src="./img/파일명.jpg?v=1">`로 연결합니다. (정사각 1000×1000 이상 권장)
사진을 바꿨는데 옛 사진이 보이면 `?v=2`, `?v=3` 처럼 숫자만 올리면 바로 반영됩니다.

## 쿠팡 파트너스 단축 링크로 교체하는 법

`index.html`의 이 주석을 찾으면 됩니다.

```html
<!-- ▼ 쿠팡 파트너스 링크: 1호 = 윈프라이스 천연 셀룰로오스 행주 화이트 5개 (2026-12-14 연결) ▼ -->
```

`https://link.coupang.com/a/xxxxxx` 형태의 단축 링크를 받으면 `href="..."` 값만 교체하세요.
문구·버튼 디자인은 그대로 두면 됩니다.

**1호 연결 상태 (2026-12-14)**: 윈프라이스 천연 셀룰로오스 행주 화이트, 5개 (10,900원 · 로켓배송) → <https://link.coupang.com/a/jr5hGbp2bs>
쿠팡 상품번호 7428102160 (itemId 19285967936), 판매자 쿠팡(주). 링크 확인 시 쿠팡 상품 페이지 URL에 `lptag=AF7901677`(파트너스 추적값)이 붙어 오면 정상입니다.
`itemsecret` 저장소 루트를 `modelh.kr/itemsecret/` 로 서빙하므로, 저장소 루트에서 `index.html`만 수정하면 됩니다.

## 저장소 위치와 배포

- 작업 사본: `work/shopping-shorts/site/` (원격 `https://github.com/niceguy830623/itemsecret.git`)
- `main`에 푸시하면 GitHub Pages가 1~2분 안에 `https://modelh.kr/itemsecret/`에 반영합니다.
- 반영 확인은 `curl -s https://modelh.kr/itemsecret/ | grep <바뀐 문구>`로 하고, 폰 화면(390×844) 스크린샷으로 눈으로 검수합니다.

## 이사·입주 무료견적 배너 (2026-12-16 추가)

페이지 상단(헤더 바로 아래, `오늘의 물건` 위)에 `modelh.kr/moving/`으로 가는 배너가 있습니다.
`@itemsecret_daily` 릴스 캡션이 "프로필 링크 누르셔서 맨 위 [이사·커튼 무료견적] 버튼"이라고 안내하므로,
**이 배너는 눈에 띄는 맨 위 자리를 유지해야 합니다.**

```html
<!-- ▼ 이사·입주청소·커튼·인터넷 무료견적 (애드릭스 제휴) → modelh.kr/moving/ ▼ -->
<a class="quote" href="https://modelh.kr/moving/">
```

- 배너 자체가 애드릭스 제휴 홍보이므로 아래 `.quote-note`에 `애드릭스 제휴 홍보로 소정의 수수료를 지급받습니다.`를 **한 번** 둡니다(이동한 `modelh.kr/moving/` 페이지에도 같은 고지가 있습니다).
- 쿠팡 파트너스 고지와는 별개 프로그램이므로 푸터의 쿠팡 문구는 그대로 둡니다.

## 꼭 지켜야 하는 것

- 대가성 문구(쿠팡 파트너스 고지)는 **지우지 마세요.** 빠지면 파트너스 활동이 정지될 수 있습니다. 위치는 페이지 맨 아래 푸터에만, 은은하게 한 번만 둡니다(상단 띠·고정 바 없음). 문구는 공정위 고시 그대로입니다 — `이 포스팅은 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다.`
- 링크에는 `rel="sponsored nofollow noopener noreferrer"`가 붙어 있어야 합니다.
