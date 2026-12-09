# 릴리스 노트

## v0.2.10 (2026-12-09)

외부 검토에서 나온 대화형 입력 문제를 고친 릴리스입니다. `q`가 질문마다 다르게 동작하고, 잘못된 경로를 넣으면 처음부터 다시 실행해야 했습니다.

### 수정

- `q`(`quit`)와 `h`(`help`)가 번호 질문에서만 동작하던 문제. 포트 질문에서는 잘못된 포트로, 계정 질문에서는 `q`라는 계정으로, Credential 질문에서는 틀린 답으로 처리됐습니다. 이제 모든 질문에서 `q`는 `Bye!`와 종료 코드 0, `h`는 그 질문의 안내입니다. 첫 질문 앞에 `(q: quit, h: help)`를 한 번 출력합니다.
- `POST`, `JK`: 없는 엔진이나 홈 디렉터리를 넣으면 종료 코드 1로 끝나던 문제. 이제 `LENA Engine directory not found: <경로>`(홈이면 `Home`)를 출력하고 그 질문을 다시 묻습니다. 입력이 끝나면 이전처럼 종료 코드 1입니다.
- `POST`, `JK`: Credential이 틀리면 이유 없이 종료 코드 1로 끝나던 문제. 이제 `Wrong Credential.`을 출력하고 다시 묻습니다.
- 경로를 따옴표째 붙여넣으면 따옴표까지 경로로 보던 문제. 이제 답 전체를 감싼 따옴표 한 쌍을 뗍니다.
- `PRE`: 첫 포트 질문에도 빈 줄로 넘어갈 수 있는데 `(Enter to finish)`가 두 번째부터 보이던 문제. 이제 모든 포트 질문에 붙습니다.

### 기타

- 테스트를 286건으로 늘렸습니다. Linux 컨테이너의 Java 17(eclipse-temurin)과 Java 7(Zulu 1.7.0_352)에서 통과했습니다.

## v0.2.9 (2026-12-09)

질문하는 방식을 aloft, appscan과 같은 규칙으로 맞춘 릴리스입니다.

### 변경

- 번호를 고르는 질문(대상 호스트 종류, Java 버전)이 범위와 기본값을 보여줍니다. 예: `Select Java version (1-3) [2]: `. Enter를 누르면 기본값을 씁니다. 대상 호스트 종류에는 기본값이 없습니다.
- 범위 밖이거나 숫자가 아닌 답은 이유를 알려주고 다시 묻습니다. 이전에는 `Selection error !`만 출력하고 다음 단계로 넘어갔습니다.
- 번호를 고르는 질문에서 `h`(`help`)는 선택지를 다시 보여주고, `q`(`quit`)는 `Bye!`를 출력하고 종료 코드 0으로 끝냅니다.
- 계정 이름, 엔진 디렉터리처럼 꼭 필요한 답을 비워 두면 다시 묻습니다.
- 질문 끝은 `: `(콜론 앞에 공백 없음)로 통일했습니다. 포트 질문의 `[1]`은 기본값처럼 보여서 `Port 1`로 바꾸고, 두 번째부터 `(Enter to finish)`를 붙입니다.
- 잘못된 포트 번호의 안내를 `Type a port number from 1 to 65535, or press Enter to finish.`로 바꿨습니다. 숫자가 아닌 답도 이제 안내합니다.

### 추가

- `PRE`: `/engn001/lena`(WEB은 `/engn001/lenaw`)의 소유자가 root가 아니면 계정 이름의 기본값으로 보여줍니다.
- `POST`, `JK`: `/engn001` 아래 `lena`로 시작하고 `servers`가 있는 디렉터리가 하나뿐이면 엔진 디렉터리의 기본값으로 보여줍니다. 둘 이상이면 기본값을 주지 않습니다. 홈 디렉터리는 엔진 디렉터리가 기본값입니다.

### 기타

- 테스트를 261건으로 늘렸습니다. Linux 컨테이너의 Java 17(eclipse-temurin)과 Java 7(Zulu 1.7.0_352)에서 통과했습니다.

## v0.2.8 (2026-12-03)

외부 검토에서 나온 문제를 고친 릴리스입니다.

### 수정

