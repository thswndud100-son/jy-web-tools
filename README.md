# JY Web Tools

무료 웹툴 · 계산기 모음 — **https://tools.jyplaygame.com**

회원가입 없이 브라우저에서 바로 쓰는 작은 웹툴들을 모아 두는 저장소입니다.
모든 툴은 **정적 HTML/CSS/JS**로만 동작하며, 서버·데이터베이스·유료 API를 쓰지 않습니다. (비용 0원)

## 운영 방식

| 항목 | 내용 |
| --- | --- |
| 호스팅 | GitHub Pages (무료) |
| 도메인 | `tools.jyplaygame.com` — Cloudflare DNS의 CNAME으로 연결 (무료) |
| 백엔드 | 없음. 모든 계산·변환은 브라우저에서 실행 |
| 수익 | Google AdSense (심사 승인 후 코드 삽입) |
| 비용 | 0원 |

## 파일 구조

```
/
├─ index.html      # 툴 목록 허브 (한국어 + 영어 안내)
├─ privacy.html    # 개인정보처리방침 (AdSense 심사용)
├─ 404.html        # 없는 주소 안내
├─ robots.txt
├─ sitemap.xml
└─ <tool-name>/    # 툴 하나당 폴더 하나 (index.html)
```

## 툴 추가 규칙

1. 툴마다 폴더를 하나 만들고 `index.html` 한 파일로 끝냅니다. (CSS·JS 인라인 또는 같은 폴더)
2. 외부 라이브러리는 꼭 필요한 경우에만, 무료 CDN으로 불러옵니다.
3. 사용자 입력값과 파일은 서버로 보내지 않습니다. 파일은 `FileReader` / `Canvas` / `Blob`으로 브라우저 안에서만 처리합니다.
4. 모든 툴 페이지에 아래 4가지를 함께 넣습니다. (AdSense 심사 통과와 검색 노출에 필요)
   - 사용법
   - 계산·변환 기준과 근거(법령·요율의 기준일 포함)
   - 자주 묻는 질문(FAQ)
   - `/privacy.html` 링크
5. 툴을 추가하면 `index.html`의 카드와 `sitemap.xml`에 주소를 등록합니다.

## 사용자가 직접 하는 설정 (2단계)

1. **GitHub Pages 켜기** — 저장소 `Settings → Pages → Source: Deploy from a branch → Branch: `main` / `(root)` → Save`
2. **Cloudflare DNS 연결** — `jyplaygame.com` DNS에 레코드 추가
   - Type: `CNAME` · Name: `tools` · Target: `thswndud100-son.github.io` · Proxy: 켜기(주황 구름)
   - 연결 후 `Settings → Pages → Custom domain`에 `tools.jyplaygame.com` 입력 → `Enforce HTTPS` 체크

## 문의

thswndud100@gmail.com
