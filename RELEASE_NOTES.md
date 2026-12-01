# 릴리스 노트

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
