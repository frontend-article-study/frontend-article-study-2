출처 : https://www.youtube.com/watch?v=O_zcc6Xl12g

SpaceXSI 개발자 poteto가 AI Engineer Code Summit 2026에서 한 발표를 정리했습니다.

## 한 줄 요약

**에이전트를 고칠 때마다 그 교정을 프롬프트가 아닌 코드(린트·타입·아키텍처·검증)로 남겨라.** 그렇게 신뢰할 수 있는 환경을 쌓아야 생산량이 폭증해도 품질이 유지된다.

# 슬롭을 금으로: 발표자의 주장

- 발표자는 지난달 혼자서 PR 3,000개를 프로덕션에 배포함
- Grok Bot 팀은 한 달에 11,000건의 PR을 배포했고 되돌리기 비율은 약 0.5%
- 발표자의 명제 : 소프트웨어 엔지니어의 일은 **생산성을 크게 늘리면서도 코드 품질을 유지하거나 오히려 높이는 방법을 찾는 것**
- 이걸 "소프트웨어 팩토리"라고 부르기도 하지만, 발표자는 **신뢰(trust)** 의 문제로 정리함
    - 맹목적인 신뢰가 아니라, 에이전트가 옳은 일을 할 거라고 믿을 수 있도록 **에이전트의 환경에 투자**하는 것
    - 발표자는 수천 개의 PR(상당수는 자는 동안)을 내보낼 수 있는 수준까지 6개월이 걸렸다고 함

# 신뢰 피라미드: 어디에 시간을 쓸 것인가

발표자는 에이전트 환경을 역피라미드로 설명한다. 위로 갈수록 시간을 먼저, 많이 투자해야 하는 영역이다.

<img width="991" height="554" alt="image" src="https://github.com/user-attachments/assets/30d9b7d7-7a92-47dd-985a-33f78ebaecc8" />


- Codebase, Static analysis : 코드에 직접 담긴 **결정론적(deterministic)** 레이어. 에이전트가 할 수 있는 일을 제약해서 기본값으로 옳은 일을 하게 강제함
    - ex) 좋은 API 설계, 아키텍처, 린트 규칙, 타입 시스템, 컴파일러, 여러 종류의 테스트
- Verification : 런타임 검증과 형식 검증을 포함. 버그를 찾고, 시스템이 지켜야 할 속성과 불변식(invariant)을 확인함. 에이전트가 개발자의 의도·목표를 제대로 이해했는지 확인하는 수단이기도 함
- Prose : 문장으로 작성하는 안내. 판단이 필요한 상황에 쓰임
    - ex) 규칙, 스킬, AGENTS.md

# 코드베이스를 에이전트가 따를 기반으로 만들기

- 에이전트의 출력 품질은 입력 품질에 달려 있고, **코드베이스는 에이전트의 가장 큰 입력**임

    ⇒ 에이전트를 교정할 때 `AGENTS.md`에 한 줄 추가하는 대신 **결정론적 체크로 바꿀 수 없는지** 먼저 고민해야 함 (코드로 있어야 재현 가능하고 믿을 수 있음)

- 정원 비유 : 코드베이스의 제약과 가드레일은 새 코드가 그 주변으로 자라나는 **콘크리트 기초** 역할을 함
- 반대로 우회 코드, 안티패턴, deprecated 코드, 기술 부채가 남아 있으면 에이전트는 그걸 "이 코드베이스의 확립된 패턴"으로 보고 그대로 복사함

    ⇒ 잡초처럼 순식간에 퍼짐

    ⇒ 에이전트가 항상 좋은 것만 베끼도록 코드베이스를 최대한 깨끗하게 유지해야 함

# 아키텍처와 린트 규칙으로 문제 예방하기

Dune은 Grok Bot 팀이 유기적인 아키텍처를 구현하려고 만든 클라이언트 프레임워크다. 발표자는 "Electron 앱을 위한 Next.js 같은 것"이라고 소개하며, 기술적으로 특별한 건 없고 데스크톱 앱을 만들며 얻은 교훈을 제약과 린트 룰로 박아 넣었다는 점이 핵심이라고 한다.

## 1. 미묘한 판단이 필요한 API는 금지한다

