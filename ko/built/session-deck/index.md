# Session Deck

> 여러 AI 채팅을 한 화면에 나란히 놓고, 폴더처럼 묶어서 봅니다.

- 수치: Paseo v0.21.3+
- 사람이 보는 화면: https://aitryed.com/ko/built/session-deck/
- 반대 언어: https://aitryed.com/en/built/session-deck/index.md
- 저장소: https://github.com/nobles92ts-ship-it/session-deck
- 이 사이트 안내(AI용): https://aitryed.com/ko/llms.txt

---

Session Deck은 여러 AI 채팅을 한 화면에 나란히 놓고 보는 도구입니다. AI에게 일을 시키는 프로그램인 <strong>Paseo</strong>에 덧붙여 쓰는 플러그인, 그러니까 기능을 더해 주는 부품입니다.

책상을 떠올려 보세요. 서류를 한 장씩 서랍에서 꺼내 보는 대신, 같은 일에 필요한 서류를 책상 위에 펼쳐 두는 겁니다. 다른 일을 할 때는 책상째로 바꿉니다. 이 책상 하나가 <strong>덱</strong>입니다.

<figure style="margin:24px 0">
  <a href="/images/session-deck/overview-ko.png"><img src="/images/session-deck/overview-ko.png" width="1280" height="860" style="display:block;max-width:100%;height:auto" alt="위쪽에 홈페이지와 게임 덱이 있고, 아래 화면이 둘로 나뉘어 로그인 고치기 채팅과 첫 화면 디자인 채팅이 나란히 보입니다."></a>
  <figcaption style="margin-top:8px;font-size:0.875em">① 덱 ② 세션 ③ 나란히 놓은 다른 세션. 예시 채팅이며, 그림을 누르면 크게 열립니다.</figcaption>
</figure>

## 낱말 세 개만 알면 됩니다

| 낱말 | 쉽게 말하면 | 화면에서 찾기 |
|---|---|---|
| <strong>세션</strong> | AI와 나누는 채팅 하나 | 채팅 위의 이름표 |
| <strong>덱</strong> | 채팅을 모아 둔 책상 | 맨 윗줄의 이름 |
| <strong>영역</strong> | 나눈 화면의 한 칸 | 채팅이 보이는 칸 |

## 설치는 명령 한 줄이면 끝납니다

이 글을 Session Deck의 <strong>?</strong> 버튼으로 열었다면 이미 설치된 것이니 다음 절로 넘어가세요.

Paseo 0.21.3 이상이 필요합니다. Paseo가 켜져 있는 PC에서 터미널(명령을 글자로 입력하는 창)을 열고 아래 줄을 붙여 넣으세요.

```sh
paseo plugin add git:nobles92ts-ship-it/session-deck --ref v0.3.0
```

설치가 끝나면 Paseo 왼쪽 사이드바에 <strong>Session Deck</strong>이 생깁니다. PC가 여러 대여도 이 명령은 한 대에서만 실행합니다.

## 첫 덱은 네 걸음이면 만들어집니다

1. <strong>책상 만들기.</strong> 사이드바에서 Session Deck을 열고, 맨 윗줄 덱 이름 옆의 <strong>＋</strong>를 누릅니다.
2. <strong>쓰던 채팅 올려놓기.</strong> 채팅 이름이 있는 줄의 <strong>＋</strong>를 누르면 ‘덱에 추가’ 창이 뜹니다. 목록에서 채팅을 고르세요.
3. <strong>옆에 하나 더 놓기.</strong> 채팅 이름을 마우스로 잡아 화면 오른쪽 끝으로 끌고 갑니다. 놓으면 화면이 둘로 나뉩니다. 위, 아래, 왼쪽도 같습니다.
4. <strong>크기 맞추기.</strong> 두 칸 사이의 선을 잡고 끕니다. 선을 두 번 누르면 다시 같은 크기가 됩니다.

채팅을 다른 책상으로 옮기고 싶다면 이름을 잡아 맨 윗줄의 다른 덱 이름 위에 놓으세요.

## 새 채팅도 덱 안에서 바로 시작합니다

채팅 줄의 <strong>＋</strong>를 누르고 <strong>새 세션 시작</strong>을 고르세요. 폴더, 이름, 사용할 AI를 차례로 정한 다음 <strong>이 덱에서 시작</strong>을 누르면 됩니다.

<figure style="margin:24px 0">
  <a href="/images/session-deck/create-ko.png"><img src="/images/session-deck/create-ko.png" width="1280" height="860" loading="lazy" style="display:block;max-width:100%;height:auto" alt="새 세션 시작 창에서 프로젝트 폴더, 이름, 제공자와 모델을 차례로 고릅니다."></a>
  <figcaption style="margin-top:8px;font-size:0.875em">① AI가 일할 폴더 ② 채팅 이름 ③ 사용할 AI와 모델. ‘제공자’는 Claude처럼 AI를 제공하는 쪽입니다.</figcaption>
</figure>

## 점과 원을 보면 누가 나를 기다리는지 압니다

채팅을 하나씩 열어 볼 필요가 없습니다. 이름 옆의 표시만 보세요.

| 표시 | 뜻 | 할 일 |
|---|---|---|
| 도는 원 | AI가 일하는 중 | 기다리면 됩니다 |
| 빨간 점 | 끝났는데 아직 안 읽었거나, 내 답을 기다리는 중 | 열어서 확인하세요 |
| 표시 없음 | 새 소식 없음 | 그대로 두세요 |

덱 이름 옆에도 같은 표시가 뜹니다. 그래서 다른 덱을 보고 있어도 놓치지 않습니다.

