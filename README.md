# ZEROBEOM INVENTORY

개인 재테크 도구 관리대장. `index.html` 하나로 동작하는 정적 페이지입니다.

## GitHub Pages에 등록하는 방법

1. GitHub에서 새 저장소 생성
   - Repository name: `zerobeom-inventory` (원하는 이름으로 변경 가능)
   - Public으로 설정
   - README 추가 여부는 상관없음 (이미 있음)

2. 이 폴더의 `index.html`을 저장소에 업로드
   - 저장소 페이지 → `Add file` → `Upload files` → `index.html` 드래그 앤 드롭 → `Commit changes`
   - 또는 git 사용 시:
     ```
     git clone https://github.com/zerobeom/zerobeom-inventory.git
     cd zerobeom-inventory
     cp /path/to/index.html .
     git add index.html
     git commit -m "add inventory page"
     git push
     ```

3. GitHub Pages 활성화
   - 저장소 → `Settings` → `Pages`
   - `Source`: `Deploy from a branch`
   - `Branch`: `main` / `(root)` 선택 → `Save`
   - 1~2분 후 아래 주소에서 접속 가능:
     ```
     https://zerobeom.github.io/zerobeom-inventory/
     ```

## 사이트 추가하는 법

새 재테크 사이트가 생기면 `index.html` 안의 `.ledger` 영역에 아래 블록을 복사해서 추가하세요.

```html
<a class="row" href="https://zerobeom.github.io/새사이트/" target="_blank" rel="noopener">
  <span class="no">04</span>
  <span class="info">
    <div class="name">사이트 이름</div>
    <div class="desc">한 줄 설명</div>
  </span>
  <span class="status"><span class="dot" style="width:6px;height:6px;"></span>LIVE</span>
  <span class="arrow">→</span>
  <svg class="sparkline" width="70" height="24" viewBox="0 0 70 24">
    <polyline points="0,18 10,15 20,17 30,10 40,12 50,5 60,7 70,2" fill="none" stroke="#1AA35C" stroke-width="2"/>
  </svg>
</a>
```

번호(`01`, `02`...)와 하단 `3 HOLDINGS TRACKED` 숫자만 맞춰주면 됩니다.
