# 김채은 | AI·백엔드

문제를 구체화하고, 해결 방법을 검증해 실제 기능으로 구현합니다.

음성·텍스트 기반 예측, 한글 폰트 생성, 지역 정보 웹서비스 프로젝트를 수행했습니다. 각 프로젝트의 담당 역할과 문제 해결 과정을 정리했습니다.

## 주요 프로젝트

### DCC 2026 · 119 신고 음성과 대화 분석

- 개인정보 마스킹음 구간을 선별하고 Wav2Vec2-base 모델과 제출용 추론 코드를 구현했습니다.
- 본선에서는 텍스트·음성 모델의 예측을 증상별 가중치로 결합하고 팀 검증용 채점 과정을 정리했습니다.
- 예선 통화 단위 내부 검증 정확도 **98.98%**, 본선 미션 4-1 공식 Validation 점수 **0.5429**, **팀 장려상**을 기록했습니다.

[문제 해결 과정과 평가 조건](https://github.com/chan-nk/chan-nk/blob/main/projects/dcc.md)

### Fontify · 한글 폰트 자동 생성 AI 서비스 · 졸업작품

- 상용 한글 폰트 **2,060종**과의 유사도 검사, MX-Font 글리프 확장, TTF 제작을 담당했습니다.
- 대표 **14자**를 한글 **2,780자**로 확장하고, 문서에서 사용할 수 있도록 문자 코드 연결과 크기·위치·간격을 보정했습니다.

[구현 과정](https://github.com/chan-nk/chan-nk/blob/main/projects/font.md) · [Fontify 프로젝트 소개](https://github.com/TUK-Fontify) · [MX-Font·손글씨 코드](https://github.com/TUK-Fontify/mxfont-handwriting)

### 시흥링크 · 지역 정보 웹서비스

- 시흥 관광지도와 문화행사 정보 기능의 백엔드를 담당했습니다.
- 경기도 문화행사 API 요청과 응답 구조를 점검하고, 행사 정보가 서비스 화면에 표시되도록 연동했습니다.

[문제 해결 과정과 관련 코드](https://github.com/chan-nk/chan-nk/blob/main/projects/siheunglink.md) · [백엔드 팀 저장소](https://github.com/web-service-programming-project/backend) · [프론트엔드 팀 저장소](https://github.com/web-service-programming-project/frontend)

## 그 외 개발·학습 기록

| 활동 | 참여 내용 | 관련 자료 |
|---|---|---|
| PTManager · 알바 교대·근태 관리 앱 | 사장용 앱 화면 디자인 및 인수인계 노트 프론트엔드 | [프로젝트 소개·팀 역할](https://github.com/parttime-manager) · [직원·사장 Android 앱](https://github.com/parttime-manager/android-app) · [백엔드](https://github.com/parttime-manager/backend) · [PT 관련 저장소](https://github.com/dkflfkd-cmyk/PT-) |
| 머신러닝 논문 스터디 | 논문 학습 및 스터디 참여 | [스터디 저장소](https://github.com/SH4316/machine-learning-thesis-study) |
| DCC 2025 | 예선 참가, 이후 2026년 재도전해 본선 진출·장려상 수상 | [2026년 프로젝트](https://github.com/chan-nk/chan-nk/blob/main/projects/dcc.md) |
