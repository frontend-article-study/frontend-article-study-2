# React는 꼭 DOM을 렌더링해야 할까?

### React Three Fiber로 이해하는 Reconciler와 Custom Renderer

## 1. React에서 렌더링한다는 것은 무엇일까?

일반적으로 React를 사용하면 JSX를 작성하고 브라우저에서 HTML 요소가 나타나는 것을 확인한다.

```tsx
function App() {
  return <div>Hello World</div>;
}
```

우리는 이를 React가 화면을 렌더링한다고 표현한다.

그런데 정확히 말하면 React가 직접 DOM을 조작하는 것은 아니다.

React는 컴포넌트를 실행해 React Element를 얻고, 이전 렌더링 결과와 비교해 어떤 변경이 필요한지 결정한다. 실제 DOM 생성과 변경은 React DOM이라는 렌더러가 담당한다.

이 둘의 역할이 분리되어 있기 때문에 React는 브라우저의 DOM 외에도 여러 종류의 환경을 대상으로 사용할 수 있다.

대표적인 예시가 React Native다.

React Native에서는 `<View>`나 `<Text>`를 사용하지만, 이 컴포넌트들이 HTML의 `div`나 `span`으로 변환되는 것은 아니다.

또 다른 사례가 React Three Fiber다.

```tsx
function Scene() {
  return (
    <mesh>
      <boxGeometry args={[1, 1, 1]} />
      <meshStandardMaterial color="red" />
    </mesh>
  );
}
```

이 JSX는 DOM 요소가 아닌 Three.js의 3D 객체를 선언한다.

그렇다면 React는 어떻게 동일한 컴포넌트 모델을 사용하면서 서로 다른 객체를 생성할 수 있을까?

이 질문에 답하려면 React의 핵심 로직과 실제 렌더링 환경을 연결하는 계층을 구분해야 한다.

---

## 2. React, Reconciler, Renderer의 역할

React의 동작을 이해하기 위해 세 가지 개념을 구분해 보자.

### React

컴포넌트와 React Element, Hooks 등의 프로그래밍 모델을 제공한다.

### Reconciler

컴포넌트 업데이트를 처리하고 이전 Fiber 트리와 새로운 작업 결과를 비교해 필요한 변경을 결정한다.

React의 스케줄링과 Render Phase, Commit Phase도 이 과정과 관련된다.

### Renderer

Reconciler가 계산한 변경 사항을 특정 환경의 실제 객체에 반영한다.

브라우저에서는 React DOM이, 3D 장면에서는 React Three Fiber가 이 역할을 수행한다.

두 렌더러는 서로 다른 객체를 다루지만 React의 컴포넌트와 업데이트 모델을 활용한다.

### JSX는 실제 객체가 아니다

다음 코드를 생각해 보자.

```tsx
const element = <div className="box" />;
```

이 JSX가 평가된 결과는 실제 HTMLDivElement가 아니다.

React Element라는 일반적인 JavaScript 객체다.

그 안에는 요소의 타입, props 등 React가 다음 작업을 결정하는 데 사용할 정보가 담겨 있다.

실제 DOM 노드가 생성되는 것은 이후 React DOM이 변경 사항을 적용하는 과정이다.

그렇다면 React Element의 타입이 `mesh`라면 어떻게 될까?

React Three Fiber는 이 타입을 해석하여 대응하는 Three.js 객체를 생성한다.

여기서 핵심은 **React Element 자체는 특정 화면 출력 기술에 종속되지 않는다는 사실**이다.

---

## 3. 왜 Three.js를 React로 작성할까?

Three.js는 명령형 API를 통해 3D 객체를 생성하고 Scene Graph에 추가하거나 속성을 변경하는 방식으로 사용한다.

3D 장면이 복잡해지고 사용자 인터랙션이 많아지면 애플리케이션의 상태와 Three.js 객체의 상태를 동기화하는 작업이 필요해진다.

React Three Fiber는 이러한 객체들을 React의 선언적 모델로 관리할 수 있게 해준다.

대표적인 장점은 다음과 같다.

