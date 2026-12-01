# 웹 게임 배포

1. 압축을 풀고 파일 전체를 GitHub 저장소의 최상위에 올린 뒤 main 브랜치에 반영합니다.
2. 저장소의 Settings > Pages > Build and deployment에서 Source를 GitHub Actions로 지정합니다.
3. Actions 탭에서 배포가 끝나면 Pages가 알려 주는 주소로 접속합니다. 이후 main에 반영할 때마다 자동 배포됩니다.

## 다른 정적 호스팅

Netlify, Cloudflare Pages 등에는 index.html을 포함한 압축 해제 파일을 올려 배포할 수 있습니다. 사용자 도메인은 각 서비스의 도메인 안내에 따라 DNS를 연결하세요.