- `PRE`: Java 디렉터리에 파일만 있어도 `[OK]`로 표시하던 문제. 이제 `bin/java -fullversion`을 실행해 종료 코드와 버전을 확인합니다. `bin/java`가 없거나 실행이 실패하면 `[FAIL]`입니다. 버전이 선택한 버전보다 낮아도 `[FAIL]`입니다(예: 1.8 디렉터리에 1.7). `-v 130`이면 실제 버전이 1.8 미만일 때도 `[FAIL]`입니다.
- `POST`, `JK`: 상위 디렉터리 이름 때문에 제품 버전이 바뀌던 문제. `backup-1.1/lena_1348`이 1.1로 판별됐습니다. 이제 경로의 마지막 부분부터 확인합니다. `-v`가 있으면 그 값이 우선합니다.
- `POST`, `JK`: 없는 홈 디렉터리를 넣어도 종료 코드 0으로 끝나던 문제. 이제 표준 오류에 경로와 이유를 쓰고 종료 코드 1로 끝납니다.
- `PRE -v 130`: 계산한 웹 서버 포트가 65535를 넘으면 그 행이 빠지던 문제. 이제 포트 이름과 계산한 값을 `[FAIL]`로 표시합니다.

### 기타

- `tests/run-tests.sh`가 jar가 있으면 빌드를 건너뛰던 문제. 이제 항상 현재 소스로 빌드합니다. `--version` 출력은 `VERSION` 파일 값과 한 줄 전체를 비교합니다.
- Java 점검 테스트는 버전을 고정해 출력하는 가짜 `bin/java`를 써서 이미지의 Java와 상관없이 같은 결과가 나옵니다.
- 테스트를 240건으로 늘렸습니다. Linux 컨테이너의 Java 17(eclipse-temurin)과 Java 7(Zulu 1.7.0_352)에서 통과했습니다.

## v0.2.7 (2026-12-03)

LENA 1.3.4.8 실서버의 디렉터리와 `env.sh`를 보고 맞춘 릴리스입니다.

### 수정

- `POST`: 엔진 디렉터리 이름에서 버전을 읽지 못하던 문제. 실서버는 `/engn001/lena/lena_1348`처럼 `1.3` 없이 숫자만 붙어 있어 1.2로 처리됐습니다. 이제 `1.3` 같은 표기가 없으면 `_1348`, `-13`처럼 숫자로 시작하는 부분에서 버전을 읽습니다. 그래도 없으면 이전처럼 1.2로 처리하고, `-v`를 주면 그 값을 씁니다.

### 추가

- `PRE -v 130`: 웹 서버 HTTP 포트마다 `env.sh`의 규칙으로 정해지는 포트를 함께 확인합니다. HTTPS(HTTP + 363), Staging HTTP(HTTP + 10000), Staging SSL(HTTPS + 10000), vela(HTTP + 22)입니다.

### 기타

- 테스트를 226건으로 늘렸습니다. Linux 컨테이너의 Java 17(eclipse-temurin)과 Java 7(Zulu 1.7.0_352)에서 통과했습니다.

## v0.2.6 (2026-12-03)

mod_proxy로 WAS와 연동한 웹 서버를 읽는 릴리스입니다. LENA 1.3 매뉴얼의 Connector 설정에는 JK와 함께 Proxy(mod_proxy) 방식이 있습니다.

### 추가

- `POST`: `WAS Plugin - Proxy`. `httpd.conf`와 거기서 `Include`한 파일에서 `<Proxy balancer://...>`, `BalancerMember`, `ProxySet`, `ProxyPass`, `ProxyPassMatch`를 읽어 로드밸런서마다 URI, 설정, 멤버와 접속 상태(`ALIVE`, `DOWN`, `ERROR`), `ttl`, `route`를 출력합니다. `<Location>` 안의 `ProxyPass`, 균형기 이름을 붙인 `BalancerMember`, `ProxySet`도 읽고, `ProxyPass <경로> !` 제외 규칙은 건너뜁니다. 로드밸런서 없이 WAS 주소로 바로 보내는 `ProxyPass`도 출력합니다.
- `POST -m PM`: `Proxy - Members Without ttl`. `ttl`이 없으면 연결을 제한 없이 재사용해, 방화벽이나 L4가 유휴 연결을 끊을 때 간헐적인 502 오류가 납니다.

### 수정

- `POST`: `conf/extra/vhost`가 없는 웹 서버에 앞 서버의 가상 호스트 목록이 나오던 문제.

### 기타

- `tests/data/lena13-home`에 mod_proxy 연동 웹 서버(`webp`)를 추가했습니다.
- 테스트를 216건으로 늘렸습니다. Linux 컨테이너의 Java 17(eclipse-temurin)과 Java 7(Zulu 1.7.0_352)에서 통과했습니다.

## v0.2.5 (2026-12-03)

파일 이름과 팩토리 이름을 가정하지 않고 설정에서 읽게 한 릴리스입니다. LENA 1.3 매뉴얼에 이 이름들이 없어서, 이름이 달라도 동작하도록 바꿨습니다.

