# NAI Studio

NovelAI 이미지 API(V4.5 / V5)로 커플 그림을 뽑는 Windows 데스크톱 앱.
캐릭터·페어·작화를 등록해 두면 골라서, 또는 랜덤으로 그린다. 정해 둔 시간대에 자동으로 돌릴 수도 있다.

![그리기 화면](docs/draw.png)

## 다운로드

[NAI-Studio.exe (최신)](https://github.com/wintercrushsoda/nai-studio-releases/releases/latest/download/NAI-Studio.exe)

설치 없이 exe 하나로 돈다. Windows 10/11.
서명 안 된 exe라 처음 실행할 때 SmartScreen이 막을 수 있다. "추가 정보 → 실행"으로 연다.

## 처음 설정

1. NovelAI → Settings → Account → Get Persistent API Token에서 `pst-...` 토큰을 복사한다.
2. 앱 첫 화면에 붙여 넣는다.

토큰은 Windows DPAPI로 암호화해 이 PC에만 저장한다. NovelAI API 말고는 어디로도 보내지 않는다.

예시 캐릭터·페어·작화가 들어 있으니 라이브러리에서 고친 뒤 "랜덤으로 그리기"를 누르면 된다.

## 기능

- 골라서/랜덤 그리기, 정해 둔 시간대 자동 그리기
- Opus 무료 범위로 맞춰 그리기, Anlas가 바닥나면 자동 그리기 정지
- 작화별 V4.5/V5 설정, 와일드카드(`__season__`)
- NovelAI PNG를 끌어다 놓으면 프롬프트 가져오기

## 주의

- **자동 그리기는 켜진 채로 시작한다** (매일 08:50–23:00). 원하지 않으면 왼쪽 아래 스위치를 끄거나 설정 → 자동 그리기에서 시간을 바꾼다.
- 창의 X는 트레이로 숨기기다. 완전히 끄려면 트레이 아이콘 우클릭 → 종료.
- 이미 켜져 있을 때 다시 실행하면 새로 뜨지 않고 기존 창이 앞으로 온다.

## 파일 위치

| | 경로 |
|---|---|
| 그린 그림 | `D:\Downloads\NAI` (설정 → 저장에서 변경) |
| 설정·라이브러리·기록 | `%APPDATA%\NAI Studio\data.json` |

다른 PC로 옮길 때는 `data.json`만 복사하면 된다. 토큰은 PC마다 다시 넣어야 한다.

## 업데이트

새 버전이 나오면 왼쪽 위 버전 표시 아래에 알림이 뜬다. 누르면 받아서 교체하고 다시 켠다. 그리는 중이면 끝난 뒤에 바꾼다.

1.1.0 이전 버전에는 자동 업데이트가 없다. 위 링크로 exe만 한 번 바꿔 주면 된다(설정과 라이브러리는 그대로).

변경 내역: [Releases](https://github.com/wintercrushsoda/nai-studio-releases/releases)

## FAQ

**Anlas가 줄어든다**
설정 → 일반의 "무료 범위만"이 켜져 있는지 확인. 켜 두면 크기와 스텝을 무료 범위로 줄인다. V5는 Opus여도 사용량 한도가 따로 있다.