<figure style="margin:24px 0">
  <a href="/images/session-deck/buttons-ko.png"><img src="/images/session-deck/buttons-ko.png" width="1280" height="860" loading="lazy" style="display:block;max-width:100%;height:auto" alt="연필은 꾸미기, 더하기는 채팅 추가, 세로선 네모는 좌우 분할, 가로선 네모는 상하 분할, 대각선 화살표는 크게 보기입니다."></a>
  <figcaption style="margin-top:8px;font-size:0.875em">채팅 위 버튼이 하는 일입니다. 마우스를 올려도 이름이 나옵니다.</figcaption>
</figure>

## 채팅 이름과 세션 이름은 항상 같습니다

Paseo 사이드바에서 부르는 이름과 덱 안에서 부르는 이름이 다르면 헷갈립니다. 그래서 둘을 하나로 맞췄습니다. 한쪽을 바꾸면 다른 쪽도 바뀝니다.

<figure style="margin:24px 0">
  <a href="/images/session-deck/names-ko.png"><img src="/images/session-deck/names-ko.png" width="1280" height="860" loading="lazy" style="display:block;max-width:100%;height:auto" alt="사이드바의 로그인 고치기 채팅과 덱 안의 로그인 고치기 세션이 같은 이름입니다."></a>
  <figcaption style="margin-top:8px;font-size:0.875em">① 사이드바의 채팅 이름과 ② 덱 안의 세션 이름은 같습니다.</figcaption>
</figure>

<strong>덱 이름은 별개입니다.</strong> 책상에 붙이는 이름이라 ‘홈페이지’, ‘이번 주 할 일’처럼 마음대로 지으면 됩니다. 이름을 두 번 누르면 바꾸는 창이 열립니다.

## 자주 묻는 것들

<strong>덱에서 세션을 닫으면 채팅이 지워지나요?</strong><br>아닙니다. 책상에서 치울 뿐이고, 대화는 Paseo에 그대로 남습니다.

<strong>다른 PC의 채팅도 볼 수 있나요?</strong><br>네. 그 PC가 켜져 있고 Paseo에 연결되어 있으면 됩니다. 아래의 ‘도우미’까지 설치하면 다른 PC의 이름 바꾸기도 됩니다.

<strong>휴대폰에서도 되나요?</strong><br>Paseo 모바일 앱은 지원하지 않습니다. 데스크톱 앱이나 웹에서 쓰세요.

<strong>한 채팅만 크게 보고 싶어요.</strong><br>채팅 줄 오른쪽의 대각선 화살표를 누르세요. 다시 누르면 원래대로 돌아옵니다.

<strong>더 빨리 바꾸는 방법이 있나요?</strong><br>`Ctrl+1~9`는 덱을, `Alt+1~9`는 세션을 바꿉니다. 키는 Paseo의 설정 → 단축키에서 바꿀 수 있습니다.

<strong>그림이 다시 로딩돼요.</strong><br>덱끼리 오갈 때는 최근에 본 채팅을 열어 둔 채로 유지합니다. Session Deck 화면을 아예 떠났다가 돌아오면 그림을 다시 불러옵니다. 아직 해결하지 못한 부분입니다.

## 여기부터는 자세한 기록입니다

### 배치는 설치한 PC를 따라갑니다

덱의 배치와 꾸미기 설정은 설치한 PC(호스트)에 저장됩니다. 여러 PC에서 같은 덱을 보려면 모두 그 호스트에 연결하세요. 원격 세션을 열려면 그 세션의 호스트도 연결돼 있어야 합니다. 웹에서는 HTTPS 또는 localhost로 접속하세요.

### 다른 PC에는 작은 도우미를 설치합니다

도우미는 다른 PC에 있는 채팅의 탭 이름을 바꾸고 하위 에이전트 목록을 읽어 오는 작은 플러그인입니다. Session Deck 본체를 설치하지 <strong>않은</strong> PC에서 실행하세요.

```sh
paseo plugin add git:nobles92ts-ship-it/session-deck:companion --ref v0.3.0
```

### 한 워크스페이스에 세션이 여럿이면 첫 세션이 이름을 맞춥니다

워크스페이스는 Paseo 사이드바의 한 줄입니다. 그 안에 세션이 여럿이면 첫 세션이 사이드바 이름을 따르고, 나머지는 각자의 탭 이름을 유지합니다.

### 이미지와 정보는 이렇게 다룹니다

꾸미기에 쓰는 PNG, JPEG, WebP 이미지는 10MB까지 고를 수 있고, 크기를 줄여 저장합니다. 덱 이름, 세션과 PC 식별자, 제목, 넣은 이미지는 설치한 PC의 플러그인 설정에 저장되므로 그 설정을 열 수 있는 사람은 볼 수 있습니다. 대화 내용과 로그인 정보는 복사하지 않습니다.

탭 이름을 바꿀 때는 그 채팅이 있는 PC에서 Paseo 명령줄 도구를 실행합니다. 하위 에이전트 목록은 그 PC의 Paseo 데이터베이스 파일에서 읽습니다.

### 사이드 플러그인은 연동을 지원해야 합니다

‘덱에 추가’에는 Session Deck 연동을 지원하고 Paseo에서 활성화된 사이드 플러그인만 표시됩니다. 사이드 플러그인은 별도로 설치해야 합니다.

[GitHub 저장소](https://github.com/nobles92ts-ship-it/session-deck) · [공식 등록 PR](https://github.com/getpaseo/plugins/pull/5831) · [Paseo 등록 신청 기록](https://github.com/getpaseo/plugins/issues/5830)