### 변경

- `POST`: 웹 서버의 `httpd.conf`와 거기서 `Include`, `IncludeOptional`한 파일(와일드카드 포함)을 따라가 `JkWorkersFile`, `JkMountFile`, `JkMount`, `JkLogLevel`을 읽습니다. 경로의 `${INSTALL_PATH}` 같은 변수는 `env.sh` 값으로 바꾸고, 상대 경로는 서버 디렉터리 기준으로 찾습니다. 지시어가 없으면 이전처럼 `conf/extra/workers.properties`, `uriworkermap_<서버>.properties`, `httpd-jk.conf`를 읽습니다.
- `POST -m PM`: 읽은 워커 파일을 `JK - Workers File` 행에 출력합니다.
- `POST`: 데이터소스를 팩토리 이름이 아니라 `type`(`javax.sql.DataSource`, `javax.sql.XADataSource`)으로 셉니다. ARGO 풀 팩토리도 그대로 셉니다. 데이터소스마다 `Factory` 행을 출력합니다.
- `POST`: `maxActive`가 없으면 `maxTotal`(Tomcat 8 이상의 DBCP 2)을 Max Active로 출력합니다.
- `POST`: URI 매핑 파일의 빈 줄과 `#` 주석을 건너뜁니다.

### 기타

- 파일 이름과 팩토리가 다른 1.3 형태의 샘플(`tests/data/lena13-home`)을 추가했습니다. v0.2.4는 이 샘플에서 데이터소스 0개, JK 워커 없음으로 나옵니다.
- 테스트를 199건으로 늘렸습니다. Linux 컨테이너의 Java 17(eclipse-temurin)과 Java 7(Zulu 1.7.0_352)에서 통과했습니다.

## v0.2.4 (2026-12-02)

LENA 1.3.4.8 매뉴얼(docs.lenalab.org)의 설치 요구사항을 설치 전 점검에 넣은 릴리스입니다.

### 추가

- `PRE`: `[ Checking system resources ]`. CPU 2코어, 메모리 4GB, 설치 위치(`/engn001`)의 여유 공간 10GB 이상인지 확인합니다 (매뉴얼 부록 10.1).
- `PRE`: 입력한 계정의 max user processes(nproc)와 open files(nofile)가 8192 이상인지 확인합니다 (매뉴얼 부록 10.7). 계정의 `.bash_profile`, `.profile`에 있는 `ulimit`을 먼저 보고, 없으면 `/etc/security/limits.conf`와 `limits.d/*.conf`를 봅니다.
- `PRE -v 130`: Node Agent 포트(WAS 16800, WEB 16900)를 열 수 있는지 확인합니다.
- `PRE -v 130`: Java 기본 선택이 1.8이고, 1.6이나 1.7을 고르면 `[FAIL]`을 출력합니다. LENA 1.3은 JDK 1.8 이상이 필요합니다.

### 기타

- 테스트를 182건으로 늘렸습니다. Linux 컨테이너의 Java 17(eclipse-temurin)과 Java 7(Zulu 1.7.0_352)에서 통과했습니다.

## v0.2.3 (2026-12-02)

LENA 1.3 입력을 받고, 설치 전 점검에 계정 확인을 더한 릴리스입니다.

### 변경

- `-v 130`을 받습니다. `-v`가 없으면 엔진 디렉터리 경로의 `1.3`으로도 버전을 정합니다. 1.3은 1.2와 같은 규칙(`/engn001/lena`, `lena-core-*.jar`, `agent.conf`, `manager.conf`)으로 읽습니다.
- `POST`: 1.3은 Manager의 `manager.conf`가 `conf/`에 없으면 `repository/conf/`에서 찾습니다.
- `PRE`: WAS나 WEB 계정으로 `root`를 넣으면 `Dedicated account` 행에 `[FAIL]`을 출력합니다. LENA 문서는 전용 계정을 권장하고, WAS는 root로 실행할 수 없습니다.

### 알려진 제한

- 실제 LENA 1.3 설치본으로는 확인하지 못했습니다. 1.3에서 바뀐 웹 서버 설정 파일 구성과 데이터소스 팩토리 이름은 반영하지 않았습니다.

### 기타

- 테스트를 166건으로 늘렸습니다. Linux 컨테이너의 Java 17(eclipse-temurin)과 Java 7(Zulu 1.7.0_352)에서 통과했습니다.

## v0.2.2 (2026-12-01)

코드 검토에서 나온 결함 6건을 고친 릴리스입니다.

### 보안