- 교훈 : **잘 쓰려면 뉘앙스가 필요한 것은 슬롭으로 이어지기 쉬움**
- 대표 예시가 React의 `useEffect`. 사용에 세심한 판단이 필요하며 오용이 매우 흔하고, 에이전트도 잘 못 씀
    - **`useEffect`가 왜 오용되기 쉬운가** : React 공식 문서는 Effect를 React 패러다임 밖으로 나가는 탈출구(escape hatch)로 설명한다. Effect는 React 밖의 외부 시스템(비 React 위젯, 네트워크, 브라우저 DOM 등)과 컴포넌트를 동기화할 때 쓰는 도구이고, 외부 시스템 없이 props나 state가 바뀔 때 다른 state를 갱신하는 용도라면 Effect가 필요 없다. 그런데 실제로는 렌더링용 데이터 변환을 Effect + state로 처리하는 경우가 흔해서 불필요한 렌더가 추가로 일어난다.

    ⇒ 제품 코드에서는 `useEffect`를 금지하고, Dune API 내부의 일부 위치에서만 허용

    ⇒ 이 문제를 코드 검토에서 찾아내야 하는 상황 자체가 사라짐

예를 들어 아래처럼 린트 룰로 `react`에서 `useEffect`를 가져오는 것 자체를 막을 수 있다. (ESLint `no-restricted-imports`)

```javascript
// eslint.config.js
export default [
  {
    // 제품 코드에만 적용
    files: ['src/product/**/*.{ts,tsx}'],
    rules: {
      'no-restricted-imports': ['error', {
        paths: [{
          name: 'react',
          importNames: ['useEffect'],
          // 에이전트가 읽을 에러 메시지에 "대신 무엇을 써야 하는지"를 적어 둠
          message: '제품 코드에서 useEffect는 금지. 파생 값은 렌더 중에 계산하고, 외부 동기화는 프레임워크 API를 사용할 것.',
        }],
      }],
    },
  },
];
```

## 2. 디렉터리 구조로 맥락을 준다

- Cursor(Electron 앱)에서 본 안티패턴 : 에이전트가 메인 스레드 코드를 렌더러 스레드 쪽에 import해서 long task와 버벅임(jank)이 생김
- Grok Bot / Dune에서는 이걸 철저히 관례화함
    - 최상위 디렉터리를 `electron-renderer`, `electron-main`으로 나눔
    - 두 디렉터리 사이의 import는 의존성 그래프 분석기와 린트 룰로 금지

    ⇒ 설정은 단순하지만 리뷰에서 신경 쓸 거리가 하나 줄어듦

## 3. 주석을 금지하고 린트 에러 메시지로 대체한다

- 에이전트는 문서, 코드 주석, rules, skills 같은 마크다운 문서를 **옳은 일을 하지 않은 것에 대한 변명을 적어두는 곳**으로 쓰기도 함
- 또 사소한 교정 하나에 과하게 반응해서, 절대 깨면 안 되는 규칙처럼 취급하기도 함
- Cursor 사례 : 에이전트가 `setTimeout`, `requestAnimationFrame`, `requestIdleCallback` 같은 명령형 타이머를 땜질용으로 남발함
    - 근본 원인은 VS Code의 명령형 스타일과 React의 선언형 스타일 사이의 아키텍처 충돌
    - 타이머가 빠르게 생성·파괴되면 major GC가 자주 일어나 렉과 jank가 생김
    - 최악은 에이전트가 "이 땜질이 왜 정당한지" 설명하는 주석을 달아두면서, 그 패턴이 정당한 것처럼 퍼져나갔다는 점

    ⇒ 아키텍처 선택이 클라이언트 성능과 에이전트 성능을 동시에 망침

- 그래서 Grok Bot에서는 **주석의 99%를 금지**함
    - 주석은 금방 낡고, 사람도 주석 슬롭은 잘 안 읽음
    - 에이전트에게 "어려우니까 안 해도 된다"는 탈출구를 줌
    - 무엇보다 **주석은 강제할 수 없음**. "다음 에이전트에게 이렇게 하지 말라고 알려주자"는 선의는 결국 믿을 수 있는 장치가 되지 못함
- 대신 Dune에는 **근본 원인을 고치라고 안내하는 친절한 에러 메시지**를 가진 린트 룰을 둠

⇒ 일반 원칙 : **에이전트를 교정할 때마다 그 교정을 결정적 검사로 바꾸거나, 더 나은 API 설계·아키텍처로 리팩토링하면서 문제를 카테고리째 없앤다.** 이걸 충분히 반복하면 코드 리뷰에서 볼 게 줄어들고, 어느 순간 리뷰할 게 거의 남지 않아 에이전트가 대부분의 PR을 스스로 머지하게 됨

