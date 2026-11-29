# Gemini 3D Roblox Model Maker (Serverless)

백엔드 서버 없이 브라우저에서 바로 실행되는 **GitHub Pages 호환 정적 웹앱**입니다.
각자 본인의 **Gemini API Key**를 입력해 저폴리곤 3D 모델을 생성하고, 3D 뷰어로 확인한 뒤 `.glb` 파일로 다운로드할 수 있습니다.

## 특징
- **서버 불필요:** HTML + ES Module JS로만 구성되어 있어 GitHub Pages에 그대로 올려서 바로 열 수 있습니다.
- **키 비저장 기본값:** 입력한 Gemini API Key는 기본적으로 현재 브라우저 메모리에서만 쓰이며, 원할 때만 체크박스로 `localStorage`에 임시 저장할 수 있습니다.

## Roblox에 가져오는 방법
1. 웹 화면에서 3D 모델을 생성하고 `roblox-model.glb`를 다운로드합니다.
2. Roblox Studio에서 **Avatar / Model Importer(3D Importer)**로 `.glb` 파일을 불러오거나, 본인 Roblox Open Cloud API 키(`assets` / `asset:write`)를 쓰는 별도 스크립트/툴로 업로드합니다.
   - *(브라우저에서 `apis.roblox.com`을 직접 호출하면 CORS 차단 정책으로 막히기 때문에 서버리스 웹에서는 `.glb` 내보내기까지 담당합니다.)*

## GitHub Pages 배포 방법
1. 저장소에 `index.html`과 `README.md`를 푸시합니다.
2. GitHub 저장소 **Settings → Pages**에서 Branch를 `main`(또는 사용 중인 브랜치), 폴더를 `/ (root)`로 설정합니다.
