# 오늘 꿀템 · Today's Hidden Gem

인스타그램 `@itemsecret_daily` · 네이버 클립 채널 **오늘 꿀템**의 모바일 상품 큐레이션 페이지입니다.
(2026-12-14 채널명을 `물건의 비밀`에서 **`오늘 꿀템`**으로 변경했습니다. 주소·계정 핸들은 그대로입니다.)
프로필 링크 하나로 연결되며, GitHub Pages에서 무료로 돌아갑니다.

- 주소(실제 서빙): <https://modelh.kr/itemsecret/>
  - `https://niceguy830623.github.io/itemsecret/` 은 GitHub 계정에 `modelh.kr` 도메인이 연결돼 있어 위 주소로 301 리다이렉트됩니다. 그래서 canonical·OG 태그도 `modelh.kr/itemsecret/` 기준입니다.
  - 쇼핑 전용 도메인을 따로 연결하면 그때 canonical·og:url·og:image 주소만 바꾸면 됩니다.
- 홈페이지 파일: `index.html` (한 장으로 완결 — 빌드 과정 없음)

## 구조 (2026-12-19 3안 웜 옐로 대문 개편)

위에서부터 **웜 옐로 히어로 → 실시간 검색창 → 2열 상품 카드 그리드 → 가격 기준 안내 → `이 꿀템의 비밀` 접이식 상세 → 다음 편 예고 → 푸터** 순서입니다.

- 색: 페이지 바탕 `#FFFDF7`, 히어로 그라데이션 `#FFE082 → #FFC947`, 검색창 흰 바탕 + `#FDE68A` 테두리, 카드 흰색 + `#F3E8D2` 테두리, 번호 배지·메인 버튼 오렌지 `#EA580C`, 보조 버튼 `#FFF7ED`/`#FED7AA`.
- 히어로 `.hero`: 상단 `🍯 오늘 꿀템` 다크 필 + `오늘의 NEW 07·08번 업데이트!`, 타이틀 `쇼츠 보고 오셨죠? / 딱 그 제품 여기 있어요`, 서브 `번호만 누르면 쿠팡·네이버 최저가 바로 연결`, CTA 2개.
  - 왼쪽 다크 `#heroSpecial`(`#1C1917`, `🔥 오늘의 새 꿀템 보기`) → `#item-08` 카드로 스무스 스크롤 + 오렌지 링(`.flash`) 하이라이트. 검색어가 걸려 08번이 숨겨져 있으면 검색을 비우고 보여 줍니다.
  - 오른쪽 크림 화이트(`🏠 최저가 이사·커튼 비교`) → `https://modelh.kr/moving/` (애드릭스 제휴). 히어로 바로 아래 `.quote-note`에 `애드릭스 제휴 홍보로 소정의 수수료를 지급받습니다.` 고지.
- 카드: `.grid > article.item`(`id="item-01"`~`item-08`). 모바일 390px에서 `repeat(2,1fr)`·간격 11px, 560px 이상이면 3열.
- 카드 안 구성: 썸네일(1:1, 좌상단 오렌지 번호 배지 `.num`) → 상품명 `.ititle`(2줄 고정) → 가격/핵심 한 줄 `.imeta`(오렌지) → 오렌지 CTA `.cta`(`쿠팡에서 보기`, 08번은 쿠팡 미등록이라 `네이버에서 보기`) → 작은 보조 버튼 `.alt`(01·02·03·04·05번은 네이버 쇼핑커넥트 제휴 링크라 `네이버에서 보기`, 06번은 `네이버 쇼핑` 검색 URL). 07·08번은 비제휴 보조 버튼을 2026-12-20 삭제해 주황 CTA 하나만 있고, `.cta`는 `margin-top:auto`로 카드 하단에 붙습니다.
  썸네일도 쿠팡 링크라 카드당 같은 링크가 두 번(이미지+버튼) 걸립니다(08번은 썸네일·CTA 모두 네이버 제휴 링크).
- 긴 설명(‘이 꿀템의 비밀’)은 카드 높이를 키우므로 카드 밖 `#tips`의 `<details class="tip">`로 뺐습니다.
- 상단 검색창(`#q`)은 각 `article.item`과 `details.tip`의 `data-keywords` + 제목을 합쳐 **공백·기호를 지운 뒤 부분일치**로 실시간 필터링합니다. 그래서 `보풀`·`유막`·`행주` 같은 낱말과 `01`·`02`·`03` 번호 모두 걸립니다.
  결과가 없으면 `#empty` 안내가 뜨고, `이 꿀템의 비밀` 섹션도 함께 숨습니다(개수는 `.section-head .cnt`).

