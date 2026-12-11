# 여유로와 사이트 — Claude 작업 지시문

> 이 파일은 담당자의 Claude Code가 세션을 시작할 때 자동으로 읽는 안내문입니다.
> 사이트를 수정하는 모든 작업은 이 문서의 규칙을 따라야 합니다.
> (담당자가 사람용 안내가 필요하면 같은 폴더의 `README.md`를 보세요.)

---

## 사이트 정체성

- **이름**: 여유로와 (논산 공유별장)
- **종류**: 농어촌민박
- **주소**: 충청남도 논산시 가야곡면 강청길 32
- **소유**: 김성훈(후니) 개인 소유. 크루 동지들이 출자해 리모델링한 공유 별장.
- **운영 문의**: 010-4342-9712
- **입금 계좌**: 카카오뱅크 3333-07-1187888 (예금주: 김성훈(여유로와))

## 사이트 정보

- **공개 주소**: https://yeoyu.poomasi.org
- **임시 주소**: https://yeoyu-site.pages.dev
- **GitHub 레포**: https://github.com/haeory-cyber/yeoyu-site
- **호스팅**: Cloudflare Pages (`main` 브랜치 push 시 자동 배포, 1~2분 소요)

## 파일 구조

```
yeoyu-site/
├── index.html        ← 메인 사이트 정본 (한 파일에 HTML+CSS+JS 모두 들어 있음)
├── en/
│   └── index.html    ← 영어판. 🔴 직접 수정 금지 — index.html 고친 뒤 재생성한다
├── scripts/
│   └── build_en.py   ← 영어판 생성기. `python3 scripts/build_en.py` 실행
├── data/
│   └── eats.json     ← 「주변 맛집」 원본 데이터 (식당 목록·카테고리·출처)
├── images/           ← 사이트에 쓰는 사진들
│   ├── hero.jpg              (메인 화면 큰 사진)
│   ├── interior-living.jpg   (거실)
│   ├── interior-loft.jpg     (다락방)
│   └── gallery-01~05.jpg     (갤러리 5장)
├── cards/            ← 사용설명서 카드뉴스 8장 (HTML 한 장씩)
│   ├── card_00.html ~ card_07.html
│   └── style.css             (카드뉴스 공용 스타일)
├── .wrangler/        ← Cloudflare 배포 캐시 (자동 생성, 건드리지 말 것)
├── .git/             ← git 내부 폴더 (건드리지 말 것)
├── PLAN.md           ← 사이트 기획서 (요금/시설 정보 원본)
├── README.md         ← 담당자(사람)용 안내
└── CLAUDE.md         ← Claude(AI)용 작업 규칙 (이 파일)
```

---

## 작업 환경 확인 (담당자가 처음 시작할 때)

담당자가 자기 컴퓨터에서 처음 작업한다면 먼저 아래를 확인:

1. **레포 클론 위치**: 보통 `~/yeoyu-site/` 같은 곳에 클론되어 있음. 없으면:
   ```bash
   git clone https://github.com/haeory-cyber/yeoyu-site.git
   cd yeoyu-site
   ```
2. **현재 디렉토리 확인**: `pwd` 했을 때 yeoyu-site 안에 있어야 함
3. **git 상태 확인**: `git status` — 깔끔한지, 변경사항 있는지

---

## 작업 시작 전 필수 체크

1. **`git pull`로 최신 파일 받기** — 다른 사람이 먼저 수정했을 수 있음
2. **수정할 파일 백업** — `cp index.html index.html.bak_YYYYMMDD`
3. **무엇을 바꿀지 사용자(담당자)에게 먼저 확인** — 추측으로 진행 금지

## 자주 하는 작업

### 1) 사진 바꾸기/추가 (2026-04-17 방식 변경 — 권장)

**관리 페이지**: https://yeoyu.poomasi.org/admin.html

