# 청년항공 드론 필기 CBT — 무료 웹사이트 배포 방법

이 폴더를 Netlify 또는 GitHub Pages에 그대로 올리면 바로 사이트가 됩니다.

| 파일 | 설명 |
|---|---|
| `index.html` | CBT 전체(500문항·채점·해설·오답노트·배너)가 들어 있는 단일 파일 — 상화님이 올려 주신 원본 그대로 |
| `netlify.toml` | Netlify 설정(보안 헤더, `/* → /index.html 200` 리다이렉트) |
| `.nojekyll` | GitHub Pages용 빈 파일 |
| `README_배포방법.md` | 이 안내문 (배포 후 지워도 됩니다) |

---

## 방법 1 — Netlify Drop (가장 빠름, 1분)

1. <https://app.netlify.com/drop> 을 엽니다. 미리 무료 계정으로 로그인해 두면 다음 단계가 수월합니다(Google·GitHub·이메일 가입 가능).
2. 이 `cheongnyeon-cbt-site` 폴더(또는 `cheongnyeon-cbt-site-deploy.zip`)를 화면의 Drop 영역에 끌어다 놓습니다.
3. 잠시 뒤 `https://○○○○.netlify.app` 주소가 나오면 눌러서 확인합니다.
4. 로그인 없이 올렸다면 **1시간 안에** 무료 계정으로 사이트를 Claim(소유권 확인)해야 공개·유지됩니다. 가입 직후 새 팀은 프로젝트가 비공개로 시작하므로, 사이트 화면에서 **Make public**을 눌러 공개로 바꿔 주세요.
5. 수정한 새 버전을 올릴 때는 같은 사이트의 **Deploys** 화면에 폴더를 다시 끌어다 놓으면 같은 주소로 갱신됩니다.

---

## 방법 2 — GitHub Pages (GitHub 무료 계정)

1. <https://github.com> 로그인 → **New repository** → 이름 예: `cheongnyeon-cbt` → **Public** → **Create repository**.
2. **Add file → Upload files** 로 이 폴더의 `index.html`, `netlify.toml` 을 끌어다 놓고 **Commit changes**.
3. `.nojekyll` 은 **Add file → Create new file** 에서 파일 이름을 `.nojekyll` 로 쓰고 내용은 비운 채 Commit 합니다(맥에서 숨김 파일이 끌어다 놓기로 안 올라갈 때 이 방법이 확실합니다).
4. **Settings → Pages → Source: Deploy from a branch** → Branch: `main` / `/ (root)` → **Save**.
5. 1~3분 뒤 `https://<깃허브아이디>.github.io/<저장소이름>/` 에서 열립니다.
   예: `https://parksanghwa89.github.io/cheongnyeon-cbt/`
6. 새 버전은 같은 저장소에 `index.html` 을 다시 업로드해 덮어쓰면 됩니다.

---

## 나중에 내 도메인 연결하기 (예: `cbt.청년항공.kr`)

도메인 자체는 별도로 구매해야 합니다(가비아·카페24 등, `.kr`·`.com` 연 수만 원대). 이미 가진 도메인이 있으면 무료로 연결됩니다.

- **Netlify**: 사이트 → **Domain management → Add a domain** → 도메인 입력 → 안내에 따라 도메인 업체 DNS에서 CNAME 또는 네임서버 설정 → HTTPS 인증서 자동 발급(무료).
- **GitHub Pages**: 저장소 → **Settings → Pages → Custom domain** 에 도메인 입력 → 도메인 업체 DNS에 CNAME(`<깃허브아이디>.github.io`) 추가 → **Enforce HTTPS** 켜기.

---

## 참고

- 문항 데이터(500문항)와 배너 이미지 2종이 모두 `index.html` 안에 들어 있어, 배포 후 따로 챙길 파일은 없습니다. 수강생의 오답노트·북마크·점수 기록은 각자 브라우저에 저장됩니다.
- 배너 클릭 이동 주소는 `index.html` 안 `AD_CONFIG` 의 `banners.*.url` 입니다(현재 두 배너 모두 `tel:01084485815`).
- `index.html` 의 소셜 공유 썸네일(`og:image`·`twitter:image`)은 `assets/og-image.png`(1200×630 PNG)를 절대 URL(`https://danfpv.github.io/uavdrone.2019/assets/og-image.png`)로 가리킵니다. 이미 카카오톡 등에 링크를 공유한 적이 있으면, 카카오 개발자 도구의 공유 디버거에서 캐시를 초기화하면 새 썸네일이 바로 보입니다.
