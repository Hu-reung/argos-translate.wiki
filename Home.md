## 프로젝트 개요

본 프로젝트는 영어 논문 PDF 파일을 구조 기반으로 분석하여 텍스트를 추출하고,  
해당 텍스트를 GUI 기반에서 바로 번역할 수 있도록 하는 시스템입니다.  
텍스트 추출 실패 시 OCR 백업 기능이 작동하여 완성도를 높였습니다.

- 논문 이미지, 표는 간략 문구로 대체하여 가독성 향상
- 페이지 단위 텍스트 출력 → 페이지 단위 번역과 자연스럽게 연동


### 주요 기능
- pdf 파일 텍스트 추출
- Argos Translate 기반 자동 번역
- 번역 결과를 UTF-8 인코딩된 .txt 파일로 저장
- 번역 모델 자동 설치 및 적용
- 간단한 에러 처리 및 로그 출력

### 설치 및 환경 설정
- python 3.9
- OCR 사용시 poppler, tesseract 설치 필요
- poppler-24.08.0
- tesseract-ocr-w64.exe

### 필요 환경
- Python 3.7 이상
- Windows, macOS, Linux 모두 가능

### 라이브러리 설치
download-model.py 실행 -> 관련 라이브러리 설치
requirements.txt 호출 -> 관련 라이브러리 설치

+) 번역 Package 링크
https://www.argosopentech.com/argospm/index/

## 역할 분담

- 김현송 (팀장)
  - PDF 텍스트 구조 분석
  - 이미지 및 표 요약 처리
  - OCR 백업 기능 설계
  - Git 브랜치 관리 및 PPT 제작

- 김초원
  - GUI(Tkinter) 전체 설계 및 구현
  - 페이지별 텍스트 번역기능 구현
  - 코드 통합 및 최종 리팩토링


### 번역 확인
test.py 실행 시 번역 결과를 터미널 및 txt 파일로 확인 가능

### GUI 실행 모습
![image](https://github.com/user-attachments/assets/43e60b79-1872-49ba-b25a-d52b0a4b15d0)

### pdf 텍스트 추출 결과
![테스트](https://github.com/user-attachments/assets/3322bd65-d1d3-473f-9711-22435210f7b5)

