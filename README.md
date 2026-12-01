<div align="center">

# NAI Studio

**캐릭터와 작화만 정해 두면, 커플 그림은 알아서 그려지는 Windows 프로그램**

NovelAI 이미지 API · V4.5 / V5

<br>

<a href="https://github.com/wintercrushsoda/nai-studio-releases/releases/latest/download/NAI-Studio.exe"><img src="https://img.shields.io/badge/%EB%B0%9B%EA%B8%B0-NAI--Studio.exe-e5484d?style=for-the-badge&logo=windows&logoColor=white" alt="NAI-Studio.exe 받기" height="40"></a>

<br><br>

<a href="https://github.com/wintercrushsoda/nai-studio-releases/releases/latest"><img src="https://img.shields.io/github/v/release/wintercrushsoda/nai-studio-releases?label=%EC%B5%9C%EC%8B%A0&color=e5484d" alt="최신 버전"></a>
<img src="https://img.shields.io/badge/Windows-10%20%C2%B7%2011-0078D4?logo=windows" alt="Windows 10 · 11">
<img src="https://img.shields.io/badge/%EC%84%A4%EC%B9%98-%EC%97%86%EC%9D%8C-555" alt="설치 없음">

<br><br>

<img src="docs/draw.png" alt="NAI Studio 그리기 화면" width="860">

</div>

<br>

## 이런 걸 해요

<table>
<tr>
<td width="33%" valign="top">

### 골라서 · 랜덤으로
페어, 작화, 포즈, 배경, 의상을 골라 그리거나 전부 랜덤으로 뽑아요. 최근에 나온 구도와 배경은 피해서 뽑아요.

</td>
<td width="33%" valign="top">

### 정해 둔 시간에 자동
매일 정해 둔 시간 동안 띄엄띄엄 몇 장씩 그려 둬요. 창을 닫아도 트레이에서 계속 돌아요.

</td>
<td width="33%" valign="top">

### Anlas 아끼기
Opus 무료 범위로 줄여서 그리고, Anlas·V5 남은 양이 바닥에 가까우면 자동 그리기를 멈춰요.

</td>
</tr>
<tr>
<td valign="top">

### 작화마다 V4.5 · V5
작화 하나에 V4.5용, V5용 프롬프트와 스케일·샘플러·스텝을 따로 둬요.

</td>
<td valign="top">

### 와일드카드
`__season__` 처럼 넣으면 그릴 때마다 목록에서 하나씩 바뀌어요. 폴더로 묶고 끌어서 정리해요.

</td>
<td valign="top">

### 그림에서 가져오기
NovelAI 그림을 끌어다 놓으면 프롬프트를 읽어 캐릭터·작화·부정으로 나눠 담아요.

</td>
</tr>
</table>

<br>

## 시작하기

**1. 받아서 실행해요**

위 **받기** 버튼으로 `NAI-Studio.exe`를 받아 아무 폴더에 두고 실행해요. 설치는 따로 없어요.

> [!NOTE]
> 처음 실행할 때 Windows가 **"PC 보호"** 창을 띄울 수 있어요. 서명하지 않은 프로그램이라서 그래요.
> **추가 정보 → 실행**을 누르면 열려요.

**2. NovelAI 토큰을 넣어요**

NovelAI 사이트 → 설정 → Account → **Get Persistent API Token**에서 `pst-`로 시작하는 값을 복사해, 첫 화면에 붙여 넣어요.

<img src="docs/welcome.png" alt="첫 화면: 토큰 넣기" width="640">

토큰은 이 PC의 Windows 계정으로 암호화해서 저장하고, NovelAI 말고는 어디로도 보내지 않아요.

**3. 그려요**

캐릭터·페어·작화 예시가 미리 들어 있어요. **라이브러리**에서 고치고 **랜덤으로 그리기**를 누르면 돼요.

<br>

## 알아 둘 것

> [!IMPORTANT]
> **자동 그리기가 켜진 채로 시작해요.** 매일 08:50부터 23:00까지 띄엄띄엄 그려요.
> 원하지 않으면 왼쪽 아래 **자동 그리기** 스위치를 끄거나, **설정 → 자동 그리기**에서 시간을 바꿔요.

> [!TIP]
> 창을 닫으면 트레이로 숨어요. 완전히 끄려면 트레이 아이콘을 오른쪽 클릭해 **종료**를 눌러요.

| 무엇 | 어디 |
|---|---|
| 그린 그림 | `D:\Downloads\NAI` — **설정 → 저장**에서 바꿔요 |
| 설정 · 라이브러리 · 기록 | `%APPDATA%\NAI Studio\data.json` |

다른 PC로 옮길 때는 `data.json`을 복사해요. 토큰은 PC마다 다시 넣어야 해요.

<br>

## 업데이트

새 버전이 나오면 앱 왼쪽에 **새 버전** 카드가 떠요. 누르면 받아서 바꾸고 다시 켜요. 그리는 중이면 다 그린 뒤에 바꿔요.

> [!WARNING]
> **1.1.0보다 앞선 버전에는 이 기능이 없어요.** 그 버전을 쓰고 있다면 위 **받기**로 한 번만 직접 바꿔 주세요. 설정과 라이브러리는 그대로 남아요.

버전마다 바뀐 점은 [릴리스 페이지](https://github.com/wintercrushsoda/nai-studio-releases/releases)에 있어요.

<details>
<summary><b>자주 묻는 것</b></summary>

<br>

**Anlas가 줄어요.**
**설정 → 일반**의 **무료 범위만**이 켜져 있는지 봐요. 켜져 있으면 크기와 스텝을 무료 범위로 줄여서 그려요. V5는 Opus여도 사용량 한도가 따로 있어요.

**두 번 실행했더니 창만 하나 더 떠요.**
이미 켜져 있으면 새로 켜지 않고 그 창을 보여 줘요.

</details>