# 검증 : 리뷰는 검증 산출물을 보는 일이 된다

- 검증은 에이전트를 더 자율적으로 만들고 결과물에 대한 신뢰를 높이는 핵심
- 팀의 코드 리뷰는 이제 영상, 스크린샷, 다이어그램, 형식 검증 결과 같은 **검증 산출물(verification artifact)을 보는 일**로 줄어들었음

## 런타임 검증

- 에이전트가 직접 코드를 실행하고, 사람이 쓰는 디버깅 도구(Chrome DevTools Protocol 등)를 쓰게 하는 것
- **기능 지도(feature map)** : 사용자 관점에서 앱의 모든 기능을 정리한 사이트맵 같은 문서

    ⇒ "왼쪽 사이드바의 그거" 같은 말을 에이전트가 추측할 필요가 없어짐. 사람과 에이전트가 같은 어휘를 공유하게 됨

- 런타임 검증 스킬 안에 **커스텀 CLI**를 둬서 에이전트가 매번 같은 CLI·드라이버를 재사용함

    ⇒ 토큰 사용량이 줄고, CLI 자체도 테스트 가능해짐

## 형식 검증(formal verification)

- 여러 기기·플랫폼에 걸친 알림 같은 주요 사용자 플로우는 **TLA+** 로 모델 체킹
    - 모델 검사 : 시스템의 동작을 모델로 표현하고 그 모델이 정해 둔 조건을 만족하는지 확인하는 방법
- 특정 알고리즘을 증명할 때는 **Lean**도 사용 ⇒ 직접 만든 가상화(virtualization) 라이브러리에는 Lean으로 깜빡임·떨림(flicker/jitter)이 없음을 증명함
- 위 두 방식은 실험 중이며 이미 여러 버그를 찾음. 다만 만능 해결책은 아니며 에이전트 환경에 더하는 여러 도구와 검증 층 가운데 하나로 다룸
- UI에 대해서도 속성 기반 테스트(property-based testing)를 검토하기 시작했고, **Bombadil** 이라는 라이브러리로 이미 UI 버그를 몇 개 잡음

> [!NOTE]
> **속성 기반 테스트** : 특정 입력의 기대 결과를 적는 예시 기반 테스트(ex: Playwright, Cypress)와 달리, "시스템이 일반적으로 어떻게 동작해야 하는가"를 속성으로 적어두고 도구가 무작위·체계적인 액션 시퀀스로 상태 공간을 탐색하며 속성이 깨지는지 찾는 방식
>
> ex) "잔액은 절대 음수가 되지 않는다", "거절된 출금은 아무것도 바꾸지 않는다"

## 하나의 사례로 보는 검증 계층 : TLA+ · Lean · Bombadil

발표에 나온 세 도구는 모두 "지켜야 할 규칙을 적어두면 도구가 깨지는 경우를 찾는다"는 점에서 비슷해 보이지만, **검증하는 계층이 다름**. 발표에 나온 사례(여러 기기 알림, 가상화 라이브러리)를 하나로 묶어 각 도구가 어디를 맡는지 정리해 봄

**사례** : 폰과 노트북에서 같이 쓰는 앱의 **알림함**. 한 기기에서 알림을 읽으면 다른 기기에도 반영되고, 알림 목록은 가상 스크롤(virtualized list)로 그린다.

### ① 설계 계층 — TLA+ : 규칙 자체가 맞는가

- 검사 대상 : 앱 코드가 아니라, "기기 d가 알림을 읽음", "기기 d가 서버와 동기화함" 같은 **동작 규칙을 옮겨 적은 모델**
- 적는 것 : 동작 규칙 + 어떤 순서로 굴러가도 지켜져야 할 규칙(불변식)

```
\* 동기화 : 기기 d가 자기 로컬 상태로 서버를 덮어씀
Push(d) == serverRead' = localRead[d]

\* 불변식 : 한 번이라도 읽힌 알림은 서버에서 계속 '읽음'이어야 함
NeverUnread == everRead => serverRead
```

- TLC 모델 체커가 가능한 모든 동작 순서를 기계적으로 전부 적용해 보며 불변식이 깨지는 순서를 찾음
    - 기기 2대, 값은 참/거짓뿐인 작은 모델이라 상태 수가 유한해서 끝까지 셀 수 있음
