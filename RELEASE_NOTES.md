# 릴리스 노트

## v0.1.0 (2026-12-01)

2017년 1월 시점의 소스(svn r1152)를 그대로 복원한 첫 릴리스입니다. 원본에는 버전 번호가 없어서 0.1.0으로 정했습니다.

- 소스 변경 없음. 위치만 `src/main/java`로 옮겼습니다.
- `build.sh` 추가: `dist/lena-check.jar`를 Java 7 클래스 파일(버전 51)로 만듭니다. 원본 Eclipse 설정은 Java 6이었지만 소스가 `java.util.Objects`를 써서 Java 7부터 동작합니다.
- `tests/run-tests.sh`와 샘플 LENA 홈(`tests/data/lena-home`) 추가.
- 확인: Linux 컨테이너의 Java 17(eclipse-temurin)과 Java 7(Zulu 1.7.0_352)에서 `PRE`, `POST`, `POST -m PM`, `JK`, `PORTTEST` 실행.

알려진 문제는 README의 제한 사항에 있습니다.
