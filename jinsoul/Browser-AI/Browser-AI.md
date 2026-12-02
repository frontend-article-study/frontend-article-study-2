# 브라우저에서 AI 모델 실행하기

- 기존에는 AI 모델을 서버에서 실행하고 API를 호출하는 방식
- WebAssembly와 WebGPU를 활용하면 브라우저에서도 직접 모델을 실행할 수 있다.

### 서버 기반 AI와 브라우저 기반 AI

```mermaid
flowchart TD
    subgraph S[Server-side AI]
        A[Browser] -->|API Request| B[Server: Inference Engine + Model]
        B --> C[Server CPU / GPU]
        C -->|Result via API| A
    end
    subgraph L[Client-side AI]
        D[Browser: JavaScript] --> E[Inference Engine + Model]
        E --> F[User CPU / GPU]
        F -->|Result| D
    end
```

- 서버 기반 AI: 사용자 입력을 서버로 전송하고, 서버에서 추론한 결과를 받아 렌더링한다.
- 브라우저 기반 AI: 브라우저는 서버나 로컬 파일에서 모델을 불러온 뒤, 사용자 기기의 CPU 또는 GPU로 추론한다.
  → 별도의 추론 서버 없이 AI 기능을 구현할 수 있다.

## 1. **WebAssembly**와 WebGPU

### WebAssembly

- C, C++, Rust 등의 언어로 작성된 프로그램을 JavaScript로 다시 작성하지 않고도 브라우저에서 실행할 수 있도록 만들어진 명령어 형식
  → 기존 C++ 추론 엔진을 JavaScript로 다시 구현할 필요가 없다.

### WebGPU

- GPU의 그래픽 처리와 병렬 연산을 사용할 수 있게 하는 브라우저 API
  → LLM의 연산을 GPU에서 병렬 처리하는 데 활용할 수 있다.

## 2. AI 모델과 추론 엔진

- AI 모델: 학습된 가중치와 모델 구조 등 추론에 필요한 정보
- 추론 엔진(Inference Engine): 모델을 읽고 입력에 대한 연산을 수행하여 결과를 생성하는 소프트웨어
  - JavaScript 실행 엔진인 V8과 AI 추론 엔진인 llama.cpp를 비교하면 이해하기 쉽다.

```mermaid
flowchart TD
    subgraph JS[JavaScript 실행]
        A[JavaScript 코드] --> B[V8 엔진]
        B --> C[실행 결과]
    end
    subgraph AI[AI 모델 실행]
        D[AI 모델 데이터] --> E[llama.cpp 추론 엔진]
        F[사용자 입력] --> E
        E --> G[추론 결과]
    end
```

- JavaScript 코드는 실행할 명령어이고, AI 모델은 추론 엔진이 계산에 사용하는 학습된 데이터라는 차이가 있다.
- llama.cpp는 C/C++로 작성되어 있으며, WebAssembly로 컴파일하면 브라우저에서도 활용할 수 있다.

## 3. wllama