- 이 사례에서 찾는 것 : **폰에서 읽음 → 아직 안 읽은 노트북이 동기화 → 서버가 다시 '안 읽음'** 이 되는 반례

    ⇒ 코드를 짜기 전에 "덮어쓰기" 방식의 동기화 설계가 틀렸다는 걸 알 수 있음. 합치기(한쪽이라도 읽었으면 읽음) 방식으로 설계를 고치고 다시 돌리면 위반이 없음을 확인

- 못 잡는 것 : 모델은 설계를 단순화한 것이라, **실제 코드가 이 설계대로 짜였는지**는 모름
    - 스펙과 코드는 연결돼 있지 않음. 설계는 "합치기"로 고쳤는데 코드는 여전히 덮어쓰기로 짰다면 TLA+는 알 수 없음

        ⇒ 코드만 고치고 스펙을 안 고치면 문서처럼 어긋날 수 있음

    - 그래도 쓰는 이유는 **설계 버그가 가장 비싸고 가장 안 잡히기 때문**. 덮어쓰기 버그는 특정 타이밍에만 터져서 코드 리뷰로도 테스트로도 잘 안 보이고, 운영에서 "읽은 알림이 가끔 다시 떠요" 같은 재현 안 되는 리포트로 나타남. 이런 버그를 코드를 짜기 전에 확실히 잡는 게 TLA+의 역할.
    - 실제 테스트 코드로는 조건 재현이 어려운 문제도 있음 → 실제 코드에는 "응답 A가 B보다 늦게 도착"을 테스트에서 만들려면 타이밍을 강제로 조작하는 장치가 필요한데 그런 걸 기기 수 × 동작 수 × 가능한 순서만큼 다 짜는 건 사실상 불가능함. TLA+ 모델은 실제 코드를 버리고 단순화했기 때문에 모든 순서를 볼 수 있음.
    - 이미 돌아가는 코드에서 재현 안 되는 버그가 나면, 지금 코드가 하는 일을 거꾸로 스펙으로 옮겨 적어 원인이 되는 순서를 찾기도 함. 에이전트가 이 "코드 → 스펙" 번역을 맡을 수 있게 되면서 이 방식이 훨씬 쉬워짐

### ② 알고리즘 계층 — Lean : 이 함수가 모든 입력에서 맞는가

- 검사 대상 : 알림 목록을 가상 스크롤로 그릴 때 **첫 번째로 그릴 아이템 인덱스를 계산하는 함수 내부 알고리즘**
- 적는 것 : 함수 + "이 함수는 항상 ~하다"는 명제와 그 증명

```lean
-- ① 함수 정의 : 검증할 함수
--    TS로 치면 function clampIndex(i, count) { return Math.min(i, count - 1) }
--    Nat은 0 이상의 정수
def clampIndex (i count : Nat) : Nat := min i (count - 1)

-- ② 명제 : 이 함수가 지켜야 할 성질
--    "어떤 i, count든 count가 0보다 크면(h), clampIndex i count는 count보다 작다"
--    = 알림이 1개 이상이면, 계산된 인덱스는 항상 유효한 알림 번호다
--    Lean은 "적힌 명제가 참"인지만 보장하므로, 명제가 의도를 정확히 담았는지는 사람이 검토해야 함
theorem clampIndex_lt (i count : Nat) (h : 0 < count) :
    clampIndex i count < count := by
  -- ③ 증명 : 왜 참인지 보여주는 단계. Lean이 빈틈없는지 검사함
  unfold clampIndex   -- 함수 이름을 본문으로 풀어 씀 → min i (count - 1) < count
  omega               -- 남은 산술은 자동 계산기가 따짐 (min ≤ count - 1 < count)
```

- Lean이 증명이 맞는지 검사함. 통과하면 몇 개 값만 확인하는 테스트와 달리 **모든 i, count 조합**에서 인덱스가 범위 안임이 보장됨
- 다른 언어로 짠 알고리즘을 Lean으로 검증해 엣지케이스를 찾는 흐름
    1. 에이전트가 원본 함수를 Lean으로 옮기면서 원본 함수가 지켜야 할 성질을 명제로 변환
    2. 컴파일 단계에서 증명이 통과하지 못하면 에러 → 명제를 깨뜨리는 반례가 있을 수 있다는 신호. 실패한 지점을 따라가 반례 후보를 찾음
    3. 반례를 원본 코드에서 재현해, 코드 버그인지 Lean 작성 단계의 실수인지 가름
    4. 버그면 원본 코드를 고치고 반례를 테스트로 남김. 증명을 통과시키려고 명제를 약하게 만들지 않음

    ⇒ 원본 언어에서는 경고 없이 넘어가는 경계 케이스를, Lean은 증명이 안 되면 컴파일 단계에서 막아 강제로 드러냄

    단, pstack은 원본 언어에 코드를 직접 검증하는 도구가 없으면 Lean 복사본보다 실제 코드를 생성된 입력으로 테스트하라고 권함. Lean은 모든 크기에서 성립해야 하는 성질에 쓰는 쪽