- 로그인: `haeory@gmail.com` + 비밀번호 (첫 사용 시 "비밀번호 재설정 메일 받기" 클릭)
- 4개 자리: **히어로(메인)·거실·다락·갤러리(여러 장)**
- 드래그 앤 드롭 또는 클릭해서 선택 → 업로드 즉시 반영(새로고침 필요)
- 갤러리는 순서 이동(↑↓), 사진 설명(alt text) 편집, 삭제 가능
- 저장소: Supabase Storage 버킷 `yeoyu-gallery`, 메타는 `public.yeoyu_gallery_images`
- Supabase 프로젝트: `tnivhcpjrhkmekcfqgdn` (ap-northeast-2)

### 1-구) 레포에 박힌 정적 이미지 (안전망)
`images/*.jpg`는 Supabase 장애·조회 실패 시 백업 표시용으로 유지.
일반적으로 건드릴 일 없음. 교체하려면 파일명 맞춰 덮어쓰고 push.

### 2-1) 사진 용량/크기 가이드 (중요)
- **권장 용량**: 한 장당 500KB 이하 (최대 1MB)
- **권장 가로 폭**: 1600px 이하 (hero.jpg는 1920px까지 OK)
- **포맷**: jpg 권장 (png는 용량이 큼)
- 스마트폰 원본(5~10MB)을 그대로 올리면 사이트가 느려지므로 압축 필요
- 압축 도구: https://squoosh.app (브라우저에서 바로 가능)
- 압축 후 파일 이름은 반드시 원래대로 (`hero.jpg`, `gallery-01.jpg` 등)

### 3) 요금 변경
```
index.html에서 '350,000원', '250,000원', '20,000원' 검색해서 수정. (주말 요금은 26-06-02부터 350,000원)
(지금 index.html 엔 PRICE_WEEKEND 같은 JS 계산 변수가 없다 — 요금표 표시 텍스트만 고치면 된다. 26-12-11 확인)
고친 뒤 `python3 scripts/build_en.py` 로 영어판도 다시 만든다(영어판 요금 ₩ 표기 치환을 같이 고쳐야 exit 0).
🔴 실제 손님이 내는 요금은 온다(예약 달력·아고다)에 넣은 요금이다. 사이트를 바꾸면 온다 사장님 페이지 요금도 같이 바꿔야 어긋나지 않는다.
```

### 4) 텍스트(소개글, 카피) 수정
```
index.html에서 해당 문구 검색 후 직접 수정.
한글 깨짐 방지: 파일을 UTF-8로 저장.
```
🔴 index.html의 문구를 고쳤으면 반드시 영어판도 다시 만든다:
```bash
python3 scripts/build_en.py     # "OK <n> replacements" 가 나오면 성공
```
build_en.py는 index.html의 문구를 **정확한 문자열 일치**로 영어로 바꾼다.
- 바꾼 문구가 스크립트에 등록돼 있으면 → 일치 개수가 안 맞아 `exit 1`. 스크립트의 해당 old 문자열을 새 문구로 고친다.
- 새 문구·새 섹션을 추가했으면 → build_en.py에 `rep('한국어', 'English')` 줄을 추가한다. 안 하면 영어판에 한글이 남아 `LEFTOVER HANGUL`로 `exit 1`.

### 4-2) 「주변 맛집」 목록 수정
```
data/eats.json 만 고치면 한국어판·영어판에 동시 반영된다 (HTML 수정 불필요).
각 항목은 ko/en 쌍(name_ko/name_en, line_ko/line_en …)을 모두 채울 것.
🔴 JSON에 없는 사실을 카드에 쓰지 않는다. 출처 문구(meta.source_ko/en)는 지우지 말 것.
```

### 5) 연락처/계좌 변경
```
index.html에서 '010-4342-9712'와 '3333-07-1187888' 검색.
PLAN.md, CLAUDE.md(이 파일)에도 같은 정보가 있으니 동시 수정.
```

