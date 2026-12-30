# Genesis

이미지·비디오 생성과 업스케일을 위한 Windows 데스크톱 앱입니다.

**[Genesis 설치파일 다운로드](https://github.com/pronisskor/Genesis-Downloads/releases/latest/download/Genesis-Setup.exe)**

현재 버전: **0.1.33** · Windows x64 · 설치파일 약 **95.6MB**

## 이번 업데이트

- 영상 결과마다 휴지통으로 삭제할 수 있습니다. 확인하면 해당 영상과 연결된 저장 사본이 삭제되며, 취소하면 유지됩니다.
- 영상 결과 카드에 길이·해상도·생성 시간과 결과 조작 버튼을 한눈에 볼 수 있게 정리했습니다.
- 영상·보간·업스케일 저장 이름을 구분하고, 미디어 가져오기는 설정한 저장 폴더에서 시작합니다.

이미지는 Z-Image Turbo, 영상은 LTX를 사용합니다. Qwen-Image·HiDream 시험 버전은 포함하지 않습니다.

## 첫 번째 영상 실습 자료

**[실습 자료 ZIP 다운로드](https://github.com/pronisskor/Genesis-Downloads/raw/refs/heads/main/Genesis-Basic-Example-Materials-v15.zip)** · v15 · 약 1.3MB

영상 실습용 이미지와 프롬프트, 참고 자료를 담았습니다. ZIP 파일의 압축을 풀어 사용하세요.

파일 확인용 SHA-256은 [Genesis-Basic-Example-Materials-v15.sha256](Genesis-Basic-Example-Materials-v15.sha256)에서 확인할 수 있습니다.

## 설치 방법

1. 위 링크에서 `Genesis-Setup.exe`를 다운로드합니다.
2. 설치파일을 실행하고 원하는 설치 폴더를 선택합니다.
3. Genesis를 실행한 뒤 안내에 따라 실행환경을 설치합니다.
4. 설정에서 사용할 이미지·영상 모델을 설치하거나 기존 모델 폴더를 연결합니다.

기존 Genesis가 실행 중이면 종료한 뒤 새 설치파일을 실행하세요. 사용자 데이터와 모델은 설치파일에 포함하지 않으며 기존 파일을 보존합니다.

첫 실행환경·모델 설치에는 인터넷 연결과 추가 저장 공간이 필요합니다. Python·PyTorch/CUDA·AI/GPU 라이브러리·모델은 앱에서 원출처를 통해 별도로 준비합니다. 생성에는 호환되는 NVIDIA GPU와 드라이버가 필요합니다.

## 영상 화면 비율

- 가로: **16:9 · 1:1 · 5:4 · 4:3 · 3:2 · 2:1**
- 세로: **9:16 · 1:1 · 4:5 · 3:4 · 2:3 · 1:2**

## 버전 및 파일 확인

- [전체 릴리스](https://github.com/pronisskor/Genesis-Downloads/releases)
- 각 릴리스의 `SHA256SUMS.txt`에서 설치파일의 SHA-256을 확인할 수 있습니다.
- `release-info.json`에는 앱 버전·빌드 번호·설치파일 정보가 들어 있습니다.

이 저장소는 설치파일과 실습 자료 다운로드용입니다. 별도 제품 원본 소스·개인 설정·프로젝트·모델 파일은 올리지 않습니다. 자동 생성 소스 압축파일에는 다운로드 안내와 실습 자료가 들어 있습니다.