- 한계 : Grok Bot 같은 TS 앱이라면 Lean 쪽은 TS 함수를 옮긴 복사본이라, 실제 코드와 어긋날 수 있음
    - 그래도 쓰는 이유 : 같은 언어의 테스트는 **고른 입력**만 확인하고, 무작위 입력을 만드는 속성 기반 테스트도 드물게만 나오는 경계 조합은 놓칠 수 있음. Lean은 **모든 입력**에 대해 성립하지 않으면 증명 자체가 안 되므로, 빠뜨린 케이스가 컴파일 단계에서 드러남

        ⇒ TLA+가 **모든 순서**를 본다면, Lean은 **모든 입력**을 봄

    - 대신 증명 작성 비용이 커서 단순한 함수는 테스트로 충분함. 경계 케이스 하나에 화면이 깨지는 복잡한 알고리즘(ex: 가상화 라이브러리)에 씀

### ③ 실제 UI 계층 — Bombadil : 진짜 화면이 규칙을 지키는가

- 검사 대상 : 실제로 빌드해서 띄운 앱. **실제 브라우저**에서 돌림
- 적는 것 : 화면에서 읽어올 값 + 어떤 조작을 해도 항상 참이어야 할 속성

```ts
import { extract, always } from "@antithesishq/bombadil";
export * from "@antithesishq/bombadil/browser/defaults";

// 센서 : 화면에서 값을 읽어옴
//  Bombadil이 조작할 때마다 브라우저 안에서 다시 실행됨 (data 속성은 예시용 마크업)
const total = extract(state =>      // 화면에 표시된 알림 총개수
  Number(state.document.querySelector("[data-notification-total]")?.textContent ?? 0));
const rendered = extract(state =>   // 지금 실제로 그려진 알림 아이템 개수
  state.document.querySelectorAll("[data-notification-item]").length);

// 규칙 : 어떤 순간에도 참이어야 함 (.current = 센서가 지금 읽은 값)
//  "알림이 0개이거나, 그려진 아이템이 1개 이상"
//  = 알림은 있는데 화면이 비어 있는 순간이 생기면 위반
export const listNeverBlank = always(() =>
  total.current === 0 || rendered.current > 0);

// 클릭·스크롤 코드는 없음. 조작은 Bombadil이 만들어냄
```

- 돌아가는 방식 : `bombadil browser test 앱URL spec.ts`로 실행 (로컬·CI)
    1. 진짜 브라우저로 앱을 열고 첫 화면 상태를 캡처 → 센서(`extract`)가 값을 읽고 규칙(`always`)을 검사
    2. 현재 화면에서 할 수 있는 조작(클릭, 입력, 스크롤 등) 중 하나를 골라 실행. 어떤 조작을 만들지는 액션 생성기가 정하고, 스펙 파일에서 직접 정의할 수도 있음
    3. 조작 후 새 상태를 캡처 → 센서 재실행 → 규칙 재검사. 이걸 계속 반복
    4. 규칙이 깨지는 상태가 나오면, 거기까지 **어떤 조작을 어떤 순서로 했는지** 보고

    ⇒ Playwright는 내가 쓴 시나리오 끝에서만 검사하지만, Bombadil은 내가 안 쓴 조작 순서를 만들어내며 **매 상태마다** 검사함

- `always` 외에 시간 조건도 적을 수 있음
    - ex) `eventually(() => errorMessage.current === null).within(5, "seconds")` : 에러 메시지는 5초 안에 사라져야 함
- 이 사례에서 찾는 것 : ex) 빠르게 스크롤하는 도중 다른 기기에서 알림이 지워져 목록이 한순간 빈 화면이 되는 경우

    ⇒ ①의 설계와 ②의 함수가 맞더라도, 둘을 실제 코드로 연결하는 과정(이벤트 처리, 렌더 타이밍)에서 생기는 버그를 잡음