## 새 상품 추가하는 법

`index.html`에서 `<article class="item"> … </article>` 블록과, 아래 `#tips`의 `<details class="tip"> … </details>` 블록을 한 쌍으로 복사해 붙이고 다음을 바꿉니다.

1. `data-keywords="03 3 보풀 …"` — 번호(앞자리 0 포함)·상품명·동의어를 띄어쓰기로. **검색이 이 값으로 걸립니다.** (`article`과 `details` 양쪽에)
2. `<span class="num">03</span>` — 좌상단 번호 배지
3. `<h2 class="ititle">상품명</h2>` — 2줄을 넘으면 말줄임
4. `<p class="imeta">9,500원 · 로켓배송</p>` — 가격 또는 `모델별 비교`
5. 썸네일 링크·`.cta`·`.alt`의 `href` — 쿠팡 파트너스 링크 / 네이버 검색 URL
6. `<details>` 안의 `<summary>` 제목과 `<p class="keyline">`·`<ul class="secrets">` 설명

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

**2호 연결 상태 (2026-12-17)**: 유막제거티슈 차량유막제거 30매 XL 야간안전 (9,500원 · 로켓배송) → <https://link.coupang.com/a/jxVO3sYEU0>
쿠팡 상품번호 9544432419 (itemId 28473148366). 가격은 2026-12-16 가격추적 기록 기준(30일 범위 9,500~11,800원)이라 변동 시 카드 `.pmeta`와 `.hint` 날짜를 함께 고칩니다.

**3호 연결 상태 (2026-12-17)**: 보풀 제거기는 **개별 상품이 아니라 검색 결과 링크** → <https://link.coupang.com/a/jxVShD2hLU>
단축 링크가 `coupang://search?q=필립스 충전식 보풀제거기&lptag=AF7901677`로 풀립니다. 그래서 카드에는 특정 상품명·가격을 쓰지 않고 `필립스 충전식 보풀 제거기 (쿠팡 검색)` + `쿠팡에서 보풀 제거기 보기`로 두었습니다. 특정 모델로 정해지면 `href`와 `.product` 문구만 바꾸면 됩니다.

**4호 연결 상태 (2026-12-18)**: 한일의료기 탄소열선 고급 전기요 **소형(67.5×180cm)** → <https://link.coupang.com/a/jzcmvLAG4q>
단축 링크 도달 시 쿠팡 productId **9150828084** (itemId 23742814865), `lptag=AF7901677` 확인. 가격은 **소형 1만 원대**로만 표기합니다(원 단위 고정가 금지 — 사용자 지시 2026-12-18). 썸네일은 `ep04-carbon-mat` 최종본 프레임(38°C 조절기)에서 띄워 1120×1120 정사각 크롭.

**5호 연결 상태 (2026-12-19)**: 크리스마스 무드 프로젝터 천장 무드등 → <https://link.coupang.com/a/jBh7ngrO5A>
단축 링크 도달 시 쿠팡 productId **9814728767** (itemId 29394450240, vendorItemId 96305013606), `lptag=AF7901677` 확인. 가격추적 사이트(4UPrice, 12/19) 기록 상품명은 `[TV홈쇼핑] 2026 가정용 크리스마스 빔 무드등 8가지 테마 회전 우주 바다 오르골 수면등 (연말선물 강추), 화이트 (8가지 테마 필름 포함+USB)`, **18,800원 · 무료배송** → 카드에는 **1~2만 원대 · 무료배송**으로 표기합니다(원 단위 고정가 금지 — 사용자 지시 2026-12-18, 12/19 네이버 쇼핑커넥트 링크는 2만 원대로 확인돼 참고). 이 SKU는 가격추적상 로켓배송(`is_rocket=false`)이 아니어서 카드에 `로켓배송`을 쓰지 않았습니다. 썸네일은 `ep06-mood-projector/images/scene_02_ceiling_christmas.png`에서 1:1 크롭(756×756 → 1120×1120, 밝기 1.18·채도 1.15 보정).

**네이버 쇼핑커넥트 연결 상태 (2026-12-19)**: 01·02·03·04·05번 카드의 `.alt` 버튼(`네이버에서 보기`)에 사용자가 보낸 `naver.me` 제휴 단축 링크를 걸었습니다. 06번은 아직 `search.shopping.naver.com` 검색 URL입니다.

