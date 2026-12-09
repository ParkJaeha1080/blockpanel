# BlockPanel

캘린더 사이트 스타일의 데스크톱 UI를 적용한 Minecraft 서버 관리 패널입니다. Windows와 모바일 브라우저를 지원하며 Node.js 백엔드에서 Minecraft Java 서버 프로세스를 관리합니다.

## 설치
1. Node.js 20 이상과 서버 버전에 맞는 Java를 설치합니다.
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
- Minecraft Java 서버 시작/정상 종료/재시작 및 콘솔 명령 전송
- DuckDNS 5분 주기 IP 갱신 및 수동 갱신

## Java + Bedrock 크로스플레이 (GeyserMC)
Geyser는 별도의 Bedrock Dedicated Server를 실행하는 방식이 아니라 Paper 서버의 플러그인으로 실행합니다.

1. GeyserMC 공식 설치 안내에서 Paper/Spigot용 `Geyser-Spigot.jar`를 받아 `MC_SERVER_DIR/plugins/`에 넣고 Paper를 재시작합니다.
2. Paper 26.3 서버는 현재 Geyser 안내의 Java 버전과 맞으므로, 다른 버전의 클라이언트를 지원해야 하는 경우가 아니라면 ViaVersion을 추가할 필요가 없습니다.
3. `plugins/Geyser-Spigot/config.yml`의 `bedrock.port`를 `19132`로 설정합니다.
4. Geyser의 Bedrock 포트 `19132`를 서버 방화벽과 공유기에서 **TCP와 UDP 모두** 허용/포워딩합니다. Geyser 최신 NetherNet 연결은 TCP와 UDP를 모두 사용합니다.
5. Java 서버 포트는 기본 `25565/TCP`를 사용합니다.

접속 주소 예시 (DuckDNS 도메인이 `example.duckdns.org`인 경우):
- Java: `example.duckdns.org:25565`
- Bedrock: 주소 `example.duckdns.org`, 포트 `19132`

DuckDNS는 두 연결에 동일한 공인 IP를 가리키는 도메인을 제공할 뿐 포트를 열어주지는 않습니다. 별도의 Bedrock 서브도메인은 필요하지 않습니다. 공유기/호스팅 업체에서 해당 TCP/UDP 포트를 외부에 공개할 수 있어야 합니다. 포트 개방이 불가능한 환경은 UDP를 지원하는 터널 방식이 필요합니다.

Bedrock 플레이어가 Java Edition 계정 없이 접속하도록 하려면 Floodgate를 추가로 설치하고 Geyser의 인증 설정을 맞춥니다. Floodgate는 선택 사항입니다.

공식 안내: https://geysermc.org/wiki/geyser/setup/


## Android Termux (Galaxy Note20 Ultra 등)

이 프로젝트는 Termux에서 Node.js로 실행할 수 있습니다. Minecraft 서버와 패널을 같은 Android 기기에서 실행하는 구성입니다.

1. Termux에서 패키지를 갱신하고 Node.js, Java 21, Git을 설치합니다.
   ```bash
   pkg update && pkg upgrade -y
   pkg install nodejs-lts openjdk-21 git -y
   ```
2. 저장소를 내려받고 의존성을 설치합니다.
   ```bash
   git clone https://github.com/ParkJaeha1080/blockpanel.git
   cd blockpanel
   npm install
   cp .env.example .env
   ```
3. `.env`를 편집해 관리자 비밀번호 해시, 세션 비밀키, 서버 경로를 설정합니다. Paper JAR은 `MC_SERVER_DIR`에 둡니다.
4. Geyser-Spigot 플러그인 JAR은 Paper 서버 폴더의 `plugins/`에 넣고 Paper를 한 번 실행해 설정 파일을 생성한 다음, `plugins/Geyser-Spigot/config.yml`에서 Bedrock 포트를 `19132`로 맞춥니다.
5. 패널을 실행합니다.
   ```bash
   npm start
   ```
   같은 폰의 브라우저에서 `http://127.0.0.1:3000`으로 접속합니다.

다른 기기에서 같은 Wi-Fi로 패널을 열어야 할 때만 `.env`의 `HOST=0.0.0.0`으로 바꾸고, Note20 Ultra의 사설 IP 주소와 3000 포트를 사용합니다. 이 설정은 같은 로컬 네트워크에 패널을 공개하므로 신뢰하는 네트워크에서만 사용하세요. 인터넷에 패널 포트 3000을 직접 포워딩하지 마세요.

Android는 백그라운드 프로세스를 종료하거나 절전 상태로 만들 수 있습니다. Termux의 배터리 사용을 제한하지 않도록 설정하고, 서버 운영 중에는 기기 발열과 배터리 상태를 확인하세요. 장시간 운영 안정성은 전용 서버보다 낮을 수 있습니다.

**중요:** Geyser는 Paper의 플러그인으로 실행되므로 별도의 Bedrock Dedicated Server 실행 파일이 필요하지 않습니다. DuckDNS는 도메인과 IP를 연결할 뿐이며, 외부 Bedrock 접속에는 공유기에서 Geyser 포트의 TCP/UDP 전달이 별도로 필요합니다.

## DuckDNS
`.env`에 `DUCKDNS_DOMAIN`(서브도메인만)과 `DUCKDNS_TOKEN`을 설정합니다. DuckDNS는 DNS 갱신만 담당하며 포트 포워딩과 HTTPS를 대신 설정하지 않습니다. 외부 공개는 HTTPS 리버스 프록시를 권장하며 패널 포트 3000을 인터넷에 직접 노출하지 마세요.

## 보안
`.env`, DuckDNS 토큰, Minecraft 월드 파일은 커밋하지 마세요. `.gitignore`에서 `.env`와 `minecraft/`를 제외합니다. 기본 파일 브라우저는 목록 조회만 지원합니다.

Paper/Purpur/Spigot/Vanilla는 지정한 실행 JAR로 실행할 수 있습니다. Fabric/Forge는 설치 방식에 따라 별도 실행 인자가 필요할 수 있습니다.