1. **상태 동기화:** React의 Props와 State를 Three.js 객체의 속성에 연결할 수 있다.
2. **컴포넌트 기반 설계:** 3D 객체와 장면을 재사용 가능한 React 컴포넌트로 구성할 수 있다.
3. **생명주기 관리:** 객체의 생성·제거 및 일부 리소스 정리를 React 컴포넌트 생명주기와 연결할 수 있다.
4. **생태계 활용:** React의 상태 관리와 비동기 로딩 패턴, 관련 라이브러리를 활용할 수 있다.

이러한 장점을 제공하기 위해 R3F는 React의 변경 사항을 Three.js 객체 생성·수정·제거 작업으로 변환한다.

이것이 R3F가 단순한 Three.js 유틸리티 라이브러리가 아니라 **React Custom Renderer**로 구현된 이유다.

다만 모든 속성을 React State로 관리하는 것이 적절한 것은 아니다. 매 프레임 변경되는 애니메이션 값처럼 고빈도 업데이트가 필요한 경우에는 Three.js 객체를 직접 조작하는 방식이 더 효율적일 수 있다.

## 3. React Three Fiber는 무엇을 하는가?

Three.js에서 정육면체 하나를 생성한다고 생각해 보자.

```js
const geometry = new THREE.BoxGeometry(1, 1, 1);

const material = new THREE.MeshStandardMaterial({
  color: 'red',
});

const mesh = new THREE.Mesh(geometry, material);

scene.add(mesh);
```

직접 객체를 생성하고, 부모 객체에 추가하고, 필요할 때 속성을 변경하는 방식이다.

React Three Fiber에서는 동일한 객체 관계를 JSX로 선언할 수 있다.

```tsx
<mesh>
  <boxGeometry args={[1, 1, 1]} />
  <meshStandardMaterial color="red" />
</mesh>
```

R3F는 이 선언을 해석하여 Three.js 객체를 생성하고 연결한다.

예를 들어 `<mesh>`는 Three.js의 `Mesh`에, `<boxGeometry>`는 `BoxGeometry`에 대응한다.

그러나 R3F는 JSX를 Three.js 코드로 한 번 변환하는 도구에 그치지 않는다.

React 상태나 props가 바뀌면 기존 객체를 유지하면서 필요한 속성 변경을 반영하거나, 객체를 교체하고 제거하는 작업까지 관리한다.

즉, Three.js 객체들을 React의 업데이트 모델로 관리할 수 있게 하는 렌더러다.

---

## 4. Custom Renderer는 어떻게 구현될까?

React에서는 `react-reconciler` 패키지를 통해 사용자 정의 렌더러를 구성할 수 있다.

핵심은 **Host Config**라는 인터페이스를 제공하는 것이다.

Host Config는 React가 실제 대상 환경에 변경 사항을 적용하기 위해 호출할 동작들을 정의한다.

예를 들어 다음과 같은 질문에 답해야 한다.

- 새로운 객체는 어떻게 생성하는가?
- 객체를 부모에 어떻게 연결하는가?
- 객체의 속성은 어떻게 변경하는가?
- 객체를 제거하려면 어떤 작업을 해야 하는가?

React DOM에서는 이러한 작업이 DOM API와 연결된다.

React Three Fiber에서는 Three.js 객체 생성과 Scene Graph 조작에 연결된다.

개념적으로 비교하면 다음과 같다.

| React가 요청하는 작업 | React DOM            | React Three Fiber               |
| --------------------- | -------------------- | ------------------------------- |
| 인스턴스 생성         | DOM 노드 생성        | Three.js 객체 생성              |
| 자식 연결             | DOM 트리에 추가      | Scene Graph 등에 연결           |
| 속성 변경             | DOM 속성·스타일 갱신 | Three.js 객체 속성 갱신         |
| 자식 제거             | DOM 노드 제거        | 객체 분리 및 필요시 리소스 정리 |

실제 Host Config와 내부 구현은 이것보다 복잡하며 React 버전에 따라서도 달라진다.

또한 Three.js에서는 Geometry나 Material처럼 일반적인 부모·자식 Scene Graph 관계가 아닌 방식으로 연결되는 객체도 있다.

하지만 기본적인 역할은 같다.

