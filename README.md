# 이랑결 번호별 상품 링크 허브

「이랑결」(`@iranggyeol`) 유튜브 채널의 상품 링크를 번호(01~06)별로 모은 단일 HTML 페이지입니다.

- 라이브: https://warkandj-source.github.io/iranggyeol-hub/
- 배포: GitHub Pages · `main` 브랜치 루트 · 별도 빌드 없음
- 파일: `index.html` (외부 CDN·폰트 없음, CSS/JS 인라인)

## 구조

- 상단: 이랑결 로고·제목, 쿠팡 파트너스 공정위 고지 박스
- 검색창(번호 `01`~`06` 또는 상품명) + 카테고리 칩(전체 / 제철 과일 / 제철 수산 / 식탁·선물)
- 상품 카드 6장: 번호, 상품명, 가격(확인된 경우), 간단 스펙·한 줄 안내, 버튼 2개
  - `토스쇼핑에서 보기` → `toss.shopping/i/{id}`
  - `[광고] 쿠팡에서 보기` → `link.coupang.com/a/{단축키}`
  - 모든 링크: `target="_blank"` + `rel="sponsored noopener noreferrer"`
- 하단: 공정위 고지·가격 기준 안내

## 상품 번호 (쇼츠 설명란 번호와 동일)

| 번호 | 상품 | 가격 | 토스쇼핑 | 쿠팡(파트너스) |
|---|---|---|---|---|
| 01 | 제주 한라봉 3kg (가정용 품위) | 26,900원 | `toss.shopping/i/2837981923` | `link.coupang.com/a/jF8Z7HSR2W` |
| 02 | 포항 자숙홍게 A급 3kg | 28,900원 | `toss.shopping/i/2837993167` | `link.coupang.com/a/jF8ZoIIi9k` |
| 03 | 통영 생굴 1kg | 17,900원 | `toss.shopping/i/2839784183` | `link.coupang.com/a/jF8VGQQnBY` |
| 04 | 저온압착 참기름 | 12,900원~ (1병 12,900원 · 2병 18,900원) | `toss.shopping/i/2825869173` | `link.coupang.com/a/jA3tMJmPy8` |
| 05 | 1++ 한우 선물세트 | 129,000원~ (800g 129,000원 · 1kg 169,000원) | `toss.shopping/i/2826059509` | `link.coupang.com/a/jA3uy8f6Hc` |
| 06 | 제주 감귤 로얄과 | 11,900원~ (3kg 11,900원 · 5kg 16,900원) | `toss.shopping/i/2826027249` | `link.coupang.com/a/jA3z6Ka6nY` |

- 가격 기준: 01~03번은 2026-12-22 KST, 04~06번은 2026-12-23 KST 토스쇼핑 판매가 확인 기준

품절·시즌 종료 상품(제주 황금향 특품, 제주 홍매향 특품)은 넣지 않습니다.

## 상품 갱신 방법

1. `index.html`에서 해당 번호의 `<article class="card" data-no="..">` 블록을 찾습니다.
2. 상품명(`<h2>`), 스펙(`.specs`), 한 줄 안내(`.note`), 가격(`.price`), 두 버튼의 `href`를 바꿉니다. 가격을 확인할 수 없으면 `.price ask`에 `가격은 토스쇼핑에서 확인`을 유지합니다.
3. 새 상품을 추가하면 번호(07…), `data-key`, 칩 개수(`.chip .n`), `전체` 개수, 검색 안내 문구(번호 범위)를 함께 갱신합니다.
4. 공정위 고지 문구와 `[광고]` 표기는 유지합니다.
5. 커밋 후 `main`에 푸시하면 1~2분 안에 반영됩니다.

```bash
git add index.html && git commit -m "Update product 0X link" && git push origin main
```
