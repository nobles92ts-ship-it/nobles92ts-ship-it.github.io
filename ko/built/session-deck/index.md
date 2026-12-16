# Session Deck

> 여러 PC와 워크스페이스의 Paseo 세션을 한 화면에 모아 봅니다.

- 수치: Paseo v0.21.3+
- 사람이 보는 화면: https://aitryed.com/ko/built/session-deck/
- 반대 언어: https://aitryed.com/en/built/session-deck/index.md
- 저장소: https://github.com/nobles92ts-ship-it/session-deck
- 이 사이트 안내(AI용): https://aitryed.com/ko/llms.txt

---

Session Deck은 여러 PC의 Paseo 채팅을 프로젝트별로 묶어 한 화면에 띄우는 플러그인입니다. 예를 들어 데스크톱의 구현 세션과 노트북의 테스트 세션을 같은 덱에 넣고 좌우로 나눠 볼 수 있습니다. 덱 이름 옆에 진행 중인 세션이나 확인할 일이 있다는 표시도 뜹니다.

<figure style="margin:24px 0">
  <a href="/images/session-deck/add-session.png"><img src="/images/session-deck/add-session.png" width="1160" height="744" style="display:block;max-width:100%;height:auto" alt="데스크톱과 노트북의 세션을 검색해 덱에 추가하는 화면"></a>
  <figcaption style="margin-top:8px;font-size:0.875em">‘덱에 추가’ 화면입니다. 공개용 예시 데이터이며, 이미지를 누르면 원본 크기로 열립니다.</figcaption>
</figure>

## 설치한 호스트에서 덱을 열 수 있습니다

Paseo 0.21.3 이상에서 데스크톱과 웹을 지원합니다. 배치를 저장할 호스트에서 다음 명령을 실행하세요.

```sh
paseo plugin add git:nobles92ts-ship-it/session-deck --ref v0.1.0
```

1. Paseo 왼쪽 사이드바에서 <strong>Session Deck</strong>을 엽니다.
2. 덱 이름 옆의 <strong>＋</strong>로 새 덱을 만듭니다.
3. 세션 줄의 <strong>＋ → 덱에 추가</strong>에서 연결된 호스트의 세션을 고릅니다.
4. 세션 제목을 화면 가장자리로 끌면 상하좌우로 나뉩니다. 경계선을 끌어 각 영역의 크기를 조정할 수 있습니다.

v0.1.0은 GitHub 설치와 실행을 확인한 버전이며 Paseo 공식 플러그인 목록에도 등록됐습니다. [공식 등록 PR](https://github.com/getpaseo/plugins/pull/5831)

## 여기부터는 자세한 기록입니다

### 배치는 설치한 호스트를 따라갑니다

덱의 배치와 꾸미기 설정은 설치한 호스트에 저장됩니다. 여러 PC에서 같은 배치를 보려면 각 클라이언트를 같은 호스트에 연결하세요. 원격 세션을 열려면 그 세션의 호스트도 연결돼 있어야 합니다. 웹에서 사용할 때는 HTTPS 또는 localhost로 접속하세요.

기본 단축키는 덱 전환에 `Ctrl+1~9`, 덱 안에서 세션 선택에 `Alt+1~9`입니다. Paseo 설정에서 키를 바꿀 수 있습니다. 덱에서 세션을 빼도 원래 대화는 Paseo에 남습니다.

### 사이드 플러그인은 연동을 지원해야 합니다

‘덱에 추가’에는 Session Deck 연동을 지원하고 Paseo에서 활성화된 사이드 플러그인만 표시됩니다. 사이드 플러그인은 별도로 설치해야 합니다. 모바일 앱은 v0.1.0의 지원 범위에서 제외됩니다.

[GitHub 저장소](https://github.com/nobles92ts-ship-it/session-deck) · [v0.1.0 한국어 사용법](https://github.com/nobles92ts-ship-it/session-deck/blob/v0.1.0/OVERVIEW.ko.md) · [Paseo 등록 신청 기록](https://github.com/getpaseo/plugins/issues/5830)
