# Vercel 배포 방법

## 가장 간단한 방법

1. 이 ZIP 파일의 압축을 풉니다. ZIP 파일 자체를 저장소에 올리면 안 됩니다.
2. `index.html`, `styles.css`, `app.js`, `vercel.json`이 GitHub 저장소의 최상위에 보이도록 올립니다.
3. Vercel에 로그인한 뒤 해당 GitHub 저장소를 새 프로젝트로 연결합니다.
4. Framework Preset은 `Other`, Build Command는 비워 두고 배포합니다.

## 포함 파일

- `index.html`: 메인 화면
- `styles.css`: 화면 디자인
- `app.js`: 행사 등록·중복 검사·저장·엑셀 기능
- `vercel.json`: 첫 화면 연결 설정

## 데이터 저장 안내

행사 데이터는 사용 중인 브라우저의 로컬 저장소에 저장됩니다. 따라서 다른 사람이나 다른 기기와 데이터가 자동 공유되지는 않습니다. 공유 데이터가 필요하면 각 사용자가 JSON 또는 엑셀 파일로 내보내고 가져올 수 있습니다.

엑셀 기능은 SheetJS CDN을 사용하므로 인터넷 연결이 필요합니다.
