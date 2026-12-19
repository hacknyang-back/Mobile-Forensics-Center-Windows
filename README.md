> **Windows(MFC) 전용 이식판입니다. 원본은 [Mobile-Forensics-Center](https://github.com/hacknyang-back/Mobile-Forensics-Center)입니다.**

# Mobile-Forensics-Center-Windows

HackNyang MFC Sentinel을 Windows 네이티브 환경(ADB, AndroidQF, MVT)에서 돌리기 위한 이식 저장소입니다. 언어와 빌드 방식이 원본과 달라 별도 저장소로 관리합니다.

## 상태

기획 단계입니다. 코드는 아직 없고, 실행 가능성 검토 문서만 있습니다.

- [Windows 엔진 3종 실행 가능성 검토 v0.1](docs/MFC_Windows_Engine_Feasibility_v0.1.md)

## 원칙

- 검사 자료는 PC 밖으로 보내지 않습니다.
- 원본 저장소의 엔진 버전 고정(engines.lock) 정책을 따릅니다.
- 원본과 기능이 어긋나면 원본을 기준으로 맞춥니다.
