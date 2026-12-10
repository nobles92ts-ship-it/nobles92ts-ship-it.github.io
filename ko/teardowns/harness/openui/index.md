# OpenUI — AI 답변이 눌러 볼 수 있는 화면이 되면

> 레고 비유로 시작해 AI 답변, QA 실패 분석, AI TRY 글 찾기를 하나씩 눌러 봅니다. 뒤에서는 OpenUI Lang의 스트리밍, 검증, 벤치마크, 실제 배포 비용을 확인합니다.

- 수치: 로컬 파서 검증 · 예시 3개
- 사람이 보는 화면: https://aitryed.com/ko/teardowns/harness/openui/
- 반대 언어: https://aitryed.com/en/teardowns/harness/openui/index.md
- 저장소: https://github.com/thesysdev/openui
- 출처(소개 쇼츠 · AI학과 민둥이): https://www.youtube.com/shorts/tmTtG91_Kf4
- 출처(OpenUI Lang 공식 문서): https://www.openui.com/docs/openui-lang/overview
- 출처(토큰 벤치마크): https://www.openui.com/docs/openui-lang/benchmarks
- 이 사이트 안내(AI용): https://aitryed.com/ko/llms.txt

---

## 다섯 살도 이해하는 OpenUI

레고 상자를 하나 줍니다. 상자에는 제목 블록, 표 블록, 버튼 블록이 들어 있습니다.

“오늘 할 일을 보여 줘.”

AI는 제목 아래에 목록을 놓고, 더 보고 싶은 곳에 버튼을 답니다. “두 가지를 비교해 줘”라고 하면 같은 상자에서 이번에는 표 블록을 꺼냅니다. <strong>OpenUI는 AI가 고른 블록을 실제로 눌러 볼 수 있는 화면으로 조립해 주는 도구입니다.</strong>

<div class="ex">
  <div><b>블록 상자</b><p>제목 · 표 · 버튼</p></div>
  <div class="o"><b>AI가 조립한 답</b><p>오늘 할 일 → 30분 시간표 → 다른 답 펼치기</p></div>
</div>

아래 세 예시는 이 글에 넣은 정적 시연입니다. 예시 질문을 누르면 준비된 답이 열립니다. QA 숫자는 가상 데이터입니다.

## 예시 1 · AI가 답을 화면으로 보여 준다

> 오늘 30분밖에 없는데, 문서 정리와 코드 리뷰 중 뭐부터 할까?

<details open>
<summary>AI 답변 보기</summary>

**코드 리뷰부터 20분.** 동료의 다음 작업이 리뷰를 기다린다면 먼저 막힌 곳을 풉니다. 마지막 10분은 문서 업데이트에 씁니다.

| 순서 | 할 일 | 배정 시간 |
| --- | --- | ---: |
| 1 | 코드 리뷰 | 20분 |
| 2 | 문서 정리 | 10분 |

</details>

<details>
<summary>리뷰를 기다리는 사람이 없다면?</summary>

문서를 15분 동안 정리하고, 남은 15분은 변경 범위가 작은 코드부터 리뷰합니다.

</details>

한 화면 안에 추천 한 줄, 시간표, 조건에 따라 달라지는 답이 함께 있습니다. 이 예에서 AI가 골라 쓰는 블록은 요약 카드와 표, 펼쳐 보기입니다.

## 예시 2 · QA 도구에서 늘어난 실패만 찾는다

> 어제보다 실패가 늘어난 기능과 재현 근거를 보여 줘.

가상 실행 두 건의 실패는 **3건 → 6건**입니다. 같은 실패가 반복된 항목과 이번에 새로 실패한 항목을 구분합니다.

| 기능 | 어제 | 오늘 | 증감 |
| --- | ---: | ---: | ---: |
| 로그인 | 1 | 3 | +2 |
| 결제 | 0 | 1 | +1 |
| 검색 | 2 | 2 | 0 |

<details>
<summary>로그인 실패 재현 근거 보기</summary>

- 가상 케이스 `AUTH-014`. 인증 코드 입력 화면에서 네트워크를 끊었다가 다시 연결한 뒤 재전송을 누릅니다.
- 기대 동작은 새 코드 한 건 발송입니다. 이 가상 기록에서는 재전송 버튼이 대기 상태에 멈췄습니다.
- 화면에는 실패 영상이나 실행 로그의 링크를 붙일 수 있습니다. 이 글에는 가상 관측을 적었습니다.

</details>

실패 건수, 케이스 ID, 증거 주소는 실행기가 만든 원장에서 가져옵니다. AI에게는 비교표와 재현 카드를 고르는 일을 맡깁니다. 숫자를 재계산하고 판정을 저장하는 권한은 집계 코드에 둡니다.

## 예시 3 · AI TRY에서 질문으로 글을 찾는다

미리 준비한 질문을 하나씩 눌러 보세요. 같은 글 목록을 놓고 질문마다 다른 답을 여는 작은 AI TRY 데모입니다.

