# JY Web Tools

무료 웹툴 · 계산기 모음 — 운영 JYPLAYGAME

- **서비스 주소(정본):** https://tools.jyplaygame.com/
- `https://thswndud100-son.github.io/jy-web-tools/`는 커스텀 도메인으로 301 리다이렉트됩니다.

회원가입 없이 브라우저에서 바로 쓰는 작은 웹툴들을 모아 두는 저장소입니다.
모든 툴은 **정적 HTML/CSS/JS**로만 동작하며, 서버·데이터베이스·유료 API를 쓰지 않습니다. (비용 0원)

## 운영 방식

| 항목 | 내용 |
| --- | --- |
| 호스팅 | GitHub Pages (무료) |
| 도메인 | `tools.jyplaygame.com` (2026-12-18 연결 완료, GitHub Pages CNAME) |
| 백엔드 | 없음. 모든 계산·변환은 브라우저에서 실행 |
| 수익 | Google AdSense (심사 승인 후 코드 삽입) |
| 비용 | 0원 |

## 파일 구조

```
/
├─ index.html          # 툴 목록 허브 (한국어 + 영어 안내)
├─ guide-freelancer-2027.html # 실전 가이드 1호: 2027 프리랜서 원천징수 3.3%→2.2% (지급일·예외 직종·5월 환급 체크리스트)
├─ annual-leave-guide.html # 실전 가이드 2호: 연말 연차 소멸·연차수당 정산 가이드 & 체크리스트 (소멸일·사용촉진·통상임금)
├─ year-end-tax-2027.html # 실전 가이드 3호: 2026년 귀속 연말정산 일정·달라지는 점 체크리스트 (일정·개정 5가지·2027년 시행 3가지·12단계 체크리스트)
├─ freelancer-tax.html # 1호 툴: 프리랜서 원천징수 실수령액 계산기
├─ seller-margin.html  # 2호 툴: 셀러 채널별 정산금·마진 비교기
├─ vat-calculator.html # 3호 툴: 부가세 신고 도우미
├─ youtube-revenue.html # 4호 툴: 유튜브·쇼츠 예상 수익 계산기 + YPP 진행률
├─ id-photo.html       # 5호 툴: 증명사진·여권사진 규격/용량 맞추기 (Canvas, 서버 전송 없음)
├─ severance-pay.html  # 6호 툴: 퇴직금·퇴직소득세 세후 실수령 계산기
├─ annual-leave.html   # 7호 툴: 연차 발생일수·미사용 연차수당 계산기
├─ unemployment-benefit.html # 8호 툴: 실업급여(구직급여) 예상 수령액·수급기간 계산기
├─ loan-interest.html  # 9호 툴: 대출 이자·상환방식 비교·중도상환수수료 계산기
├─ image-compressor.html # 10호 툴: 이미지 용량 압축·WebP 변환·EXIF 제거(Canvas, 서버 전송 없음)
├─ about.html          # 사이트 소개 · 운영자
├─ contact.html        # 문의 · 오류/요율 제보
├─ terms.html          # 이용약관 · 계산 결과 면책
├─ privacy.html        # 개인정보처리방침 (AdSense 심사용)
├─ 404.html            # 없는 주소 안내
├─ assets/style.css    # 공용 스타일 (모바일 우선 · 다크 모드)
├─ en/index.html       # 영문 허브 (/en/)
├─ en/shorts-safe-zone.html # TikTok·Shorts·Reels 세이프존 체커 + 1080×1920 오버레이 PNG
├─ en/passport-photo-4x6.html # 4×6 여권·비자 사진 인화 시트 (300 DPI)
├─ en/safe-zone-dimensions.html # 영문 가이드: 세이프존 치수 2026 · 배율 계산기 · 12단계 체크리스트
├─ en/cvs-walgreens-passport-photo-print.html # 영문 가이드: CVS·Walgreens 4×6 여권사진 인화 (2026 가격·절감 계산기·12단계 체크리스트)
├─ en/passport-photo-size-by-country.html # 영문 가이드: 국가별 여권사진 규격 2027 (16개국 비교표·국가 선택 체크기·공식 출처)
├─ robots.txt
└─ sitemap.xml
```

## 링크 규칙 (중요)