- `POST`, `JK`: 서버 디렉터리 이름을 셸 명령에 그대로 넣어, 작은따옴표나 `$( )`가 든 이름으로 임의 명령이 실행되던 문제. 프로세스 목록(`ps -ef`)을 셸 없이 실행하고 이름 비교는 Java에서 합니다. WAS 라이브러리 버전 확인과 Java 버전 확인도 셸을 거치지 않습니다.

### 수정

- 외부 명령이 오류 출력을 많이 쓰면 서로 기다리며 멈추던 문제. 오류 출력을 따로 버리고, 명령마다 실행 제한 시간(30초, `-Dlenacheck.command.timeout=초`로 변경)을 둡니다.
- `POST`: 주석 처리한 `<Resource>`를 데이터소스로 세던 문제. `server.xml`과 `context.xml`을 XML 파서로 읽습니다. 외부 DTD와 엔티티는 열지 않습니다. XML로 읽을 수 없는 파일은 한 줄로 알리고 계속 진행합니다.
- `POST`: `<!-- Define an AJP 1.3 Connector on port 8009 -->` 주석이 없으면 AJP 설정을 읽지 못하던 문제. `protocol` 속성에 AJP가 들어 있는 첫 Connector를 읽습니다.
- `POST`: `env.sh`가 있는 서버가 하나라도 있으면 `env.sh`가 없는 서버가 보고서에서 빠지던 문제. 두 종류를 모두 출력합니다.
- `PRE`: WAS HTTP 포트로 71 이하를 넣으면 AJP 포트(HTTP 포트 - 71) 계산에서 예외로 끝나던 문제. 안내 후 다시 입력받습니다. 범위를 벗어난 포트도 안내합니다.

### 기타

- 테스트를 157건으로 늘렸습니다. Linux 컨테이너의 Java 17(eclipse-temurin)과 Java 7(Zulu 1.7.0_352)에서 통과했습니다. 새 테스트가 v0.2.1 jar에서는 실패하는 것을 확인했습니다.

## v0.2.1 (2026-12-01)

서버가 여러 대인 구성, Manager가 있는 구성, rpm 기반 이미지, `ps`가 없는 환경으로 검증 범위를 넓히면서 찾은 오류를 고친 릴리스입니다.

### 수정

- `POST`: 데이터소스가 `server.xml`과 `context.xml` 양쪽에 있으면 일부가 덮어써져 빠지던 문제. `context.xml`에만 있을 때 아예 출력되지 않던 문제. 10개 이상일 때 순서가 어긋나 빠지던 문제.
- `POST`: `<Resource>`를 속성마다 줄을 바꿔 쓴 경우 데이터소스 값을 읽지 못하던 문제.
- `POST`: AJP 커넥터의 마지막 줄에 `maxThreads`, `connectionTimeout`, `URIEncoding`, `tcpNoDelay` 중 하나가 있으면 그 뒤의 `server.xml`을 읽지 않아 StuckThreadDetectionValve 값이 빠지던 문제. 커넥터를 한 줄로 쓴 경우 첫 속성만 읽던 문제.
- `POST`: `ps` 명령이 없는 환경에서 내려가 있는 WAS와 웹 서버를 `ALIVE`로 표시하던 문제. 명령의 오류 메시지를 결과로 읽던 것이 원인이며, 이제 표준 출력만 읽고 `ps`가 없으면 안내 줄을 출력합니다.
- `PRE`: 사용 중인 포트의 상태를 찾을 때 `:80`이 `:8080`에도 걸리던 문제. `netstat`이 없으면 `ss`를 씁니다.

### 변경

- `POST`: 데이터소스마다 `Defined In` 행(`server.xml` 또는 `context.xml`)을 출력합니다.
- `POST`: JK 워커가 하나뿐인 로드밸런서도 워커의 접속 상태(`ALIVE`, `DOWN`, `ERROR`)를 표시합니다.

### 기타

- 테스트를 137건으로 늘렸습니다. Linux 컨테이너의 Java 17(eclipse-temurin)과 Java 7(Zulu 1.7.0_352)에서 통과했습니다.
- `rpm`, `netstat`, `ss`, `iptables`가 있는 환경은 amazoncorretto:8 이미지에 패키지를 설치해 수동으로 확인했습니다.

## v0.2.0 (2026-12-01)

복원한 소스의 오류를 고치고 패키지 이름을 바꾼 릴리스입니다.

### 변경

