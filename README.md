# HandTracking_FPS_Server

Last updated: 2026-12-20

Python으로 웹캠 영상에서 손을 추적(OpenCV + MediaPipe Hands)하고, 손가락 끝 좌표의 이동량과 이벤트 코드를 로컬 TCP 서버(`127.0.0.1:8888`)에 접속한 클라이언트로 전송하는 실험 프로젝트입니다.

## 주요 기능 / 용도

- **손 추적 모듈** — `HandTrackingModule.py`의 `handDetector` 클래스가 손 랜드마크 검출(`findHands`), 검출된 손 개수(`getDetecedHandsCount`), 랜드마크 좌표·바운딩 박스(`findPosition`), 손가락 펼침 판별(`fingersUp`), 두 랜드마크 간 거리(`findDistance`)를 제공합니다. 단독 실행 시 카메라 영상에 랜드마크와 FPS를 표시합니다.
- **손 이벤트 서버** — `TestServer2.py`가 `127.0.0.1:8888`에서 TCP 서버를 열고, 접속한 모든 클라이언트로 문자열 메시지를 전송(`SendMessageAllClinet`)합니다. `TestServer.py`는 첫 번째 접속 클라이언트로 고정 문자열 `"1111111111111"`을 보내는 간단한 테스트 서버입니다.
- **손가락 상태 → 이벤트 코드** — `AIVirtualMouseProject.py`는 검지(랜드마크 8)와 중지(랜드마크 12) 끝 좌표를 이용해 다음 이벤트 코드를 붙여 메시지를 전송합니다.
  - 검지·중지 모두 펼침: `3`
  - 중지만 펼침: `2`
  - 검지만 펼침: `1`
  - 그 외: `0`
- **메시지 형식** — `CameraPositionEvent.py`의 `CameraPosEvent.getDataFormat(event)`가 `x+/x-/y+/y-/event` 형식(각 이동량은 5자리 0 채움) 문자열을 만듭니다. 예: `00033/00000/00000/00000/0`. 이동량은 현재 프레임과 이전 프레임의 중지 끝 좌표(`x2`, `y2`) 차이로 계산합니다.
- **양손 추적(실험)** — `AIVirtualMouseProject2.py`는 `maxHands=2`로 두 손을 추적하고, 두 손의 메시지를 `/`로 이어 전송합니다. 각 손의 이벤트 코드는 `0`으로 전송하며, 이전 손 위치는 `LastFindHands.py`에 저장합니다.
- **메모** — `memo.py`는 코드 조각과 학습 메모를 정리한 파일로, 실행용 스크립트가 아닙니다.
- **이미지** — `ai hand gester mouse.JPG` 파일이 저장소에 포함되어 있습니다.

## 사용법 / 실행 방법

Python 3.8 환경을 권장합니다(기존 README 기준). 카메라 인덱스 `0`과 `640x480` 캡처를 사용하며, 외부 모듈로 `cv2`, `mediapipe`, `autopy`, `numpy`, `keyboard`를 import합니다.

```bash
# 손 추적 모듈 단독 실행 (카메라 영상 + FPS 표시)
python HandTrackingModule.py

# 손 추적 + TCP 서버(127.0.0.1:8888) 실행 및 클라이언트로 이벤트 전송
python AIVirtualMouseProject.py

# 테스트 서버 단독 실행
python TestServer.py
python TestServer2.py
```

- `AIVirtualMouseProject.py`는 시작 시 `TestServer2.StratServer()`로 서버를 함께 띄웁니다.
- 전송된 이벤트 코드를 해석해 마우스 이동·클릭을 수행하는 클라이언트 코드는 이 저장소에 포함되어 있지 않습니다(코드 주석: "클라쪽 수정해라").

## 저장소 구조

```
HandTracking_FPS_Server/
├─ HandTrackingModule.py      # handDetector 클래스 및 카메라 데모(main)
├─ CameraPositionEvent.py     # 프레임 간 이동량 계산 및 전송 문자열 포맷
├─ LastFindHands.py           # 양손 추적용 이전 손 위치 보관
├─ AIVirtualMouseProject.py   # 단일 손 추적 + 이벤트 전송 (maxHands=1)
├─ AIVirtualMouseProject2.py  # 양손 추적 + 이벤트 전송 (maxHands=2, 실험)
├─ TestServer.py              # 간단한 TCP 테스트 서버
├─ TestServer2.py             # TCP 서버 및 전체 클라이언트 메시지 전송
├─ memo.py                    # 코드 학습 메모 (실행용 아님)
├─ ai hand gester mouse.JPG   # 프로젝트 이미지
└─ .gitignore
```

## 요구사항 / 주의사항

- 웹캠(카메라 인덱스 `0`)이 필요합니다.
- 사용 모듈: `cv2`(OpenCV), `mediapipe`, `autopy`, `numpy`, `keyboard`(`TestServer.py`에서만 import). 표준 라이브러리로 `time`, `math`, `socket`, `threading`을 사용합니다.
- 서버는 `127.0.0.1:8888`에 바인딩되며, 접속 클라이언트가 없으면 `SendMessageAllClinet`는 `-2`를 반환합니다.
- `AIVirtualMouseProject.py`에는 "221221 : 하다말았음. 클라쪽 수정해라", `AIVirtualMouseProject2.py`에는 "230104 : 양손 컨트롤제 일단 드롭." 주석이 있어 두 파일 모두 실험/작업 중 코드입니다.
- 서버를 두 번 실행하거나 `AIVirtualMouseProject.py`와 테스트 서버를 동시에 실행하면 포트 `8888` 충돌이 발생할 수 있습니다.
- `.gitignore`에 `/pip commend hs.txt`와 `/HandTrackingModule_OLD.py`가 등록되어 있습니다.