- 예시 기반 테스트와의 차이

    |  | Playwright | Bombadil |
    | --- | --- | --- |
    | 내가 적는 것 | "이 버튼 누르고 → 이걸 입력하면 → 이게 보여야 함" 같은 **시나리오** | "어떤 조작을 해도 이건 항상 참" 같은 **속성** |
    | 조작 순서는 누가 정하나 | 개발자 | 도구가 무작위·체계적으로 탐색 |
    | 잡는 버그 | 내가 미리 떠올린 경우 | 떠올리지 못한 조작 순서에서 생기는 경우 |

    ⇒ 시나리오를 다 떠올릴 필요 없이 "지켜야 할 규칙"만 적어두면 되므로, 에이전트가 만든 대량의 UI 변경을 검증하기에 적합함

- 못 잡는 것 : 많이 탐색하지만 **모든 경우를 다 봤다는 보장은 없음**. 레이아웃이 어긋나는 것 같은 시각적인 문제는 스크린샷·영상으로 확인

### 정리 : 계층별로 무엇을 믿을 수 있게 되나

| 계층 | 도구 | 검사 대상 | 검사 방식 | 보장 범위 | 다음 계층에 넘기는 것 |
| --- | --- | --- | --- | --- | --- |
| 설계 | TLA+ | 설계를 옮긴 모델 | 모든 동작 순서를 기계적으로 탐색 | 모델 안의 모든 경우 | 설계대로 구현됐는지 |
| 알고리즘 | Lean | 함수 하나 | 증명을 검사 | 모든 입력 | 함수가 제대로 쓰였는지 |
| 실제 UI | Bombadil | 실행 중인 앱 | 무작위·체계적 조작 + 속성 검사 | 탐색한 만큼 (확률적) | 시각적 결과는 스크린샷·영상으로 |

- 위 계층일수록 보는 범위는 좁지만 **모든 경우**를 확인하고, 아래 계층일수록 **실제에 가깝지만** 전부를 보장하진 못함

    ⇒ 어느 하나로 끝나지 않고 서로의 빈 곳을 메우는 구조. 발표자가 형식 검증을 "은탄환이 아니라 레이어 하나"라고 한 것도 같은 맥락

- 세 도구 모두 검사 자체는 기계적으로 하는 일반 프로그램임. 예전엔 스펙·증명·속성을 **작성하는 비용**이 커서 잘 안 쓰였지만, 이제는 에이전트가 작성을 맡을 수 있게 됨

## 토큰의 70%는 검증에

- 6개월 전, 한 엔지니어(Cindy)는 미묘한 버그가 머지되는 탓에 에이전트를 믿을 수 없다고 했음

    ⇒ 빠져 있던 건 검증 프로세스

    ⇒ 6개월 뒤 같은 사람이 "일일 토큰의 70%를 검증에 쓴다"고 말함. 발표자도 비슷하다고 함

- 여기 나온 것들은 전부 **새로운 기법이 아님**. 이해·작성·유지 비용이 너무 커서 못 쓰던 좋은 엔지니어링 도구들일 뿐

    ⇒ 에이전트가 그 비용을 크게 낮췄기 때문에 **테스트와 검증의 황금기**가 왔다는 게 발표자의 주장

- 형식 검증은 제품이 어떻게 동작해야 하는지, 에이전트가 의도를 제대로 이해했는지 추론하는 데도 도움이 됨
    - 발표자는 자신의 플러그인 pstack에 사용자 관점의 상태 머신을 시각화하는 state chart 스킬을 만들었고, 영상·스크린샷과 함께 리뷰하면 훨씬 쉽다고 함

# 그래서 얻은 것 : 수치

| 항목 | 수치 |
| --- | --- |
| 지난달 팀 전체 프로덕션 PR | 약 11,000개 |
| 안정 버전 릴리스 주기 | 거의 하루 1번 |
| 10월 PR 기여자(1건 이상) | 약 227명 (맥락이 적은 드라이브바이 기여자 포함) |
| 리버트되는 PR 비율 | 상대적으로 오히려 줄어 약 0.5%에서 안정 |

- 속도가 이만큼 빨라졌는데도 Grok Bot의 성능은 출시 때보다 여러 지표에서 **개선**됨 (시작, 타이핑, 새 채팅 열기, 채팅 전환)
- Grok Bot은 아직 Electron 앱이라 성능 상한이 있지만, 이미 다른 에이전트 UI보다 빠르다고 함

# 결론 : 자동화보다 코드베이스와 검증을 먼저 개선하기

