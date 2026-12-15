# 배포 정보 — ARCHIVE D__ 웹사이트 (GitHub Pages)

- **공개 주소**: https://mingbros7983.github.io/archive_d/
- **저장소**: https://github.com/mingbros7983/archive_d (Public)
- **Pages 설정**: Deploy from a branch / `main` / `/ (root)` — 사용자가 2026-12-14 16:47경 직접 활성화
- **최초 배포**: 2026-12-14 16:48 (커밋 `a016712`, Pages 빌드 `built`)
- **최근 반영**: 2026-12-15 09:4x `ISSUE D__` 2편 동기화 — `/25` `김도영 연봉 8억 신기록, KIA 일주일 252억 — 8명 계약 총정리`(스포츠·컬처, `assets/posts/i25.jpg` 960×664)와 `/24` `이원석 이혼 후 "숨 안 쉬어져" 고백 — 5대 장손과 94명 대가족`(실시간 이슈, `assets/posts/i24.jpg` 960×640)를 `POSTS` 최상단에 추가. **총 53편(ARCHIVE D__ 31 + ISSUE D__ 22)**, `VOL. 01 — NO. 53`·`Vol. 01 / No. 53`로 갱신
- **직전 반영**: 2026-12-14 21:38 커밋 `774310d` — `Pet Insight #004` `캣타워 599유로, 고양이 안 쓰는 이유부터` 1편 추가 (`POSTS` 최상단, 썸네일 `assets/posts/a35.jpg` 960×540 JPEG q82 = 58KB). 공개 글 `/35`

## 채널 분리 구조 (2026-12-14)

`index.html` 하나로 두 사이트를 서빙하지만, `CHANNELS = { archive, issue }` 설정 객체가 채널별 로고·문구·카테고리·발행처·푸터를 모두 들고 있고 `applyChannel()`이 이걸 한 번에 갈아끼운다.

- 상단 탭 `ARCHIVE D__` / `ISSUE D__` = 채널 전환기(유일하게 양쪽이 같이 보이는 곳)
- `ARCHIVE D__`: `archive-lockup.png`·`Brand Lens/Design Lab/Design Radar/Frame by Frame/Pet Insight`·티스토리·네이버 카드
- `ISSUE D__`: `issue-lockup.png`·`실시간 이슈/생활·금융·정책/모빌리티·테크/스포츠·컬처`(0건 카테고리는 칩 숨김)·issue-pick-now 카드
- 글은 `p.channel`로 걸러지고, 이슈 카테고리는 `p.icat`으로 필터링한다
- 딥링크: `?ch=issue` 또는 `#issue`로 바로 이슈 탭 열림(탭 전환 시 `history.replaceState`)
- 새 글 추가 시: `POSTS`에 `channel:"ISSUE D__"`면 `icat`도 같이 넣어야 칩에 잡힌다
- **로컬 배포 폴더**: `dominic-studio/personal-site-repo/` (원본 `dominic-studio/personal-site/`에서 `index.html` + `assets/` 전체 + `.nojekyll` 복사, `preview-*.png` 제외)

## 글 목록 관리 (2026-12-14)

- `POSTS` 배열 53개 = 티스토리 공개 발행글 전체(ARCHIVE 31 · ISSUE 22). 글 추가 시 `channel`(ARCHIVE D__/ISSUE D__)과 `cat`(아카이브 5개) 또는 `icat`(이슈 4개) 중 하나를 반드시 함께 넣는다. `id`는 카드 클릭 시 글을 찾는 키라 중복되면 뒤 글이 앞 글을 연다 — 2026-12-15에 중복이던 `/19` 김진아 글을 `p12` → `p12b`로 고쳤다.
- 썸네일은 `assets/posts/a{티스토리번호}.jpg`(아카이브) / `i{번호}.jpg`(이슈) 규칙. 티스토리 원문 첫 이미지를 가로 960px·JPEG q82~86로 저장한다. 세로로 긴 원문은 얼굴이 들어오게 3:2로 잘라 쓴다(`i24.jpg`).
- 전체 파일 수: 63개 (미니앱 한도 80개), 합계 5.5MB (한도 30MB). 새 글 1편당 1파일이 늘어나므로 20편쯤 더 쌓이면 오래된 썸네일을 합치거나 `webp`로 줄인다.
- 개발용 스크린샷·미리보기·미사용 배너는 `dominic-studio/personal-site-preview/`로 옮겨 두었다(사이트 폴더에 두면 미니앱 파일 한도를 잡아먹는다).

## 수정 후 다시 올리는 방법

```bash
cd dominic-studio
cp personal-site/index.html personal-site-repo/
rsync -a --delete personal-site/assets/ personal-site-repo/assets/
cd personal-site-repo
git add -A && git commit -m "사이트 업데이트" && git push origin main
```

push 후 30초~1분이면 자동 반영됩니다(브랜치 배포). 캐시가 남으면 `?v=2` 같은 쿼리로 확인.

## 알아둘 점

- 이 계정의 GitHub 연동은 GitHub App 설치 토큰이라 **저장소 생성·Pages 활성화·워크플로 파일 push 권한이 없습니다** (`Resource not accessible by integration`). 사이트 파일 push는 정상 동작.
  → 새 저장소가 필요하거나 Pages를 껐다 켜야 할 때는 사용자가 웹에서 직접 해야 합니다.
- Pages 무료 플랜은 공개 저장소만 지원합니다.
- 푸터의 구독 이메일 폼은 백엔드가 없어 실제로 전송되지 않습니다. 필요하면 RSS 링크 안내로 바꾸거나 외부 폼 서비스에 연결해야 합니다.