GitHub Pages 프로젝트 사이트는 `/jy-web-tools/` 하위 경로에서 열립니다.
그래서 **모든 내부 링크는 상대경로**로 씁니다: `./freelancer-tax.html`, `./assets/style.css`처럼.
`/privacy.html` 같은 루트 절대경로를 쓰면 `github.io/jy-web-tools/` 아래에서 404가 납니다.

## 툴 추가 규칙

1. 툴 하나당 HTML 파일 하나(`<tool-name>.html`)로 끝냅니다. 공용 스타일은 `assets/style.css`를 씁니다.
2. 외부 라이브러리는 꼭 필요한 경우에만, 무료 CDN으로 불러옵니다.
3. 사용자 입력값과 파일은 서버로 보내지 않습니다. 파일은 `FileReader` / `Canvas` / `Blob`으로 브라우저 안에서만 처리합니다.
4. 모든 툴 페이지에 아래 4가지를 함께 넣습니다. (AdSense 심사 통과와 검색 노출에 필요)
   - 사용법
   - 계산·변환 기준과 근거(법령·요율의 기준일 포함)
   - 자주 묻는 질문(FAQ)
   - `./privacy.html` 링크
5. 툴을 추가하면 `index.html`의 카드, `sitemap.xml`, 하단 내비게이션에 주소를 등록합니다.
6. 숫자가 틀리면 손해가 나는 계산(세금·수수료)은 **법령 조문과 고시를 확인하고 기준일을 페이지에 적습니다.** 공포 전 개정안이나 시행령 미확정 사항은 그 상태를 명시합니다.

## 커스텀 도메인 연결 (`tools.jyplaygame.com`)

**완료(2026-12-18):** DNS CNAME·Pages 커스텀 도메인·`CNAME` 파일·HTTPS가 연결되어
`tools.jyplaygame.com`이 정본입니다. 아래 4번의 주소 일괄 변경(canonical·og:url·sitemap·robots·JSON-LD)도
2026-12-18에 모두 반영했습니다. 새 페이지를 추가할 때도 `tools.jyplaygame.com` 기준으로 씁니다.

1. DNS: Type `CNAME` · Name `tools` · Target `thswndud100-son.github.io` (프록시는 끄고 먼저 확인)
2. 저장소 `Settings → Pages → Custom domain`에 `tools.jyplaygame.com` 입력 → `Enforce HTTPS` 체크
3. 저장소에 `CNAME` 파일 추가(값: `tools.jyplaygame.com`)
4. (완료) 주소 일괄 변경 — `thswndud100-son.github.io/jy-web-tools` → `tools.jyplaygame.com`
   - 각 페이지의 `<link rel="canonical">`, `og:url`, JSON-LD의 `url`
   - `sitemap.xml`의 `<loc>`, `robots.txt`의 `Sitemap:` 줄
5. (완료 2026-12-18) Google Search Console 속성 `https://tools.jyplaygame.com/` 등록 + `sitemap.xml` 제출
   - 소유권 확인 방식: **HTML 파일** — 루트의 `googlea6a6edaa3f27a9f0.html`
   - **이 파일은 지우면 안 됩니다.** 지우면 서치콘솔 소유권이 풀립니다(구글 안내: 확인된 상태를 유지하려면 파일 유지).
   - 확인 방법을 바꾸려면 서치콘솔 `설정 → 소유권 인증`에서 다른 방법을 추가한 뒤에 지우세요.

## 툴 현황 (2026-12-17 · 10종 완료)