- 소프트웨어 팩토리를 만들고 모든 걸 자동화하기 전에, 에이전트를 교정할 때마다 **코드베이스를 먼저 개선**할 것
    1. 린트 룰로 안티패턴의 새 발생을 막음
    2. 기존에 남아 있는 옛 패턴을 정리함
    3. 검증 체계를 탄탄하게 만듦
- 이 작업은 어차피 자동화의 전제 조건임

    ⇒ 내부 코딩 루프가 슬롭을 만들면, 그 루프를 자동화해봤자 슬롭만 더 많아지고 토큰만 더 쏟아붓게 됨

# 기반 위에서 바깥쪽 자동화 루프 구축하기

- 발표자는 코드베이스 기반이 준비됐을 때 Grok Bot을 바깥쪽 자동화 루프를 만드는 좋은 수단으로 소개 ⇒ 커넥터와 루틴이 많이 있음
- Grok Bot 팀에서 새 버전을 배포할 때 실행되는 자동화 사례는 다음과 같음
    1. Grok Bot이 자동으로 Cursor 프로젝트를 띄움
    2. 그 프로젝트에서 에이전트들이 앱 전체와 빌드 전체를 대상으로 퍼징(fuzzing, 다양한 입력이나 동작을 넣어 문제를 찾는 테스트)을 함, 앱을 실제 사용자처럼 실행하고 사용하면서 버그를 찾음
    3. 버그마다 수정 PR을 열고 자동 머지까지 함
- 이런 자동 병합이 가능한 이유는 코드베이스가 충분히 좋아서 **PR이 기본적으로 좋게 나오기 때문**이고, 대부분의 제품 코드는 더 이상 깊은 사람 리뷰가 필요 없다고 함

    ⇒ 탄탄한 기초와 좋은 유기적 아키텍처가 있으면 슬롭을 금으로 바꿀 수 있고, 품질을 희생하지 않고 높은 속도로 배포할 수 있다.

# 부록 : pstack

발표자 poteto(React 코어 팀, React Compiler 개발)가 Cursor에서 매일 쓰는 스킬을 공개한 플러그인. 목표는 코드를 많이 쓰는 게 아니라 **적게, 대신 품질 높게** 쓰는 것