- [wllama](https://github.com/ngxson/wllama)는 LLM 추론 엔진 llama.cpp를 브라우저에서 실행하기 위한 라이브러리
  → LLM모델을 브라우저에서 로딩하고 추론할 수 있다.
- WebAssembly를 통해 C/C++로 개발된 AI 추론 엔진(llama.cpp 등)을 브라우저에서도 실행할 수 있다.

## 4. GGUF와 양자화(Quantization)

- GGUF는 모델 가중치와 토크나이저 관련 정보, 메타데이터를 저장하는 파일 형식
  - GGUF: 학습이 끝난 AI 모델을 실행하는 데 필요한 데이터를 담아 놓은 파일 형식
    - `.jpg` : 이미지 파일
    - `.mp4` : 동영상 파일
    - `.gguf` : AI 모델 파일
  - 가중치: 모델 안에서 다음 계산에 얼마나 강하게, 어느 방향으로 영향을 줄지 정하는 값
  - 토크나이저: 사람의 언어를 AI 모델이 처리할 수 있는 숫자로 변환하는 도구
  - 메타데이터: 모델 자체에 대한 설명과 설정 정보(`package.json`처럼 프로그램을 이해하고 사용하는 데 필요한 부가 정보)
- AI 모델의 용량 문제
  - AI 모델에는 수십억 개의 가중치가 포함될 수 있기 때문에 파일 용량이 매우 크다.
  - 양자화(Quantization)는 가중치의 표현 정밀도를 낮춰 용량과 메모리 사용량을 줄이는 기술
    - 이미지의 화질을 조금 낮춰 파일 용량을 줄이는 것과 비슷한 개념
- 양자화된 모델을 GGUF 형식으로 저장하고 wllama를 통해 불러오면 메모리가 제한적인 브라우저 환경에서도 AI 모델을 실행하기 수월해진다.

## 5. 브라우저에서 LLM이 실행되는 과정

1. 모델 다운로드: 브라우저가 GGUF 등 모델 파일을 로드한다.
2. 초기화: 브라우저가 AI를 실행할 프로그램을 켜고, 그 프로그램이 모델을 읽어 계산할 수 있게 준비한다
3. Tokenization: 입력 문자열을 토큰 ID로 변환한다.
4. Prefill: 입력 토큰을 처리하고 다음 토큰 생성에 필요한 상태를 준비한다.
5. Decoding: 다음 토큰을 반복적으로 생성한다.
6. Rendering: 생성되는 텍스트를 UI에 점진적으로 반영한다.

### 라이브 데모

- [wllama 프로젝트 및 실행 안내](https://github.com/ngxson/wllama)
- [wllama Basic Demo](https://github.ngxson.com/wllama/examples/basic/)
- 개발자 도구의 Network 탭에서 모델 다운로드와 텍스트 생성 시 네트워크 요청을 비교한다. 모델 초기화 이후 추론 요청이 서버로 전송되는지 확인한다.
- 측정할 항목: 모델 다운로드 크기, 초기화 시간, 첫 토큰 생성까지 걸린 시간(TTFT), 초당 생성 토큰 수, 메모리 사용량.

## 6. 서버 기반 AI와 브라우저 기반 AI 비교

| 구분 | 서버 기반 AI | 브라우저 기반 AI |
| --- | --- | --- |
| 연산 위치 | 서버 CPU / GPU | 사용자 기기 CPU / GPU |
| 초기 로딩 | 클라이언트의 모델 다운로드 불필요 | 모델 다운로드 및 초기화 필요 |
| 운영 비용 | 서버 추론 비용 발생 | 서버 추론 비용 절감 가능 |
| 개인정보 | 입력을 서버로 전송할 수 있음 | 로컬 처리 가능 |
| 오프라인 | 원격 추론 시 불가능 | 모델 및 런타임이 저장된 경우 가능 |
| 모델 크기 | 대형 모델 활용 가능 | 사용자 기기의 메모리에 따라 제한 |
| 성능 | 서버 사양에 따라 결정 | 사용자 기기마다 다름 |

- 브라우저 기반 AI는 서버 AI를 완전히 대체하는 방식이 아니라, 기능의 요구사항과 사용자 기기의 성능에 따라 선택할 수 있는 대안이다.
- 개인정보 보호, 오프라인 사용, 간단한 AI 기능에는 로컬 추론이 유용하며, 대규모 모델이나 일관된 성능이 필요한 경우에는 서버 기반 추론이 적합할 수 있다.

## 7. 활용 사례

| 기능 | 활용 방법 |
| --- | --- |
| 텍스트 요약 | 문서를 서버에 전송하지 않고 요약 |
| 번역 | 로컬 모델로 텍스트 번역 |
| 상품 추천 | 사용자 입력에 따른 추천 설명 생성 |
| FAQ | 소형 모델과 검증된 지식 활용 |
| 개인정보 처리 | 민감한 문서의 로컬 분석 |
| 오프라인 서비스 | 모델이 저장된 경우 오프라인 추론 |

- 로컬 실행만으로 개인정보 보호가 자동 보장되는 것은 아니다.
- 분석 도구, 로그, 외부 요청 등 전체 데이터 흐름을 점검해야 한다.

## 8. 관련 라이브러리

| 라이브러리 | 특징 |
| --- | --- |
| wllama | llama.cpp 기반 GGUF 추론 |
| WebLLM | WebGPU 중심 LLM 추론 |
| Transformers.js | 자연어, 이미지, 음성 등 다양한 모델 |
| ONNX Runtime Web | ONNX 모델의 브라우저 실행 |

## References

- [Frontend Focus #768](https://frontendfoc.us/issues/768)
- [wllama](https://github.com/ngxson/wllama)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [MDN — WebAssembly](https://developer.mozilla.org/en-US/docs/WebAssembly)
- [MDN — WebGPU API](https://developer.mozilla.org/en-US/docs/Web/API/WebGPU_API)
- [web.dev — Client-side AI](https://web.dev/learn/ai/client-side)
