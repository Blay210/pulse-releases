# Pulse (beta)

Pulse는 RTL 코드를 편집하고 테스트벤치를 실행하며 파형을 확인하는 IDE입니다.

이 저장소는 Windows 설치파일, Windows 앱에 대응하는 WSL 서버와 업데이트 정보를 배포하는 공간입니다.

## 다운로드

[Releases](https://github.com/Blay210/pulse-releases/releases)에서 버전별 Pulse 배포를 선택하고 `Pulse-Setup-windows-x64-beta-....exe`를 받으세요. 아직 버전별 배포가 없다면 공개 설치파일을 준비 중인 상태입니다. `pulse-beta` Release의 `pulse-latest.json`은 앱이 읽는 업데이트 정보입니다.

## Windows와 WSL

설치 시 PATH 추가를 유지하고 터미널을 다시 열면 프로젝트 폴더에서 `pulse .`를 사용할 수 있습니다. WSL2 Ubuntu x64에서는 Windows Pulse 창이 열리고 파일·의미 분석·시뮬레이션은 WSL에서 처리합니다. 최초 연결에는 대응하는 서버를 받기 위한 인터넷 연결이 필요합니다. 기본 Pulse Sim과 언어 검사기는 배포 파일에 포함되며, 선택한 외부 도구는 해당 실행 환경에 별도로 준비합니다.

앱의 **Pulse: 새 버전 확인** 명령으로 새 설치파일을 확인할 수 있습니다. 배포 버전별 변경 사항과 제공·검증 범위는 각 Release의 안내와 동봉 문서를 참고하세요.
