# Freefall을 뜯어봤습니다 · 윈도우에서 어디까지 눌러 줄까

> 화면을 보고 클릭하는 MIT 오픈소스 에이전트입니다. GitHub 코드에서 화면 캡처, 모델 선택, 입력 경로를 따라가고, 윈도우에서 로컬 모델로 게임 설정 버튼을 찾게 해 봤습니다.

- 수치: v0.2.0 · Windows 프리뷰
- 사람이 보는 화면: https://aitryed.com/ko/teardowns/qa/freefall/
- 반대 언어: https://aitryed.com/en/teardowns/qa/freefall/index.md
- 출처(GitHub 저장소): https://github.com/walidboulanouar/freefall
- 출처(v0.2.0 설치 파일과 변경 내역): https://github.com/walidboulanouar/freefall/releases/tag/v0.2.0
- 이 사이트 안내(AI용): https://aitryed.com/ko/llms.txt

---

윈도우에서 Freefall에 게임 설정 톱니바퀴 하나를 찾아 달라고 했습니다. 로컬 모델을 붙여 세 번 실행했는데, 유효한 클릭 계획은 한 번도 나오지 않았습니다. 두 번째와 세 번째 실행에서도 종료까지 17~18초가 걸렸습니다.

Freefall은 음성이나 텍스트로 지시하면 화면을 보고 클릭이나 키 입력을 계획하는 앱입니다. 제작자는 OpenAI Skydive의 대안으로 소개합니다. MIT 라이선스로 코드가 공개돼 있고, v0.2.0에는 윈도우 설치 파일도 있습니다. [프로젝트 소개](https://github.com/walidboulanouar/freefall/tree/v0.2.0) · [MIT 라이선스](https://github.com/walidboulanouar/freefall/blob/v0.2.0/LICENSE) · [v0.2.0 릴리스](https://github.com/walidboulanouar/freefall/releases/tag/v0.2.0)

<figure style="margin:32px 0 28px;background:var(--card);border:1px solid var(--hair);border-radius:10px;padding:16px 8px 12px">
  <a href="https://github.com/walidboulanouar/freefall/blob/v0.2.0/assets/freefall-app-popover-light.png"><img src="/images/freefall/upstream-popover.webp" alt="Freefall 저장소의 macOS 앱 팝오버 화면" width="720" height="762" style="display:block;max-width:100%;width:350px;height:auto;margin-inline:auto" /></a>
  <figcaption style="margin-top:12px;font-size:12px;color:var(--gray);line-height:1.55">Freefall GitHub에 공개된 macOS 화면. 이미지에서 출처를 열 수 있습니다.</figcaption>
</figure>

## 화면이 클릭으로 바뀌는 과정

1. <strong>클라이언트가 화면과 UI 정보를 읽습니다.</strong> 윈도우 클라이언트는 Windows Graphics Capture로 화면을 받고, UI Automation으로 앱이 운영체제에 공개한 컨트롤을 읽습니다. Private 모드는 지정한 앱 창만 캡처합니다. [Windows 클라이언트 문서](https://github.com/walidboulanouar/freefall/blob/v0.2.0/clients/windows/README.md)
2. <strong>계획 모델이 클릭이나 키 입력을 제안합니다.</strong> 별도의 판정 모델도 붙일 수 있습니다. 예를 들어 커서 아래 후보가 여럿일 때, 빠른 판정 모델에 후보 목록을 주고 사용자가 가리킨 항목을 고르게 합니다. 저장소에는 Jev를 TypeSafe나 OpenRouter로 호출하는 코드가 있습니다. [계획 루프](https://github.com/walidboulanouar/freefall/blob/v0.2.0/src/freefall/brain/loop.py) · [Jev 어댑터](https://github.com/walidboulanouar/freefall/blob/v0.2.0/src/freefall/decide/jev.py)
3. <strong>클라이언트가 실행 조건을 검사합니다.</strong> 윈도우의 Dry-run은 입력 없이 계획을 확인합니다. Background는 UI Automation이나 대상 창 메시지로 조작합니다. v0.2.0 윈도우 클라이언트에는 전경을 직접 조작하는 Drive 모드 제한이 있습니다. [윈도우 실행 모드와 제한](https://github.com/walidboulanouar/freefall/blob/v0.2.0/clients/windows/README.md)

## 윈도우 설치와 모델 선택

| 질문 | GitHub에서 확인한 답 |
| --- | --- |
| 윈도우에서 설치할 수 있나? | v0.2.0에 x64 MSI가 있습니다. 서명되지 않은 프리뷰입니다. Linux도 프리뷰이고, macOS는 14 이상 Apple Silicon용 DMG가 있습니다. |
| Claude나 Codex가 필요한가? | 모델은 선택할 수 있습니다. Anthropic 경로, 로그인된 Codex CLI로 ChatGPT를 쓰는 경로, Ollama 같은 로컬 경로가 있습니다. Claude Code와 Codex가 MCP를 통해 Freefall에 작업을 맡기는 방법도 별도로 문서화돼 있습니다. |
| Qwen 계열 로컬 모델도 되나? | Ollama와 OpenAI 호환 서버 어댑터가 있고, 이번에는 Ollama의 Qwen3-VL 2B Instruct로 요청과 응답을 확인했습니다. Qwen4나 Claude·Codex의 클릭 정확도와 속도는 이 실험에서 측정하지 않았습니다. |

[설치 파일과 플랫폼 제한](https://github.com/walidboulanouar/freefall/releases/tag/v0.2.0) · [모델 및 MCP 설정](https://github.com/walidboulanouar/freefall/blob/v0.2.0/README.md) · [로컬 모델 어댑터](https://github.com/walidboulanouar/freefall/blob/v0.2.0/src/freefall/providers/openai_compatible.py)

## 게임 설정 버튼을 찾게 해 봤습니다

Windows의 Unreal Editor 플레이 화면에서 같은 목표를 세 번 줬습니다. 앱 한 개를 지정해 캡처하고, 입력을 보내지 않는 Dry-run으로 설정 버튼의 클릭 계획을 확인했습니다. 모델 서버는 같은 PC에서 실행했습니다.

| 실행 | 첫 모델 응답 | 실행 전체 | 관측 |
| --- | ---: | ---: | --- |
| 첫 실행 | 8.906초 | 22.296초 | 화면 밖 좌표와 `stale_target` 거절 |
| 두 번째 | 2.672초 | 18.022초 | 모델이 출력한 클릭 명령을 파서가 거절 |
| 클릭 문법 예시를 준 뒤 | 2.625초 | 17.336초 | 문법 거절은 사라졌고 `stale_target`이 6회 발생 |

세 번 모두 유효한 목표 클릭 계획을 확인하지 못했습니다. 마지막 오류가 발생한 구체적인 원인은 확인하지 못했습니다. 실행 전체 시간은 클라이언트 시작부터 종료까지이며, 실제 클릭 뒤 게임이 반응하는 데 걸리는 시간과 사람 대비 속도는 측정하지 않았습니다.

## 한 장을 판독할 때와 게임을 조작할 때

별도로 Jev 1.14.0에 합성 UI 7장을 보내 가장 앞에 뜬 팝업의 유형을 고르게 했습니다. 7장 모두 기대값과 일치했고, 이미지 읽기부터 응답 수신까지 전체 중앙값은 630ms였습니다. 이 시험은 Jev를 직접 호출했습니다. Freefall에서 Jev를 붙였을 때의 클릭 속도나 실제 게임 화면 판독률은 아직 측정하지 않았습니다.

게임 QA에서 버튼의 위젯 이름과 기대 상태를 알고 있다면 테스트 러너가 두 상태를 직접 확인할 수 있습니다. 화면으로만 구분할 수 있는 팝업에는 판독 모델을 붙여 팝업 종류를 고르게 하고, 각 유형에 대응하는 조작을 테스트 스크립트에서 정해 두는 방식이 맞습니다. 이번 실측의 범위는 Freefall의 클릭 계획 시도와 Jev의 합성 화면 분류까지입니다.
