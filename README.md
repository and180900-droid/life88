# 이시헌 작가 — 2페이지 사이트

`이시헌 작가` 검색 유입을 노린 정적 2페이지 사이트입니다. `aisuho.com`의 컬러 토큰(`ink / paper / cream / lime / gold`)을 그대로 쓰되, 더 화려한 에디토리얼 연출(오로라 글로우·마퀴·유리 카드·스크롤 효과)을 입혔습니다.

## 파일 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 메인 랜딩 — 히어로, 무한 마퀴, 카운트업 지표, 작가 철학, 3대 핵심 분야, 인용구, 프로그램 전환 CTA, 문의 |
| `programs.html` | 서브 페이지 — 서브 히어로, 탭 필터 6개 강의, 진행 프로세스 4단계, FAQ, 작가·저술 아카이브, 하단 CTA |
| `assets/site.css` | 두 페이지 공용 스타일 (반응형, `prefers-reduced-motion` 대응) |
| `assets/site.js` | 스크롤 진행 바·헤더 블러·모바일 메뉴·리빌(스태거+안전장치)·카운트업·패럴랙스·탭·아코디언·해시 딥링크 |
| `images/profile_hero.jpg` | 프로필 사진 (원본 1254×1254 바이트 그대로 복사, md5 `3bd5ce56b8ad0c3b748ef8ae7d88c0b3`) |
| `favicon.png` | 기존 life88writer 사이트와 같은 W+깃털 64×64 파비콘 |
| `robots.txt`, `sitemap.xml` | 검색엔진 크롤링·사이트맵 |
| `verify_*.png` | 검증 스크린샷 (배포 대상 아님 — `.gitignore`에 포함) |

## 배포 전 꼭 할 일 — 도메인 교체

`canonical`, `og:url`, `og:image`, `twitter:image`, JSON-LD(`@id`, `url`, `image`), `sitemap.xml`, `robots.txt`의 주소는 아직 실제 주소가 정해지지 않아 임시 도메인

`https://leesiheon-writer.netlify.app`

를 쓰고 있습니다. GitHub 레포 이름 / Netlify 주소(또는 사용자 도메인)가 정해지면 아래처럼 한 번에 바꾸세요.

```bash
cd work/writer-leesiheon
sed -i 's#https://leesiheon-writer.netlify.app#https://실제주소#g' index.html programs.html sitemap.xml robots.txt
grep -rn "leesiheon-writer" . --include="*.html" --include="*.xml" --include="*.txt"
```

## GitHub 푸시 & Netlify 배포 (재연결 후)

1. GitHub `@and180900-droid`에 새 레포(예: `leesiheon-writer`)를 만듭니다.
2. 이 폴더에서 `git init -b main && git add . && git commit -m "이시헌 작가 2페이지 사이트"` 후 레포를 remote로 추가하고 push.
3. Netlify에서 **Add new site → Import an existing project**로 위 레포를 고르면 build command 없이 그대로 배포됩니다.
4. 배포 주소가 임시 도메인과 다르면 위 `sed`로 도메인을 교체하고 다시 push.
5. 배포 후 Google Search Console(사용 중인 속성)에 사이트맵 `https://실제주소/sitemap.xml`을 제출하고, `이시헌 작가` 색인을 요청합니다.

## SEO / 구조화 데이터

- `<title>`, `meta description`, `keywords`, `robots: index, follow, max-image-preview:large`, canonical, OG/Twitter.
- `index.html`: JSON-LD `Person`(name `이시헌`, alternateName `이시헌 작가`/`이시헌 강사`, jobTitle `작가 · AI 강사`, worksFor `에이아이 수호`, telephone `+82-10-4679-5716`, address `성남시 산성대로 202 한얼빌딩 7층 718`, knowsAbout 5개) + `WebSite`.
- `programs.html`: JSON-LD `CollectionPage`+`ItemList`(6개 Course), `BreadcrumbList`, `FAQPage`(FAQ 6문항과 같은 내용).
- 저서·경력·후기는 지어내지 않았습니다. 아카이브 3칸은 `준비 중` 상태의 에디토리얼 프레임이고, 실제 책 제목·자료가 생기면 그 자리에 넣으면 됩니다.

## 페이지 간 이동

- `index.html` 상단/히어로/전환 CTA → `programs.html`
- 분야 카드 3개 → `programs.html#ai` / `#motivation` / `#content` (해당 탭 자동 선택 + 프로그램 목록으로 스크롤)
- `programs.html` 필터 탭 클릭 시 주소 해시(`#ai`, `#content`, `#motivation`)를 `history.replaceState`로 갱신 → 새로고침·공유 시에도 같은 필터 유지
- 문의: 구글 폼, 카카오톡 오픈채팅 `smrQqdch`, 전화 `010-4679-5716`, 이메일 `and18090@naver.com`

## 검증 메모

- 로컬 `python3 -m http.server`로 9개 리소스 모두 HTTP 200, 내부 링크/앵커/`aria-controls` 누락 0건, JSON-LD 파싱 정상, 임시 플레이스홀더 문구 0건.
- 시각·동작 검증은 **같은 HTML/CSS/JS를 인라인으로 묶은 사본**을 원격 브라우저의 1440×900 / 390×844 iframe에 띄워 진행했습니다(이 환경의 원격 브라우저가 127.0.0.1 접속을 차단하고, 로컬 Playwright Chromium이 없어서). 인라인 사본의 프로필 사진만 이미 공개된 동일 파일(`life88writer.netlify.app/images/profile_hero.jpg`)을 가리킵니다.
- 결과: 데스크톱 1440·모바일 390 모두 가로 넘침 0건, 단어 중간 잘림 0건, 리빌 30/30·26/26 표시, 카운트업 `200+ / 1,500+ / 98% / 4년`, 탭 필터(전체 6 · AI 실무 4 · 콘텐츠·브랜딩 2 · 동기부여 2), 프로그램 아코디언·FAQ 아코디언 열림, 모바일 메뉴 열림/닫힘, `#ai` 딥링크 시 AI 실무 탭 자동 선택+목록 스크롤 모두 확인.
- 검증용 사본 생성 스크립트: `work/writer-leesiheon-tools/build_verify_pages.py`
