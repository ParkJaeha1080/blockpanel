# BlockPanel

캘린더 사이트 스타일의 데스크톱 UI를 적용한 Minecraft 서버 관리 패널입니다. Windows와 모바일 브라우저를 지원하며, Node.js 백엔드에서 Minecraft Java 서버 프로세스를 관리합니다.

## 설치
1. Node.js 20 이상과 Minecraft 서버에 맞는 Java를 설치합니다.
2. `npm install`을 실행합니다.
3. `.env.example`을 `.env`로 복사하고 관리자 비밀번호 해시, 세션 비밀키, 서버 폴더/JAR 경로를 설정합니다.
4. `npm start` 실행 후 `http://127.0.0.1:3000`에 접속합니다.

비밀번호 해시 생성:
```bash
node -e "console.log(require('bcryptjs').hashSync('원하는-비밀번호', 12))"
```

## 기능
- 로그인 및 세션 인증
- 대시보드, 콘솔, 플레이어, 파일 목록, 설정, DuckDNS 독립 창
- 창 드래그 이동, 크기 조절, 최소화/최대화/닫기
- Minecraft 서버 시작/정상 종료/재시작, 콘솔 명령 전송
- DuckDNS 5분 주기 IP 갱신 및 수동 갱신

## DuckDNS
`.env`에 `DUCKDNS_DOMAIN`(서브도메인만)과 `DUCKDNS_TOKEN`을 설정합니다. DuckDNS는 DNS 갱신만 담당하며 포트 포워딩과 HTTPS를 대신 설정하지 않습니다. 외부 공개는 HTTPS 리버스 프록시를 권장하며 패널 포트 3000을 인터넷에 직접 노출하지 마세요.

## 보안
`.env`, DuckDNS 토큰, Minecraft 월드 파일은 커밋하지 마세요. `.gitignore`에서 `.env`와 `minecraft/`를 제외합니다. 기본 파일 브라우저는 목록 조회만 지원합니다.

Paper/Purpur/Spigot/Vanilla는 지정한 실행 JAR로 실행할 수 있습니다. Fabric/Forge는 설치 방식에 따라 별도 실행 인자가 필요할 수 있습니다.