- 패키지 이름을 `check.lena`에서 `io.sarc.lenacheck`로 바꿨습니다.
- `-h`, `--help`, `-V`, `--version`을 추가했습니다.
- 모드 없이 옵션만 주면(`java -jar lena-check.jar -v 110`) `PRE`로 실행합니다. 이전에는 아무것도 하지 않고 끝났습니다.
- 알 수 없는 모드, 값이 없는 `-v`와 `-m`, `100`, `110`, `120`이 아닌 버전, `POST`와 `PM`이 아닌 보고서 종류는 메시지를 내고 종료 코드 2로 끝납니다. 이전에는 예외가 나거나 조용히 무시했습니다.
- `PORTTEST`는 접속에 실패하면 종료 코드 1로 끝납니다.
- `PRE`: 설치 디렉터리의 소유자가 입력한 계정과 다르면 `[FAIL]`로 표시합니다. 이전에는 같은 메시지를 `[OK]`로 표시했습니다.

### 수정

- `POST`, `JK`: `eth0`이 없는 서버에서 NullPointerException으로 끝나던 문제. `eth0`이 없으면 루프백이 아닌 첫 주소를 쓰고, 인터페이스 이름은 종류와 관계없이 표시합니다.
- `POST -m PM`: PM 전용 항목(AJP ConnectionTimeout, Timeout, KeepAlive, JkLogLevel 등)의 값이 모두 `null`로 나오던 문제.
- `POST`: WAS 프로세스에 `-XX:+UseCompressedOops`처럼 GC 방식이 아닌 `-XX:+Use...` 옵션이 있으면 NullPointerException으로 끝나던 문제. GC 로그 파일 이름에 점이 두 개 미만일 때의 오류도 고쳤습니다.
- `POST`: `httpd.conf`와 `env.sh`의 값이 `${NAME}/하위경로` 형태이면 빈 값으로 나오던 문제. 변수가 아닌 `LOG_HOME` 값이 빈 값으로 나오던 문제.
- `POST`: OpenJDK에서 Java Version 값이 잘못 잘리던 문제.
- `POST`: 설정 파일(`extra/*.conf`, `workers.properties`, `context.xml`)이나 `servers` 디렉터리가 없을 때 스택 트레이스가 나오던 문제. 없는 값은 `-` 또는 `unknown`으로 표시합니다.
- `POST`: 서버 이름이 다른 서버 이름의 앞부분과 같을 때(`was1`과 `was10`) 프로세스를 잘못 찾던 문제. 서버와 가상 호스트 목록을 이름순으로 정렬합니다.
- `JK`: WAS가 내려가 있으면 `worker.null...`을 출력하던 문제. 이제 실행 중이 아니라는 주석 줄을 출력합니다.
- `PRE`: `rpm`이 없는 서버에서 모든 패키지를 `[OK]`로 표시하던 문제. 이제 `[SKIP]`으로 표시합니다. WEB 패키지도 이름 앞부분이 정확히 일치할 때만 설치된 것으로 봅니다.
- `PRE`: `iptables` 명령이 없거나 권한이 없을 때 규칙 수가 1로 나오던 문제. 이제 `[SKIP]`으로 표시합니다.
- `PRE`: 호스트 종류 3(WAS/WEB 같은 계정)에서 WEB 디렉터리 소유자를 비교할 계정이 비어 있던 문제. Apache 디렉터리가 WAS 전용 호스트에서도 점검되던 문제.
- `PRE`: 루프백이 아닌 주소가 없을 때 스택 트레이스가 나오던 문제.
- 입력이 중간에 끝나면 예외 대신 메시지를 내고 종료 코드 1로 끝납니다.

### 기타

- 소스의 줄 끝을 LF로 통일했습니다.
- 테스트를 75건으로 늘렸습니다. Linux 컨테이너의 Java 17(eclipse-temurin)과 Java 7(Zulu 1.7.0_352)에서 통과했습니다.

## v0.1.0 (2026-12-01)

2017년 1월 시점의 소스(svn r1152)를 그대로 복원한 첫 릴리스입니다. 원본에는 버전 번호가 없어서 0.1.0으로 정했습니다.

- 소스 변경 없음. 위치만 `src/main/java`로 옮겼습니다.
- `build.sh` 추가: `dist/lena-check.jar`를 Java 7 클래스 파일(버전 51)로 만듭니다. 원본 Eclipse 설정은 Java 6이었지만 소스가 `java.util.Objects`를 써서 Java 7부터 동작합니다.
- `tests/run-tests.sh`와 샘플 LENA 홈(`tests/data/lena-home`) 추가.
- 확인: Linux 컨테이너의 Java 17(eclipse-temurin)과 Java 7(Zulu 1.7.0_352)에서 `PRE`, `POST`, `POST -m PM`, `JK`, `PORTTEST` 실행.

이 버전의 알려진 문제는 v0.2.0에서 고쳤습니다.
