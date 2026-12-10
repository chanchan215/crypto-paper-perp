# crypto-paper-perp — 3분 배포 안내

앱 파일(`index.html`)은 이미 완성되어 브라우저에서 검증까지 끝났습니다.
GitHub 연결(Pickle)에는 **저장소 생성 권한이 없어서**(`Resource not accessible by integration`)
마지막 두 단계만 직접 해 주시면 됩니다.

---

## 방법 A — 저장소 만들고 파일 올리기 (추천, 3분)

1. **저장소 만들기** (Public, README 없이)
   https://github.com/new?name=crypto-paper-perp&visibility=public

   - Repository name: `crypto-paper-perp` (자동 입력됨)
   - Public 선택 → **Create repository**

2. **파일 올리기**
   https://github.com/chanchan215/crypto-paper-perp/upload/main

   - 이 폴더의 `index.html` 을 끌어다 놓기
     (같이 보낸 `crypto-paper-perp.zip` 을 풀면 `index.html`, `README.md` 가 들어 있습니다)
   - 아래 **Commit changes**

3. **GitHub Pages 켜기**
   https://github.com/chanchan215/crypto-paper-perp/settings/pages

   - Source: **Deploy from a branch**
   - Branch: **main** / **/ (root)** → **Save**

4. 1~2분 뒤 아래 주소가 열립니다.
   **https://chanchan215.github.io/crypto-paper-perp/**

---

## 방법 B — 저장소만 만들고 피클에게 맡기기

1. 위 1번만 해서 **빈 저장소**를 만듭니다.
2. 피클에게 "저장소 만들었어"라고 한마디 하면, 피클이
   `index.html` 커밋·푸시와 GitHub Pages 설정을 이어서 처리합니다.
   (이때 저장소가 Pickle GitHub 연결 범위에 들어 있어야 합니다:
   https://github.com/apps/pickle/installations/new 에서 `crypto-paper-perp` 추가)

---

## 방법 C — 피클 GitHub 연결 권한 바꾸기

피클 앱 → 설정 → GitHub 연결에서 **코드 쓰기/저장소 생성** 권한을 켜 주시면
피클이 저장소 생성부터 배포까지 한 번에 끝냅니다.

---

## 확인 방법

- 페이지가 열리면 상단에 `BTCUSDT Perp` 와 실시간 가격이 보입니다.
- `Open long 10x` 로 진입 → Positions 탭에 포지션이 생기면 정상입니다.
- 계좌는 브라우저마다 따로 생기고, 우측 상단 `⋮` → 시드 초기화로 $10,000 리셋됩니다.