| # | 파일 | 내용 | 기준 |
| --- | --- | --- | --- |
| 1 | freelancer-tax.html | 프리랜서 원천징수 실수령 | 2027년 2.2% 개정 반영 |
| 2 | seller-margin.html | 셀러 채널별 정산·마진 | 2026년 12월 요율 |
| 3 | vat-calculator.html | 부가세 신고 도우미 | 부가세법 §30·§63·§69 |
| 4 | youtube-revenue.html | 유튜브·쇼츠 수익 + YPP | YPP 2026 현행 + 2027-02-01 개정 |
| 5 | id-photo.html | 증명사진·여권사진 규격/용량 | 외교부 여권사진 규격(2022.10 개정) |
| 6 | severance-pay.html | 퇴직금·퇴직소득세 | 근로자퇴직급여법 §8, 소득세법 §48·§55 |
| 7 | annual-leave.html | 연차 발생일수·수당 | 근로기준법 §60 |
| 8 | unemployment-benefit.html | 실업급여 예상 수령액·수급기간 | 고용보험법 §45·§46·§50·별표1, 시행령 §68 (2026년 상한 68,100원·하한 66,048원) |
| 9 | loan-interest.html | 대출 이자·상환방식·중도상환수수료 | 금소법 §20, 2026년 5대 은행 수수료율 공시 |
| 10 | image-compressor.html | 이미지 압축·WebP 변환·EXIF 제거 | Canvas 재인코딩 (법령 기준 없음) |
| G1 | guide-freelancer-2027.html | 실전 가이드: 2027 원천징수 지급일 판정·예외 직종·5월 환급 체크리스트 | 소득세법 [시행 2027.1.1.] [법률 제22151호, 2026-12-22 공포], 2026-12-22 확인 |
| G2 | annual-leave-guide.html | 실전 가이드: 연말 연차 소멸·연차수당 정산 (소멸일 계산·통상임금·제61조 사용촉진·12단계 체크리스트) | 근로기준법 §60·§61·§49·§36, 시행령 §6, 고용노동부 해석, 2026-12-20 확인 |
| G3 | year-end-tax-2027.html | 실전 가이드: 2026년 귀속 연말정산 일정(1/15 간소화·1/19 일괄제공·4/9 환급)·달라지는 5가지·2027년 시행 3가지·12단계 체크리스트 | 국세청 보도참고자료(2026-12-16·12-02), 소득세법 법률 제22151호·조세특례제한법 법률 제22152호(2026-12-22 공포), 2026-12-22 확인 |
| E1 | en/index.html | 영문 /en/ 허브 (영상·인쇄·가이드) | 2026-12-18 배포 |
| E2 | en/shorts-safe-zone.html | TikTok·Shorts·Reels 세이프존 체커 + 투명 1080×1920 오버레이 PNG | TikTok·Google Ads Help·Meta Ads Guide, 2026-12 확인 |
| E3 | en/passport-photo-4x6.html | US 2×2 in·35×45 mm·캐나다 50×70 mm 4×6 인화 시트 (300 DPI) | 각국 공식 여권 사진 규격 |
| E4 | en/safe-zone-dimensions.html | 영문 가이드: 세이프존 치수 2026 · 배율 계산기 · 12단계 체크리스트 | TikTok·Google Ads Help·Meta Ads Guide, 2026-12 읽음 |
| E5 | en/cvs-walgreens-passport-photo-print.html | 영문 가이드: CVS·Walgreens·Walmart 4×6 여권사진 인화 가이드 (가격 비교·키오스크 설정·측정·절감 계산기·12단계 체크리스트) | 각 체인 공식 포토 페이지·미 국무부·USCIS, 2026-12 확인 |
| E6 | en/passport-photo-size-by-country.html | 영문 가이드: 국가별 여권사진 규격 2027 (US·캐나다·영국·EU/셴겐·독일·프랑스·네덜란드·스페인·호주·뉴질랜드·일본·한국·대만·싱가포르·인도·중국 16개국 비교표, 국가 선택 빠른 확인기, 머리높이·배경·안경 규정) | travel.state.gov·canada.ca·gov.uk·EEAS·gesetze-im-internet.de·service-public.gouv.fr·rijksoverheid.nl·dnielectronico.es/BOE·passports.gov.au·passports.govt.nz·mofa.go.jp·passport.go.kr·boca.gov.tw·ica.gov.sg·인도 대사관·중국 대사관, 2026-12-25 확인 |

## 참고: 1호 툴의 법령 상태

원천징수 3.3% → 2.2% 개정(소득세법 제129조 제1항 제3호, 의안번호 2223414)은 2026-12-02 국회 의결, 12-11 정부 이송, 12-15 국무회의 공포안 의결을 거쳐 **2026-12-22 법률 제22151호로 공포(시행 2027-01-01)**됐습니다. 국가법령정보센터 소득세법 [시행 2027. 1. 1.]에 제129조 제1항 제3호(100분의 2)와 부칙 제16조(시행 이후 지급분 적용)가 반영됐습니다. 같은 날 조세특례제한법도 법률 제22152호로 공포(시행 2027-01-01)되어 월세액 세액공제 한도 1,400만 원·대중교통 40% 별도 공제 폐지 등이 2027년 귀속부터 적용됩니다. `freelancer-tax.html`·`guide-freelancer-2027.html`의 경고 박스와 "최종 확인일"(2026-12-22)은 갱신 완료했습니다.

## 문의

thswndud100@gmail.com