- 01번 윈프라이스 천연 셀룰로오스 행주 5개 → <https://naver.me/FVFRbfHI> (307 → `brandconnect.naver.com/affiliates/1027752882483648?channelProductNo=10298436007`)
- 02번 차량 유막 제거 티슈 30매 → <https://naver.me/5Gc27h9h> (307 → `brandconnect.naver.com/affiliates/1029540315858720?channelProductNo=10058828452`)
- 03번 필립스 충전식 보풀 제거기 → <https://naver.me/FDcr9RWb> (307 → `brandconnect.naver.com/affiliates/1028797971977856?channelProductNo=13694027916`)
- 04번 한일의료기 탄소열선 전기요 소형 → <https://naver.me/5LQ24urK> (307 → `brandconnect.naver.com/affiliates/1029540650440960?channelProductNo=10748836681`)
- 05번 크리스마스 무드 프로젝터 천장 무드등 → <https://naver.me/GFsJlAbZ> (307 → `brandconnect.naver.com/affiliates/1029542244653376?channelProductNo=6475776627`), 네이버 기준 2만 원대
- 08번 스카이 핏 AI 스마트 글라스 A1 → <https://naver.me/xhPUvr0A> (307 → `brandconnect.naver.com/affiliates/1029703576393856?channelProductNo=13931337705`), 12만 원대(129,900원)
- 푸터 `.claim`에는 쿠팡 파트너스 고지에 이어 `네이버 쇼핑커넥트 활동의 일환으로 일정 수수료를 지급받을 수 있습니다.`를 한 번만 둡니다.

**6호 연결 상태 (2026-12-19)**: 메리앤유 도톰 후드 레이어드 8온스급 겨울 패딩 점퍼 빅사이즈 아우터 → <https://link.coupang.com/a/jBizwmG4Cy>
단축 링크 도달 시 쿠팡 productId **9181616626** (itemId 27077881472, `lptag=AF7901677`) 확인. 카드 표시는 **3만 원대 · 로켓배송** — 12/19 골드박스 특가 와우회원가 35,800원(일반 41,160원·정가 79,800원) 기준(사용자 정정 2026-12-19: `"쿠팡은 3만원대야"`)이고 하루 특가라 원 단위 고정가는 쓰지 않습니다(사용자 지시 2026-12-18). 네이버 보조 버튼은 `search.shopping.naver.com/search/all?query=메리앤유 8온스급 후드 겨울 패딩` 검색 URL. 썸네일은 실물 대표 이미지(`ep07-padding/research/coupang_thumb_9181616626.jpg`) 기준으로 재제작한 `ep07-padding/images_v2/scene_01.png`(756×1344)에서 1:1 크롭 `crop(0,240,756,996)` → LANCZOS 1120 업스케일, `img/06-padding.jpg`(1120×1120·197KB·progressive JPEG). 06번 설명·키워드에서 양털/셔파/복슬 표현을 빼고 `오트밀 면 기모 후드집업 레이어드 · 짧은 숏 푸퍼 핏`으로 교체(2026-12-19 v2).

**7호 연결 상태 (2026-12-20)**: 레이밴 메타 3세대(Ray-Ban Meta Gen 3 · RW4011, 웨이페어러 매트블랙/투명) 국내 정식(신세계아이앤씨 총판) → 쿠팡 파트너스 단축 링크 <https://link.coupang.com/a/jB33NZgn3A>. 단축 링크 도달 시 쿠팡 productId **9866235677** (itemId 29553442301, `lptag=AF7901677`) 확인. 카드 표시는 **74만 원대~ · 공식 총판 정품**(스타일·렌즈별 상이 — 정가 740,000원부터, 변색 860,000원). 네이버 보조 버튼은 `search.shopping.naver.com` 검색 URL(제휴 링크 아님)이었으나 2026-12-20 삭제했습니다(비제휴 보조 버튼). 썸네일은 `ep08-rayban-meta/rayban_thumb.jpg`(SSG 공식 상품컷 1000×1000) → LANCZOS 1120×1120 `img/07-rayban-meta.jpg`(progressive, quality 88).

**8호 연결 상태 (2026-12-20)**: 스카이 핏 AI 스마트 글라스 A1(AG-A1, 브랜즈컴퍼니 국내 정식 · 2026-12-07 출시 · 1년 무상 AS) → 네이버 쇼핑커넥트 제휴 링크 <https://naver.me/xhPUvr0A> (307 → `brandconnect.naver.com/affiliates/1029703576393856?channelProductNo=13931337705`, 스마트스토어 상품 13931337705). 쿠팡 파트너스에는 AG-A1이 검색되지 않아(사용자 확인 2026-12-20) **오렌지 CTA 와 썸네일 모두 네이버 제휴 링크(`네이버에서 보기`)**로 걸었고, 보조 버튼 `.alt`였던 SKY 공식몰 상품 페이지(`https://isky.co.kr/product/detail.html?product_no=1309`, 제휴 아님)는 2026-12-20 삭제했습니다. 카드 표시 가격은 사용자 확인 129,900원 기준 **12만 원대 · 국내 정식 · 1년 AS**(정가 199,900원). 썸네일은 `ep08-ai-glasses/domestic_thumb.jpg`(SKY 공식몰 og:image 800×800) → LANCZOS 1120×1120 `img/08-sky-ag-a1.jpg`(progressive, quality 88).