**Reconciler는 무엇이 달라졌는지를 결정하고, Renderer는 그 변경을 대상 환경에 반영한다.**

### 직접 Custom Renderer를 작성해야 할까?

대부분의 React 개발자는 그럴 필요가 없다.

`react-reconciler`는 일반 애플리케이션 개발자를 위한 안정적인 고수준 API가 아니라, 렌더러를 만드는 데 사용하는 실험적 성격의 패키지다.

따라서 이 구조를 공부하는 목적은 직접 렌더러를 제작하기보다 React가 어떤 부분까지 책임지는지 이해하는 데 있다.

---

## 5. 선언적 React에서 왜 직접 객체를 변경할까?

React에서는 일반적으로 상태를 선언하고 JSX를 통해 UI를 업데이트한다.

하지만 3D 애니메이션에서는 매 프레임 변하는 모든 값을 React State로 관리하는 것이 적합하지 않을 수 있다.

정육면체를 계속 회전시키는 예제로 살펴보자.

### 방법 A. React State로 매 프레임 업데이트

```tsx
function RotatingBox() {
  const [rotation, setRotation] = useState(0);

  useFrame((_, delta) => {
    setRotation((prev) => prev + delta);
  });

  return (
    <mesh rotation-y={rotation}>
      <boxGeometry />
      <meshStandardMaterial color="red" />
    </mesh>
  );
}
```

이 코드는 매 프레임 React 상태 업데이트를 요청한다.

그러면 React의 업데이트 및 Reconciliation 과정이 필요해질 수 있다.

다른 방식으로 처리할 수 있는 고빈도 값까지 React의 선언적 업데이트 경로에 올리는 셈이다.

### 방법 B. Three.js 객체를 직접 변경

```tsx
function RotatingBox() {
  const meshRef = useRef<THREE.Mesh>(null);

  useFrame((_, delta) => {
    if (!meshRef.current) return;

    meshRef.current.rotation.y += delta;
  });

  return (
    <mesh ref={meshRef}>
      <boxGeometry />
      <meshStandardMaterial color="red" />
    </mesh>
  );
}
```

이 방식은 이미 생성된 Three.js 객체의 회전값을 직접 변경한다.

React 상태를 매 프레임 갱신하지 않아도 되기 때문에, 애니메이션을 처리하기 위해 반복적으로 React 업데이트를 요청하지 않는다.

R3F 공식 성능 가이드에서도 프레임 루프 안에서의 불필요한 `setState` 사용을 피하도록 권장한다.

### 그렇다면 선언적 프로그래밍의 장점이 사라지는 걸까?

그렇지는 않다.

중요한 것은 상태의 성격을 구분하는 것이다.

예를 들어 사용자가 선택한 조명 모드는 React State로 관리하기 적합하다.

```tsx
const [lightMode, setLightMode] = useState('day');
```

하지만 초당 60회 또는 120회 변경되는 회전값을 반드시 React State로 관리할 이유는 없다.

두 가지 역할을 나눌 수 있다.

- React State: 사용자가 선택한 상태, 장면 구성, 불연속적인 변경
- 직접 객체 변경: 고빈도 애니메이션, 프레임 단위 보간과 연산

이것은 React를 사용하지 말자는 이야기가 아니다.

**선언적인 상태 관리와 명령형 업데이트 중 어떤 방식이 특정 작업에 적합한지 판단해야 한다는 뜻**이다.

---

## 참고 자료

- [React Three Fiber — Introduction](https://r3f.docs.pmnd.rs/getting-started/introduction)
- [React Three Fiber — How Does It Work?](https://r3f.docs.pmnd.rs/tutorials/how-it-works)
- [React Three Fiber — Performance Pitfalls](https://r3f.docs.pmnd.rs/advanced/pitfalls)
- [React Three Fiber — Hooks](https://r3f.docs.pmnd.rs/api/hooks)
- [React Reconciler — GitHub](https://github.com/facebook/react/tree/main/packages/react-reconciler)
- [React Three Fiber — Reconciler Source](https://github.com/pmndrs/react-three-fiber/blob/master/packages/fiber/src/core/reconciler.tsx)
