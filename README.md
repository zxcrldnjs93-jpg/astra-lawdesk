# 아스트라 4.4 · 환경 법령 도우미

Windows 11 x64용 공개 배포판입니다. 법령 조문과 직접 등록한 업무 문서를 검색하고, 근거를 확인하면서 협조문 초안을 편집할 수 있습니다.

**[Windows 실행판 다운로드 · ZIP 약 568 MB](https://github.com/zxcrldnjs93-jpg/astra-lawdesk/releases/download/v4.4.0/Astra-Windows11-x64-v4.4-public.zip)**　[릴리스 안내](https://github.com/zxcrldnjs93-jpg/astra-lawdesk/releases/tag/v4.4.0)　[SHA-256 확인 파일](https://github.com/zxcrldnjs93-jpg/astra-lawdesk/releases/download/v4.4.0/Astra-Windows11-x64-v4.4-public.sha256)

## 시작하기

1. 위의 **Windows 실행판**을 다운로드합니다. GitHub의 자동 생성 Source code 압축 파일에는 실행판이 없습니다.
2. 실행 중인 이전 버전이 있으면 필요한 초안을 저장하고 종료하세요. 개인 자료실은 미리 백업하세요. 실행판은 기존 폴더와 다른 짧은 로컬 경로에 모두 풉니다.
3. `Astra` 폴더에서 `Astra.cmd`를 엽니다. 별도 설정이 없는 PC에서는 외부 모델을 호출하지 않고 보관본으로 시작합니다. Docker, Python, Node.js를 따로 설치할 필요가 없습니다.
4. **물환경보전법 제39조 원문만 보여 주세요**와 같은 질문으로 확인합니다. 문서 검색은 **자료실 → 문서 추가**에서 이용이 허용된 파일을 등록한 뒤 사용하세요. 스캔 또는 사진은 개별 그림 분석을 선택할 수 있습니다.

조직에서 관리하는 PC라면 조직의 프로그램 설치와 자료 반입 기준을 확인하세요. 파일 검사와 설정 안내는 압축 안의 `START.txt`와 `NOTICE.md`에 있습니다.

## 자료와 연결

- [법제처 국가법령정보센터](https://www.law.go.kr/)의 조문 4,266개와 공식 게시물 등 511개 항목의 목록을 포함합니다. 보관본 수집일은 2026년 12월 19일입니다. 사용 시점의 시행일, 부칙, 별표와 허가조건은 원문에서 대조하세요.
- 편람·지침 원문과 그 자료에서 추출한 본문, 그림과 색인은 포함하지 않습니다. **자료실 → 공식 목록**에서 원 게시처로 이동할 수 있습니다. [기후에너지환경부 저작권 정책](https://www.mcee.go.kr/home/web/index.do?menuId=345)과 각 게시처의 이용 조건을 확인하세요.
- `Astra-MCP.cmd`는 별도 설정이 없는 개인 PC에서 외부 공개 법령 조회를 켭니다. 외부 접속이 허용된 환경에서 사용하세요. **PC 전용 채팅**은 외부 모델과 법령 MCP를 호출하지 않습니다.
- 문서, 인증 정보, 네트워크 설정 파일을 공개 저장소에 올리지 마세요. 대화와 미저장 초안은 탭을 닫거나 새로고침하면 사라집니다.

## 배포와 출처

실행판과 SHA-256 파일은 [GitHub Releases](https://github.com/zxcrldnjs93-jpg/astra-lawdesk/releases)에 있습니다. Windows PowerShell에서 `Get-FileHash .\Astra-Windows11-x64-v4.4-public.zip -Algorithm SHA256`으로 확인할 수 있습니다.

[원본 법령 MCP](https://github.com/chrisryugj/korean-law-mcp/tree/c9864683e5bb196d13c9f117a28843078eaa8750)의 코드와 고지를 유지했습니다. 사용 라이브러리와 모델별 출처 및 이용 조건은 동봉된 라이선스 문서를 확인하세요. [certifi](https://pypi.org/project/certifi/2026.11.20/#files) 및 [tqdm](https://pypi.org/project/tqdm/4.70.2/#files)의 원본은 해당 버전의 소스 배포본에서 확인할 수 있습니다.