### 6) 예약폼 항목 추가/변경
```
index.html의 <form id="reserve-form"> 섹션 수정.
지금은 데이터를 어디로 보내는지 미정 상태(TODO 주석).
이메일로 받고 싶으면 Formspree 연동, 카카오/텔레그램은 봇 연동 필요.
이건 후니님과 상의 후 진행할 것.
```

### 7) 사용설명서 카드뉴스(`cards/`) 수정
```
카드뉴스는 cards/card_00.html ~ card_07.html 8장으로 구성.
- 한 장의 텍스트만 바꿀 때: 해당 card_XX.html 파일 열어서 직접 수정
- 색·폰트·레이아웃 공통 변경: cards/style.css 수정
- 새 카드 추가: card_08.html 만들고 index.html에서 어떻게 노출할지 담당자와 협의
- 각 카드를 미리 보려면: 브라우저에서 cards/card_00.html 열어보기
```

### 8) 변경 사항 배포
```bash
git status              # 무엇이 바뀌었는지 먼저 확인
git add .
git commit -m "수정 내용 요약 (예: 메인 사진 교체)"
git push
# 1~2분 후 https://yeoyu.poomasi.org 에 자동 반영
```

---

## 절대 하지 말 것

- **🔴 main 브랜치에 검증 안 한 채로 push 금지** — 로컬에서 브라우저로 한 번 열어보고 깨진 곳 없는지 확인 후 push
- **🔴 .git 폴더 삭제 금지**
- **🔴 GitHub 토큰/비밀번호를 코드에 넣지 말 것** — 만약 폼 연동 등으로 키가 필요하면 후니님께 문의
- **🔴 cards/ 폴더의 카드뉴스는 디자인 톤이 정해져 있음** — 마음대로 색·폰트 바꾸지 말 것 (세이지 그린 #8FB8AD + Noto Serif/Sans KR)
- **🔴 사이트 정체성 변경 금지** — "농어촌민박", "공유별장" 컨셉은 유지

## 디자인 가이드 (변경 시 지킬 것)

- **포인트 컬러**: 세이지 그린 `#8FB8AD` (CSS 변수 `--sage-600`)
- **본문 폰트**: Noto Sans KR
- **제목 폰트**: Noto Serif KR
- **컨셉**: 화이트 미니멀, 여백 많이, 도시적이면서 따뜻한 느낌
- 새로운 색을 추가할 때는 기존 컬러 팔레트 안에서 선택 (warm-100, sage-50~800)

---

## 도움 요청

작업이 막히거나 잘 모르겠으면 사용자(담당자)에게 멈추고 물어볼 것.
혼자 추측해서 진행하지 말고, 절대 거짓말로 둘러대지 말 것.

후니님(소유자) 연락처는 사용자에게 직접 물어볼 것.
담당자가 git 명령을 처음 다룬다면, 명령을 그냥 실행하기보다 한 줄씩 무엇을 하는지 설명해주면 좋다.

---

## 첫 작업 시 체크리스트

- [ ] `git pull` 했는가 (다른 사람이 먼저 수정했을 수 있음)
- [ ] 수정할 파일을 백업했는가 (`cp index.html index.html.bak_YYYYMMDD`)
- [ ] 사용자에게 무엇을 어떻게 바꿀지 확인했는가
- [ ] 사진을 바꾼다면 용량이 1MB 이하인가
- [ ] 문구를 고쳤다면 `python3 scripts/build_en.py`를 돌려 영어판을 다시 만들었는가
- [ ] 수정 후 로컬에서 한 번 열어봤는가 (`python3 -m http.server` 후 브라우저) — 한국어판 `/` 와 영어판 `/en/` 둘 다
- [ ] 깨진 곳 없이 깔끔한가 (모바일·PC 모두)
- [ ] commit 메시지를 한국어로 명확히 적었는가
- [ ] push 후 1~2분 뒤 https://yeoyu.poomasi.org 에서 확인했는가
- [ ] 백업 파일(`*.bak_*`)을 commit에 포함시키지 않았는가
