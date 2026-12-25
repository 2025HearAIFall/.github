# HandBridge | 수어와 음성으로 대화하는 웹 채팅

**HearAI · 2025년 2학기 캡스톤디자인 · 3인 팀**<br>
🏆 [2025 Fairday 졸업작품전 장려상](https://github.com/2025HearAIFall/Meeting_Notes/blob/main/README.md#L56-L58)

HandBridge는 수어를 사용하는 사람과 음성으로 말하는 사람이 같은 채팅방에서 대화할 수 있도록 만든 웹 프로젝트입니다. 카메라로 입력한 수어를 한국어 문장으로 바꿉니다. 마이크로 녹음한 음성은 자막으로 옮기고, 문장 옆에 모델이 추정한 감정을 표시합니다.

[웹 통합 코드와 실행 안내](https://github.com/2025HearAIFall/Model_pipeline) · [수어 입력 예시 영상](https://github.com/2025HearAIFall/DeepLearning/tree/main/mediapipe/%20시연%20자료) · [1학기 저장소](https://github.com/2025HearAI)

## HandBridge 시연 영상

**1분 39초 · 무음**<br>
38초부터 두 사용자의 채팅 화면이 나란히 보입니다. 한 사람이 음성으로 “무엇을 도와드릴까요?”라고 묻고, 상대방이 수어로 “영수증”이라고 답합니다.

https://github.com/user-attachments/assets/7e5eefe8-fbbe-41e0-b1f4-fdf3519a6542

## 한 문장이 채팅창에 도착하기까지

```mermaid
flowchart LR
    A["수어 영상"] --> B["동작 인식"] --> C["한국어 문장 교정"]
    D["음성 녹음"] --> E["받아쓰기와 감정 추정"]
    C --> F["웹 채팅방"]
    E --> F
```

| 입력 | 처리 과정 | 채팅 화면 |
|---|---|---|
| 수어 | 카메라 영상 50프레임에서 MediaPipe로 관절 좌표를 추출하고 수어 모델로 단어를 예측합니다. 문맥 교정 모델을 불러오면 어순과 조사를 다듬습니다. | 번역 문장을 표시하고 상대방의 브라우저에서 음성으로 읽어 줍니다. |
| 음성 | 5초간 녹음한 파일을 Whisper로 받아쓰고, 음성 특징을 분석해 7가지 감정 중 하나를 추정합니다. | 인식한 문장 옆에 추정한 감정을 표시합니다. |

감정 표시는 음성만으로 추정한 결과이므로 말하는 사람의 실제 감정과 다를 수 있습니다. 음성 감정 분류에서 기본 CNN-GRU는 테스트 정확도 **68.51%**, 어텐션을 추가한 모델은 같은 테스트 세트에서 **87.9%**를 기록했습니다. [데이터 분할과 모델별 평가 결과](https://github.com/2025HearAIFall/System)에서 두 실험의 조건을 확인할 수 있습니다.

## 저장소 안내

| 저장소 | 살펴볼 내용 |
|---|---|
| [Model_pipeline](https://github.com/2025HearAIFall/Model_pipeline) | 브라우저 채팅 화면, Flask-SocketIO 서버, 수어·음성 처리 흐름 |
| [DeepLearning](https://github.com/2025HearAIFall/DeepLearning/tree/main/mediapipe/2025-11-30) | 수어 모델 학습 코드, ONNX 인코더·디코더, 어휘 파일 |
| [Translation](https://github.com/2025HearAIFall/Translation) | 한국어 문맥 교정용 문장 쌍, KoT5 학습·평가 노트북 |
| [System](https://github.com/2025HearAIFall/System) | 음성 감정 분류 모델, 화자별 데이터 분할, ONNX 변환과 INT8 양자화 |
| [Meeting_Notes](https://github.com/2025HearAIFall/Meeting_Notes) | 주차별 설계 결정, 담당 업무, 전시 발표 기록 |

웹 시연을 재현하려면 각 모델 파일과 토크나이저, 브라우저의 서버 주소 설정이 필요합니다. 공개된 통합 저장소에는 모델 가중치가 포함되어 있지 않습니다. 문맥 교정용 최종 가중치와 토크나이저는 별도로 준비해야 합니다.

## 팀원과 역할

| 팀원 | 담당 업무 |
|---|---|
| [임승우](https://github.com/WooSeung00) | 2학기 팀장, 음성 감정 분류, 모델 통합 및 오류 수정, 졸업작품전 발표 |
| [김세진](https://github.com/segenie) | 한국어 문맥 교정, 웹 프론트엔드 및 UI |
| [문석영](https://github.com/anstjrdud) | 수어 번역, 모델 통합 및 오류 수정 |

[모델 통합 기록](https://github.com/2025HearAIFall/Meeting_Notes/blob/main/1104_회의록.md) · [졸업작품전 발표 기록](https://github.com/2025HearAIFall/Meeting_Notes/blob/main/1120_회의록.md) · [문의](mailto:dlatmddn5584@naver.com)
