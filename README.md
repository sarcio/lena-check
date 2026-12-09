# lena-check

LENA 설치 점검 도구 (v0.2.10)

LENA(WAS와 웹 서버)를 설치할 Linux 서버에서 설치 전 준비 상태를 점검하고, 설치 후에는 Manager, Node Agent, WAS, 웹 서버 설정을 표로 정리해 보여주는 콘솔 도구입니다. `lena-check.jar` 하나로 실행합니다.

## 목차

- [요구사항](#요구사항)
- [실행](#실행)
- [설치 전 점검 (PRE)](#설치-전-점검-pre)
- [설치 보고서 (POST)](#설치-보고서-post)
- [JK 워커 출력 (JK)](#jk-워커-출력-jk)
- [포트 접속 확인 (PORTTEST)](#포트-접속-확인-porttest)
- [제한 사항](#제한-사항)
- [변경 이력](#변경-이력)

## 요구사항

- Linux (`/proc`, `ps`, `netstat` 또는 `ss`를 사용합니다. `rpm`, `iptables`가 없으면 해당 점검을 건너뜁니다)
- Java 7 이상. 외부 라이브러리가 필요 없습니다.
- 대상: LENA 1.0, 1.1(ARGO 디렉터리 구조), 1.2. LENA 1.3은 1.2와 같은 규칙으로 읽으며, 1.3.4.8 실서버의 디렉터리 구성과 포트 규칙에 맞췄습니다

## 실행

```sh
java -jar lena-check.jar [PRE|POST|JK|PORTTEST] [옵션]
```

| 모드 | 내용 |
|---|---|
| `PRE` (기본) | 설치 전 점검 |
| `POST` | 설치 보고서. `-m PM`이면 예방 점검 보고서 |
| `JK` | `workers.properties`용 워커 줄 출력 |
| `PORTTEST <호스트> <포트>` | 포트 접속 확인 |

| 옵션 | 내용 |
|---|---|
| `-v <버전>` | LENA 버전. `100`, `110`, `120`, `130` 중 하나 (기본 `120`) |
| `-m <POST\|PM>` | `POST` 모드의 보고서 종류 (기본 `POST`) |
| `-d` | 디버그 출력 |
| `-h`, `--help` | 사용법 |
| `-V`, `--version` | 버전 |

모드 없이 옵션만 주면 `PRE`로 실행합니다. 알 수 없는 모드나 잘못된 옵션 값은 메시지를 내고 종료 코드 2로 끝납니다. 입력이 중간에 끝나면 종료 코드 1로 끝납니다.

### 질문에 답하는 방법

aloft, appscan과 같은 규칙입니다. 첫 질문 앞에 `(q: quit, h: help)`가 나옵니다.

- `q`(`quit`)와 `h`(`help`)는 번호, 포트, 계정, Credential, 디렉터리 등 모든 질문에서 같은 뜻입니다. `q`는 `Bye!`를 출력하고 종료 코드 0으로 끝내고, `h`는 그 질문에 무엇을 넣는지 알려주고 다시 묻습니다. 그래서 `q`라는 계정이나 디렉터리는 넣을 수 없습니다.
- 번호를 고르는 질문은 범위와 기본값을 보여줍니다. 예: `Select Java version (1-3) [2]: `. Enter를 누르면 대괄호 안의 값을 씁니다.
- 범위 밖의 번호, 빈 계정 이름, 틀린 Credential, 없는 디렉터리처럼 쓸 수 없는 답은 이유를 알려주고 그 질문만 다시 묻습니다. 처음부터 다시 실행하지 않아도 됩니다.
- 경로를 따옴표째 붙여넣으면(`"/engn001/lena/1.3"`) 바깥 따옴표를 떼고 씁니다.
- 답을 파이프로 넣어도 같습니다. 예: `printf "1\n8080\n\nlena\n3\n" | java -jar lena-check.jar`. 답이 모자라 입력이 끝나면 표준 오류에 이유를 쓰고 종료 코드 1로 끝납니다.

## 설치 전 점검 (PRE)

```sh
java -jar lena-check.jar
```

순서대로 묻는 값을 입력합니다.

1. 대상 호스트 종류: `1` WAS, `2` WEB, `3` WAS/WEB(같은 계정), `4` WAS/WEB(다른 계정)
2. 서버 HTTP 포트. 여러 개를 한 줄씩 넣고 빈 줄로 끝냅니다. 첫 질문에서 바로 Enter를 누르면 포트 점검을 건너뜁니다. WAS는 AJP 포트(HTTP 포트 - 71)도 함께 확인하므로 HTTP 포트는 72 이상이어야 합니다. `-v 130`이면 웹 서버 HTTP 포트마다 HTTPS(+ 363), Staging HTTP(+ 10000), Staging SSL(+ 10363), vela(+ 22) 포트도 확인합니다. 계산한 포트가 65535를 넘으면 그 포트를 `[FAIL]`로 표시합니다.
3. WAS, WEB 계정 이름. `/engn001/lena`(WEB은 `/engn001/lenaw`)가 있고 소유자가 root가 아니면 그 계정이 기본값입니다.
4. Java 버전: `1` 1.6, `2` 1.7(기본), `3` 1.8. `-v 130`이면 1.8이 기본이고, 1.6이나 1.7을 고르면 `[FAIL]`

점검 항목:

| 항목 | 확인 내용 |
|---|---|
| Port | 포트를 열 수 있는지. 사용 중이면 `netstat`(없으면 `ss`)의 해당 줄을 함께 표시 |
| username | `/etc/passwd`에 계정이 있는지. `root`를 넣으면 전용 계정을 쓰라고 `[FAIL]` |
| directories | `/engn001/lena`, `/engn001/lenaw`(1.0, 1.1은 `/engn001/argo`, `/engn001/argow`, `/engn001/apache`)가 있고, 소유자가 입력한 계정이며, 비어 있는지 |
| system resources | CPU 2코어, 메모리 4GB, `/engn001`(없으면 가장 가까운 상위 디렉터리)의 여유 공간 10GB 이상인지 |
| max user processes, open files | 입력한 계정의 nproc, nofile이 8192 이상인지. 계정의 `.bash_profile`이나 `.profile`에 있는 `ulimit -u`, `ulimit -n`을 먼저 보고, 없으면 `/etc/security/limits.conf`와 `limits.d/*.conf`의 soft 값(계정 항목이 `*`보다 우선)을 봅니다 |
| Node Agent port | `-v 130`일 때만. WAS 16800, WEB 16900을 열 수 있는지 |
| /etc/hosts | OS 호스트 이름, IP, IP로 찾은 호스트 이름 |
| iptables | `iptables -L`의 규칙 수. 명령이 없거나 root가 아니면 `[SKIP]` |
| packages | 공통: wget, gcc, gcc-c++, make, openssl-devel, apr-util-devel. WEB: zlib-devel, flex, libtool, automake, pcre-devel, lua-devel, bison. `rpm`이 없으면 `[SKIP]` |
| Java | `/engn001/java/1.6.0u45_64`, `1.7.0u80_64`, `1.8.0u92_64` 중 선택한 JDK의 `bin/java -fullversion`을 실행해 확인. `bin/java`가 없거나, 실행이 실패하거나, 선택한 버전보다 낮으면(1.8 디렉터리에 1.7 등) `[FAIL]`. `-v 130`이면 1.8 미만도 `[FAIL]` |

출력 예:

```
    Check HTTP port 8080          ...... [OK] available
    Check AJP port 8009           ...... [OK] available
    LENA WAS home directory       ...... [FAIL] not founded, please mkdir [/engn001/lena] !
```

## 설치 보고서 (POST)

```sh
java -jar lena-check.jar POST
java -jar lena-check.jar POST -m PM
```

입력:

1. Credential: 실행하는 날의 날짜(`yyyyMMdd`). 틀리면 `Wrong Credential.`을 출력하고 다시 묻습니다.
2. LENA 엔진 디렉터리. `/engn001` 아래 `lena`로 시작하는 디렉터리 중 `servers`가 있는 곳(바로 아래나 `/engn001/lena/1.3`처럼 한 단계 아래)이 하나뿐이면 그 경로가 기본값입니다.
3. LENA 홈 디렉터리. 엔진 디렉터리가 기본값입니다.

엔진이나 홈 디렉터리가 없으면 `LENA Engine directory not found: <경로>`(홈이면 `Home`)를 출력하고 그 질문을 다시 묻습니다.

`-v`를 주지 않으면 엔진 디렉터리 경로에 들어 있는 `1.0`, `1.1`, `1.2`, `1.3`으로 버전을 정합니다. 이런 표기가 없으면 `lena_1348`(1.3.4.8)처럼 이름의 숫자에서 읽고, 그래도 없으면 1.2로 처리합니다. 경로의 마지막 부분부터 보므로 `backup-1.1/lena_1348`은 1.3입니다. 1.3은 Manager의 `manager.conf`를 `conf/`에서 찾고, 없으면 `repository/conf/`에서 찾습니다.

출력:

- 시스템: 호스트 이름, OS, CPU 수, 메모리, 네트워크 주소와 인터페이스 이름
- Manager: 시작, 종료 스크립트, 서비스 포트, 계정, UDP 포트
- Node Agent: 시작, 종료 스크립트, 포트, 계정
- WAS (홈의 `servers/` 아래에서 `conf/server.xml`이 있는 서버. `env.sh`가 있는 서버를 먼저, 없는 서버를 그 뒤에 출력): 실행 여부, 버전과 에디션, Java 경로, jvmRoute, 힙 크기, GC 방식과 로그, HTTP와 AJP 포트, AJP 최대 스레드, 로그 디렉터리, 데이터소스(JNDI 이름, 정의된 파일, 드라이버, 팩토리, URL, 사용자 이름, Max Active). `server.xml`과 `context.xml`을 모두 읽고, `type`이 `DataSource`로 끝나는 `<Resource>`(또는 ARGO 풀 팩토리)를 데이터소스로 셉니다. Max Active는 `maxActive`가 없으면 `maxTotal`(Tomcat 8 이상)을 씁니다
- WEB (`conf/httpd.conf`가 있는 서버): 실행 여부, 실행 계정, ServerRoot, Listen, DocumentRoot, LogLevel, JK 워커(로드밸런서, URI, 호스트, 포트, 접속 상태 `ALIVE`, `DOWN`, `ERROR`), 가상 호스트 파일. `httpd.conf`와 거기서 `Include`, `IncludeOptional`한 파일을 따라가 `JkWorkersFile`, `JkMountFile`, `JkMount`, `JkLogLevel`을 읽습니다. 지시어가 없으면 `conf/extra/workers.properties`, `conf/extra/uriworkermap_<서버>.properties`, `conf/extra/httpd-jk.conf`를 읽습니다. mod_proxy 연동(`WAS Plugin - Proxy`)은 같은 파일들에서 `<Proxy balancer://...>`, `BalancerMember`, `ProxySet`, `ProxyPass`, `ProxyPassMatch`(`<Location>` 안 포함)를 읽어 로드밸런서, URI, 멤버와 접속 상태, `ttl`, `route`를 보여 줍니다

읽지 못한 값은 `-` 또는 `unknown`으로, 환경 파일에 없는 변수는 `MISSING_VALUE`로 표시합니다.

`-m PM`이면 `ttl`이 없는 mod_proxy 멤버 수(`Proxy - Members Without ttl`), AJP 타임아웃과 인코딩, StuckThreadDetectionValve, 포트 바인딩 상태, Timeout, KeepAlive, JkLogLevel, ServerTokens, ServerSignature, TraceEnable, MPM 설정, JK 연결 풀 값이 추가됩니다.

`ttl`이 없는 멤버는 WAS와의 연결을 제한 없이 재사용합니다. 중간의 방화벽이나 L4가 유휴 연결을 먼저 끊으면 간헐적인 502 오류로 나타나므로, 그 유휴 시간보다 짧은 `ttl`을 권장합니다.

데이터소스의 비밀번호는 읽지 않습니다. URL은 그대로 출력하므로 URL 안에 계정 정보를 적은 경우 보고서에 나옵니다.

주석 처리한 설정은 읽지 않습니다. `server.xml`이나 `context.xml`이 올바른 XML이 아니면 `could not be read as XML` 줄을 출력하고 그 파일의 항목은 비웁니다. AJP 설정은 `protocol`에 AJP가 들어 있는 첫 Connector에서 읽습니다.

외부 명령은 30초 안에 끝나지 않으면 중단합니다. `java -Dlenacheck.command.timeout=60 -jar lena-check.jar POST`처럼 바꿀 수 있습니다.

`ps` 명령이 없으면 실행 여부를 알 수 없어 모든 서버를 `DOWN`으로 표시하고 안내 줄을 출력합니다.

출력 예:

```
+--------------------------------+---------------------------------------------------------+
| LENA WAS Server Name           | was1 (DOWN)                                             |
+--------------------------------+---------------------------------------------------------+
| Server Directory               | /engn001/lena/1.2/servers/was1                          |
| Server Type                    | Standard Version                                        |
| Server Version                 | 1.2.0                                                   |
| Port AJP Max Thread            | 300                                                     |
+--------------------------------+---------------------------------------------------------+
| DataSource [1]                 | jdbc/sample                                             |
| Defined In                     | server.xml                                              |
| Driver Class                   | org.h2.Driver                                           |
| Max Active                     | 20                                                      |
+--------------------------------+---------------------------------------------------------+
```

## JK 워커 출력 (JK)

```sh
java -jar lena-check.jar JK
```

`POST`와 같은 값을 입력하면 실행 중인 WAS마다 아래 형식으로 출력합니다. 웹 서버의 `workers.properties`에 붙여 씁니다.

```
worker.<jvmRoute>.template=worker.template
worker.<jvmRoute>.host=<서버 주소>
worker.<jvmRoute>.port=<AJP 포트>
```

서버 주소는 `eth0`의 주소이고, `eth0`이 없으면 루프백이 아닌 첫 주소입니다. 내려가 있는 WAS는 `# was1: not running, ...` 주석 줄로 표시합니다.

## 포트 접속 확인 (PORTTEST)

```sh
java -jar lena-check.jar PORTTEST was01 8009
```

5초 안에 접속되면 `was01:8009 is reachable!`, 안 되면 이유와 함께 `is not reachable`을 출력하고 종료 코드 1로 끝납니다.

## 제한 사항

- Linux 전용입니다.
- 대화형 입력만 받습니다.
- WAS의 JVM 옵션, 포트, jvmRoute는 실행 중인 프로세스에서 읽습니다. WAS가 내려가 있으면 해당 행이 빠집니다.
- 패키지 점검은 `rpm`만 지원합니다.
- 설치 경로 기본값(`/engn001/...`)은 바꿀 수 없습니다.
- 실제 LENA 설치본이 아니라 같은 파일 구조의 샘플로 확인했습니다.
- LENA 1.3은 1.2와 같은 규칙으로 읽습니다. 1.3 매뉴얼에서 웹 서버 연동은 1.2와 같은 JK(mod_jk) 방식이고 가상 호스트도 `conf/extra/vhost/{ID}.conf`입니다. JK 설정 파일은 `httpd.conf`에 적힌 경로를 따라 읽고, 데이터소스는 팩토리 이름과 상관없이 셉니다. 1.3.4.8 실서버의 디렉터리 구성(`lena_1348`, `conf/extra/workers.properties`, `conf/extra/uriworkermap/`, `conf/extra/vhost/vhost_default.conf`)과 `env.sh`의 포트 규칙은 맞춰 봤지만, 설정 파일 내용으로는 아직 확인하지 못했습니다. 특히 mod_proxy 설정은 실서버에서 `conf/extra/proxy/*.properties` 파일을 쓰는데, 이 파일이 Apache 지시자 형식이 아니면 읽지 못합니다. Nginx 엔진(EN-N)은 읽지 않습니다.

## 변경 이력

[RELEASE_NOTES.md](RELEASE_NOTES.md)에 있습니다.