<details name="aitry-openui-ko" open>
<summary>테스트케이스 만드는 도구부터 보고 싶어요</summary>

**tc-team**부터 보면 됩니다. 기획서를 읽어 테스트케이스를 만들고, 어디까지 검증하는지 원장으로 추적하는 도구입니다. [tc-team 분석 보기](/ko/built/tc-team/index.md)

</details>

<details name="aitry-openui-ko">
<summary>윈도우 설정을 한 화면에서 확인하려면?</summary>

**optimizerDuck** 분석을 열어 보세요. 윈도우 설정을 바꾸기 전에 어떤 값이 달라지고 어떻게 되돌릴 수 있는지 살펴봤습니다. [optimizerDuck 분석 보기](/ko/teardowns/qa/optimizer-duck/index.md)

</details>

실제 서비스로 만들면 모델은 사이트 색인에서 관련 글을 찾고, 앱은 등록된 카드에 제목과 링크를 채웁니다. 이 시연은 HTML만으로 열립니다. 공식 Playground에선 모델이 UI를 스트리밍하며 조립하는 과정도 볼 수 있습니다. [OpenUI 공식 Playground](https://www.openui.com/demo/openui-vs-json)

## 안쪽에서는 어떤 코드가 흐르나요

개발자가 컴포넌트 이름과 인자 타입을 등록하면, 프레임워크가 그 목록으로 모델 지침을 만듭니다. 모델은 OpenUI Lang을 한 줄씩 보내고, 파서가 코드를 읽어 렌더러에 넘깁니다. 화면에 쓰는 가상 컴포넌트로 줄이면 이런 모양입니다.

```text
root = Stack([title, comparison])
title = Title("어제보다 늘어난 실패")
comparison = FailureTable("run-today", "run-yesterday")
```

첫 줄의 `title`은 다음 줄이 와야 무엇인지 알 수 있습니다. 로컬에서 `@openuidev/lang-core` 1.2.1로 확인하니, 첫 조각에서 미해결이던 참조가 다음 줄에서 풀렸습니다. 등록하지 않은 컴포넌트와 초과 인자에는 파서 오류가 남았고 정상 제목은 결과 트리에 들어갔습니다.

이 동작은 두 가지에 도움이 됩니다. 화면을 일찍 그릴 수 있고, 한 조각이 잘못돼도 유효한 답이 남습니다. QA 화면이라면 마지막에 실패 표와 증거 링크가 전부 들어왔는지 별도로 검사해야 합니다. 필수 조각이 빠졌다면 원장의 기본 표를 보여 주면 됩니다. [OpenUI Lang 구성](https://www.openui.com/docs/openui-lang/overview) · [렌더러의 스트리밍 동작](https://www.openui.com/docs/openui-lang/renderer)

## 숫자와 배포 비용까지 보면

| 무엇을 비교했나 | 결과 | 적용할 때 볼 것 |
| --- | --- | --- |
| 같은 UI를 표현한 공급사 예제 7건 | OpenUI Lang 4,800토큰, Vercel json-render 10,180토큰 | 합산 출력 토큰 52.8% 감소 |
| 절감 폭이 가장 큰 연락처 폼 한 건 | Vercel json-render 대비 67.1% 감소 | ‘최대’ 수치가 나온 사례 |
| 전체 브라우저 배포본 0.2.4 | 로컬 gzip 실측 JS 약 884 KiB, CSS 약 38 KiB | React와 컴포넌트를 함께 넣은 번들 기준 |

토큰 벤치마크는 같은 UI를 여러 형식으로 바꿔 잰 값입니다. 모델이 답을 시작하기까지의 시간과 브라우저가 화면을 그리는 시간은 따로 재야 합니다. 작은 커스텀 번들의 크기도 직접 빌드해서 확인할 항목입니다. [벤치마크 방법](https://www.openui.com/docs/openui-lang/benchmarks) · [브라우저 번들 구성](https://github.com/thesysdev/openui/tree/main/packages/browser-bundle)

코어는 MIT 라이선스입니다. 직접 연결한 모델을 쓸 수 있고, 선택형 Gateway는 모델 출력의 문법·스키마 오류 수정과 제공자 장애 시 대체 경로를 제공합니다. AI TRY처럼 정적으로 배포하는 사이트에서 방문자별 실시간 답변을 만들려면 모델 요청과 키를 맡는 서버가 필요합니다. [MIT 라이선스](https://github.com/thesysdev/openui/blob/main/LICENSE) · [Gateway](https://www.openui.com/cloud/gateway) · [GitHub Pages의 정적 호스팅](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)

제가 먼저 볼 기준은 하나입니다. **같은 QA 실행 원장으로, 고정 표보다 원하는 실패 근거를 더 빨리 찾을 수 있는가.** 질문별 화면이 시간을 줄이고 원본 숫자와 링크도 그대로 살아 있다면, 그때 OpenUI를 넣을 자리가 생깁니다.