[plugins/pstack at main · cursor/plugins](https://github.com/cursor/plugins/tree/main/pstack)

- 시작은 `/poteto-mode` 하나면 됨. 요청을 읽고 22개 플레이북(버그 수정, 성능, 기능, 리팩터링, PR 관리 등) 중 맞는 걸 골라 필요한 스킬을 알아서 호출함

### 발표 내용과 바로 이어지는 스킬

| 발표 내용 | 스킬 | 하는 일 |
| --- | --- | --- |
| 교정을 결정론적 검사로 | `/correct` | 같은 실수를 반복해서 교정할 때, 기록에서 실수 유형을 뽑아 아키텍처 → 타입·린트·CI → 테스트 → 문서 순으로 가장 높은 수준에서 막음 |
| 산문 대신 코드 | `/no-prose` | 문서·rules·skills 중 강제할 수 있는 내용은 코드·타입·린트·테스트로 바꾸고 불필요한 글은 삭제 |
| 주석 금지 | `/no-comments` | Comment Sicko 하위 에이전트가 군더더기 주석을 찾아 제거 |
| 런타임 검증·피처 맵 | `/create-verification-skill`, `/maintain-verification-skill` | 피처 맵을 포함한 프로젝트 전용 검증 스킬을 만들고, 앱이 바뀌면 바로잡음 |
| 형식 검증 | `/create-formal-verification-skill`, `/maintain-formal-verification-skill` | TLA+·Lean 같은 형식 검증을 만들고, 코드가 바뀌면 다시 맞춤 |
| 검증 결과 리뷰 | `/statechart` | TLA+ 모델이나 Lean 증명을 Mermaid 그림으로 그려, 규칙 위반·증명 빈틈을 그림으로 검토 |

### 평소에 쓸 만한 스킬

- 코드 파악 : `/how`(호출 흐름을 따라 지금 어떻게 동작하는지 설명), `/why`(커밋·PR 기록을 근거로 왜 이렇게 짰는지 설명) ⇒ 인수인계받은 코드를 볼 때 유용
- 작성 전 : `/architect` ⇒ 여러 함수·모듈에 걸친 코드를 쓰기 전에 호출부·타입·모듈 구조부터 정함
- 변경 후 : `/blast-radius`(작은 변경이 어디까지 깨뜨릴 수 있는지 실행으로 확인), `/interrogate`(여러 모델이 diff를 깨뜨려 보고, 실행으로 증명된 지적만 남김)
- 사람이 읽기 편하게
    - `/ketchup` : catch up의 말장난. 자리 비운 사이 무엇이 바뀌었고 무엇이 내 결정을 기다리는지 쉬운 말과 그림으로 정리
    - `/bro` : 직전 답변을 전문 용어 없이 다시 설명
    - `/unslop` : 글에서 AI 티 나는 표현 제거

### 원칙 몇 가지

`/poteto-mode`가 작업 시작 때 읽는 짧은 규칙 24개 중 일부

- encode-lessons-in-structure : 교훈은 글 대신 린트·런타임 체크·스크립트로 남김 ⇒ 발표 한 줄 요약 그대로
- laziness-protocol : 삭제나 가장 작은 변경으로 해결할 수 있으면 그렇게 함
- fix-root-causes : 증상을 처음 잘못된 지점까지 따라가서 고침. 하류에 방어 코드를 덧대지 않음
- prove-it-works : "컴파일된다"가 아니라 실제로 실행해서 결과를 확인해야 완료

> [!WARNING]
> - `/arena`, `/swarm`, `/interrogate`처럼 여러 모델·에이전트를 동시에 돌리는 스킬은 토큰 소모가 큼. 작은 수정은 직접 하는 게 나음
> - `/deslop`은 pstack이 아니라 `cursor-team-kit` 플러그인에 있음
> - hillclimb, babysit, shipping은 슬래시 명령어가 아니라 `/poteto-mode` 안의 플레이북

# 출처

- 원문 : [All Code Is Slop (Except Mine) — Lauren Tan, SpaceXSI - AI Engineer](https://www.youtube.com/watch?v=O_zcc6Xl12g)
- 참고
    - [React - You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect)
    - [React - useEffect](https://react.dev/reference/react/useEffect)
    - [ESLint - no-restricted-imports](https://eslint.org/docs/latest/rules/no-restricted-imports)
    - [Electron - Process Model](https://www.electronjs.org/docs/latest/tutorial/process-model)
    - [Electron - Inter-Process Communication](https://www.electronjs.org/docs/latest/tutorial/ipc)
    - [MDN - Long task](https://developer.mozilla.org/en-US/docs/Glossary/Long_task)
    - [W3C - Long Tasks API](https://www.w3.org/TR/longtasks-1/)
    - [IEEE Spectrum - TLA+](https://spectrum.ieee.org/tla)
    - [Microsoft Research - Model Checking TLA+ Specifications](https://www.microsoft.com/en-us/research/publication/model-checking-tla-specifications/)
    - [The Lean Language Reference](https://lean-lang.org/doc/reference/latest/)
    - [TLA+ Wiki - Config files](https://docs.tlapl.us/using:tlc:config_file)
    - [Learn TLA+ - TLA+](https://learntla.com/core/tla.html)
    - [Theorem Proving in Lean 4 - Tactics](https://lean-lang.org/theorem_proving_in_lean4/Tactics/)
    - [Mathlib Manual - Automation (omega)](https://leanprover-community.github.io/mathlib-manual/html-multi/Tactics/Automation)
    - [Bombadil - Introduction](https://antithesishq.github.io/bombadil/browser/1-introduction.html)
    - [Bombadil - Manual](https://antithesishq.github.io/bombadil/browser/bombadil-manual.txt)
    - [There and Back Again: From Quickstrom to Bombadil - Oskar Wickström](https://wickstrom.tech/2026-01-28-there-and-back-again-from-quickstrom-to-bombadil.html)
    - [antithesishq/bombadil - GitHub](https://github.com/antithesishq/bombadil)
    - [pstack - cursor/plugins](https://github.com/cursor/plugins/tree/main/pstack)
    - [pstack - README](https://raw.githubusercontent.com/cursor/plugins/main/pstack/README.md)
    - [pstack - create-formal-verification-skill](https://raw.githubusercontent.com/cursor/plugins/main/pstack/skills/create-formal-verification-skill/SKILL.md)
    - [pstack - maintain-formal-verification-skill](https://raw.githubusercontent.com/cursor/plugins/main/pstack/skills/maintain-formal-verification-skill/SKILL.md)
    - [pstack - statechart](https://raw.githubusercontent.com/cursor/plugins/main/pstack/skills/statechart/SKILL.md)
