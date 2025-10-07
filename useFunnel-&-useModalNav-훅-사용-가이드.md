# useFunnel & useModalNav 훅 사용 가이드

**📚 목차**

- [소개](#소개)
- [useFunnel](#usefunnel)
- [useModalNav](#usemodalNav)
- [트러블슈팅](#트러블슈팅)

---

## 소개

퍼널 형태의 폼을 구현할 때 필요한 두 가지 기능을 제공하는 커스텀 훅입니다:

- **`useFunnel`**: 단계별 UI 렌더링 관리
- **`useModalNav`**: 네비게이션 로직 관리 (이전/다음/취소/제출)


---

## useFunnel

퍼널 폼의 **단계별 UI 렌더링**을 관리하는 훅입니다.

### API

```typescript
const { Funnel, Step, step, setStep } = useFunnel(defaultStep);
```

### 파라미터

| 이름          | 타입     | 필수 | 설명                    |
| ------------- | -------- | ---- | ----------------------- |
| `defaultStep` | `string` | ✅   | 시작할 초기 단계의 이름 |

### 반환값

| 이름      | 타입                     | 설명                              |
| --------- | ------------------------ | --------------------------------- |
| `Funnel`  | `Component`              | 단계들을 감싸는 컨테이너 컴포넌트 |
| `Step`    | `Component`              | 각 단계를 정의하는 컴포넌트       |
| `step`    | `string`                 | 현재 활성화된 단계 이름           |
| `setStep` | `(step: string) => void` | 단계를 변경하는 함수              |

### 기본 사용법

```tsx
import { useFunnel } from "@/hooks";

function MyForm() {
  // 1. 훅 초기화 - 첫 번째 단계로 "step1" 설정
  const { Funnel, Step, step, setStep } = useFunnel("step1");

  return (
    <div>
      {/* 2. Funnel로 감싸고 현재 step 전달 */}
      <Funnel step={step}>
        {/* 3. 각 Step 정의 - name과 step이 일치하는 것만 렌더링됨 */}
        <Step name="step1">
          <div>첫 번째 단계 UI</div>
        </Step>

        <Step name="step2">
          <div>두 번째 단계 UI</div>
        </Step>

        <Step name="step3">
          <div>세 번째 단계 UI</div>
        </Step>
      </Funnel>

      {/* 4. 단계 변경 예시 */}
      <button onClick={() => setStep("step2")}>다음으로</button>
    </div>
  );
}
```


---

## useModalNav

퍼널 폼의 **네비게이션 로직**을 관리하는 훅입니다.

### API

```typescript
const { handleNext, handlePrev, handleCancel } = useModalNav<FormData>({
  steps,
  currentStepIndex,
  setStep,
  handleSubmit,
  onSubmit,
  onClose,
});
```

### 타입 파라미터

| 이름 | 설명             | 예시                              |
| ---- | ---------------- | --------------------------------- |
| `T`  | 폼 데이터의 타입 | `{ name: string, email: string }` |

### Props

| 이름               | 타입                       | 필수 | 설명                                |
| ------------------ | -------------------------- | ---- | ----------------------------------- |
| `steps`            | `string[]`                 | ✅   | 전체 단계 이름 배열                 |
| `currentStepIndex` | `number`                   | ✅   | 현재 단계의 인덱스 (0부터 시작)     |
| `setStep`          | `(step: string) => void`   | ✅   | 단계 변경 함수 (useFunnel에서 제공) |
| `handleSubmit`     | `(callback) => () => void` | ✅   | React Hook Form의 handleSubmit      |
| `onSubmit`         | `(data: T) => void`        | ❌   | 폼 제출 시 실행할 콜백 함수         |
| `onClose`          | `() => void`               | ❌   | 취소 버튼 클릭 시 실행할 콜백 함수  |

### 반환값

| 이름           | 타입         | 설명                                     |
| -------------- | ------------ | ---------------------------------------- |
| `handleNext`   | `() => void` | 다음 단계로 이동 (마지막 단계면 폼 제출) |
| `handlePrev`   | `() => void` | 이전 단계로 이동                         |
| `handleCancel` | `() => void` | 취소 처리 (onClose 실행)                 |


### 기본 사용법

```tsx
import { useForm } from "react-hook-form";
import { useModalNav } from "@/hooks";

interface FormData {
  name: string;
  email: string;
}

function MyForm({ onClose }: { onClose: () => void }) {
  const methods = useForm<FormData>();

  // 단계 배열
  const steps = ["step1", "step2", "step3"];
  const currentStepIndex = 0; // 현재 첫 번째 단계

  // useModalNav 초기화
  const { handleNext, handlePrev, handleCancel } = useModalNav<FormData>({
    steps,
    currentStepIndex,
    setStep: (step) => console.log("이동:", step),
    handleSubmit: methods.handleSubmit,
    onSubmit: (data) => {
      console.log("제출된 데이터:", data);
      // API 호출 등
    },
    onClose,
  });

  return (
    <div>
      <button onClick={handleCancel}>취소</button>
      <button onClick={handlePrev}>이전</button>
      <button onClick={handleNext}>
        {currentStepIndex === steps.length - 1 ? "완료" : "다음"}
      </button>
    </div>
  );
}
```

---


## 트러블슈팅

### Q: Step이 렌더링되지 않아요

**A:** `<Step name="...">`의 name과 `<Funnel step={...}>`의 step이 정확히 일치하는지 확인하세요.

```tsx
// ❌ 불일치
<Funnel step="step-1">
  <Step name="step1">...</Step>  // "step-1" !== "step1"
</Funnel>

// ✅ 일치
<Funnel step="step1">
  <Step name="step1">...</Step>
</Funnel>
```

### Q: 마지막 단계에서 onSubmit이 실행되지 않아요

**A:** `handleSubmit`과 `onSubmit`을 모두 전달했는지 확인하세요.

```tsx
// ✅ 올바른 사용
const { handleNext } = useModalNav({
  handleSubmit: methods.handleSubmit, // ← 필수
  onSubmit: (data) => console.log(data), // ← 필수
  // ...
});
```

### Q: 타입 에러가 발생해요

**A:** 제네릭 타입을 명시적으로 지정하세요.

```tsx
// 폼 데이터 타입 정의
interface MyFormData {
  name: string;
  email: string;
}

// 제네릭 타입 명시
const { handleNext } = useModalNav<MyFormData>({
  // ...
  onSubmit: (data) => {
    // data는 MyFormData 타입
    console.log(data.name, data.email);
  },
});
```