**카드 순서**: 최신순(08 → 07 → 06 → 05 → 04 → 03 → 02 → 01). 새 릴스가 프로필 링크로 사람을 보내므로 가장 최근 상품이 맨 위에 옵니다. 번호순으로 바꾸려면 `index.html`의 `<article class="item">` 블록 순서만 옮기면 됩니다(첫 카드 `loading="eager"`, 나머지 `lazy`).
`itemsecret` 저장소 루트를 `modelh.kr/itemsecret/` 로 서빙하므로, 저장소 루트에서 `index.html`만 수정하면 됩니다.

## 저장소 위치와 배포

- 작업 사본: `work/shopping-shorts/site/` (원격 `https://github.com/niceguy830623/itemsecret.git`)
- `main`에 푸시하면 GitHub Pages가 1~2분 안에 `https://modelh.kr/itemsecret/`에 반영합니다.
- 반영 확인은 `curl -s https://modelh.kr/itemsecret/ | grep <바뀐 문구>`로 하고, 폰 화면(390×844) 스크린샷으로 눈으로 검수합니다.

## 이사·커튼 무료견적 링크 (2026-12-16 추가 · 2026-12-19 히어로 CTA + 그리드 카드)

`modelh.kr/moving/`으로 가는 링크가 두 곳에 있습니다(2026-12-19 사용자 확정: 상단 유지 + 그리드 카드 1장 추가).
`@itemsecret_daily` 릴스 캡션이 "프로필 링크 누르셔서 맨 위 [이사·커튼 무료견적] 버튼"이라고 안내하므로,
**상단 히어로 오른쪽 CTA는 눈에 띄는 맨 위 자리를 유지해야 합니다.**

1. 히어로 오른쪽 CTA(`🏠 최저가 이사·커튼 비교`)
   ```html
   <!-- ▼ 이사·입주청소·커튼·인터넷 무료견적 (애드릭스 제휴) → modelh.kr/moving/ ▼ -->
   <a class="hero-cta hero-cta-light" href="https://modelh.kr/moving/" target="_blank" rel="sponsored noopener">🏠 최저가 이사·커튼 비교</a>
   ```
2. 2열 그리드 맨 아래 전체 폭 카드 `.item.item-ad#item-ad-moving` — `이사·커튼·인터넷 무료 견적 비교` / `방문 견적 2~3곳을 한 번에 비교하고 골라보세요` / `견적 보기`. `grid-column:1/-1`로 두 열을 다 쓰고, `data-keywords`에 `이사 청소 커튼 인터넷 견적`이 있어 검색창에 `이사`를 치면 이 카드만 남습니다. 검색 결과 개수(`#cnt`)는 상품 카드(01~06)만 셉니다.

- 링크가 애드릭스 제휴 홍보이므로 히어로 바로 아래 `.quote-note`와 푸터 `.claim`에 `애드릭스 제휴 홍보로 소정의 수수료를 지급받습니다.`를 둡니다(이동한 `modelh.kr/moving/` 페이지에도 같은 고지가 있습니다).
- 쿠팡 파트너스 고지와는 별개 프로그램이므로 푸터의 쿠팡 문구는 그대로 둡니다.

## 꼭 지켜야 하는 것

- 대가성 문구(쿠팡 파트너스 고지)는 **지우지 마세요.** 빠지면 파트너스 활동이 정지될 수 있습니다. 위치는 페이지 맨 아래 푸터에만, 은은하게 한 번만 둡니다(상단 띠·고정 바 없음). 문구는 공정위 고시 그대로입니다 — `이 포스팅은 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다.`
- 네이버 쇼핑커넥트 고지(`네이버 쇼핑커넥트 활동의 일환으로 일정 수수료를 지급받을 수 있습니다.`)도 같은 푸터 `.claim`에 한 번만 둡니다. `naver.me` 제휴 링크가 없어지면 이 문구도 함께 정리합니다.
- 링크에는 `rel="sponsored nofollow noopener noreferrer"`가 붙어 있어야 합니다.
