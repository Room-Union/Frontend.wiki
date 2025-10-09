# useFunnel & useFunnelNav 훅 사용 가이드

**📚 목차**

- [소개](#소개)
- [useFunnel](#usefunnel)
- [useFunnelNav](#usefunnelnav)
- [통합 사용 예시](#통합-사용-예시)

---

## 소개

퍼널 형태의 폼을 구현할 때 필요한 두 가지 기능을 제공하는 커스텀 훅입니다:

- **`useFunnel`**: 단계별 UI 렌더링 관리
- **`useFunnelNav`**: 네비게이션 로직 관리 (이전/다음/취소)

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

## useFunnelNav

퍼널 폼의 **네비게이션 로직**을 관리하는 훅입니다.

### API

```typescript
const { handleNext, handlePrev, handleCancel, isFirstStep, isLastStep } =
  useFunnelNav({
    steps,
    currentStepIndex,
    setStep,
    onCancel,
  });
```

### Props

| 이름               | 타입                     | 필수 | 설명                                |
| ------------------ | ------------------------ | ---- | ----------------------------------- |
| `steps`            | `string[]`               | ✅   | 전체 단계 이름 배열                 |
| `currentStepIndex` | `number`                 | ✅   | 현재 단계의 인덱스 (0부터 시작)     |
| `setStep`          | `(step: string) => void` | ✅   | 단계 변경 함수 (useFunnel에서 제공) |
| `onCancel`         | `() => void`             | ❌   | 취소 버튼 클릭 시 실행할 콜백 함수  |

### 반환값

| 이름           | 타입         | 설명                         |
| -------------- | ------------ | ---------------------------- |
| `handleNext`   | `() => void` | 다음 단계로 이동             |
| `handlePrev`   | `() => void` | 이전 단계로 이동             |
| `handleCancel` | `() => void` | 취소 처리 (onCancel 실행)    |
| `isFirstStep`  | `boolean`    | 현재 단계가 첫 번째인지 여부 |
| `isLastStep`   | `boolean`    | 현재 단계가 마지막인지 여부  |

### 기본 사용법

```tsx
import { useFunnelNav } from "@/hooks";

function MyForm({ onClose }: { onClose: () => void }) {
  // 단계 배열
  const steps = ["step1", "step2", "step3"];
  const currentStepIndex = 0; // 현재 첫 번째 단계

  // useFunnelNav 초기화
  const { handleNext, handlePrev, handleCancel, isFirstStep, isLastStep } =
    useFunnelNav({
      steps,
      currentStepIndex,
      setStep: (step) => console.log("이동:", step),
      onCancel: onClose,
    });

  return (
    <div>
      <button onClick={handleCancel}>취소</button>
      <button onClick={handlePrev} disabled={isFirstStep}>
        이전
      </button>
      <button onClick={handleNext} disabled={isLastStep}>
        다음
      </button>
    </div>
  );
}
```

---

## 통합 사용 예시

`useFunnel`과 `useFunnelNav`를 함께 사용하는 완전한 예시입니다.

### 기본 예시

```tsx
import { useFunnel, useFunnelNav } from "@/hooks";

interface FormData {
  name: string;
  email: string;
  phone: string;
}

function MultiStepForm({ onClose }: { onClose: () => void }) {
  // 단계 정의
  const steps = ["basicInfo", "contact", "confirmation"];
  const { Funnel, Step, step, setStep } = useFunnel(steps[0]);

  // 현재 단계 인덱스 계산
  const currentStepIndex = steps.indexOf(step);

  // 네비게이션 로직
  const { handleNext, handlePrev, handleCancel, isFirstStep, isLastStep } =
    useFunnelNav({
      steps,
      currentStepIndex,
      setStep,
      onCancel: onClose,
    });

  // 폼 데이터 상태 관리
  const [formData, setFormData] = useState<FormData>({
    name: "",
    email: "",
    phone: "",
  });

  // 마지막 단계에서 제출 처리
  const handleSubmit = () => {
    console.log("제출된 데이터:", formData);
    // API 호출 등
    onClose();
  };

  return (
    <div>
      <Funnel step={step}>
        <Step name="basicInfo">
          <div>
            <h2>기본 정보</h2>
            <input
              value={formData.name}
              onChange={(e) =>
                setFormData({ ...formData, name: e.target.value })
              }
              placeholder="이름"
            />
          </div>
        </Step>

        <Step name="contact">
          <div>
            <h2>연락처 정보</h2>
            <input
              value={formData.email}
              onChange={(e) =>
                setFormData({ ...formData, email: e.target.value })
              }
              placeholder="이메일"
            />
            <input
              value={formData.phone}
              onChange={(e) =>
                setFormData({ ...formData, phone: e.target.value })
              }
              placeholder="전화번호"
            />
          </div>
        </Step>

        <Step name="confirmation">
          <div>
            <h2>확인</h2>
            <p>이름: {formData.name}</p>
            <p>이메일: {formData.email}</p>
            <p>전화번호: {formData.phone}</p>
          </div>
        </Step>
      </Funnel>

      {/* 네비게이션 버튼 */}
      <div>
        <button onClick={handleCancel}>취소</button>
        <button onClick={handlePrev} disabled={isFirstStep}>
          이전
        </button>
        {isLastStep ? (
          <button onClick={handleSubmit}>완료</button>
        ) : (
          <button onClick={handleNext}>다음</button>
        )}
      </div>
    </div>
  );
}
```

### React Hook Form과 함께 사용

```tsx
import { useForm } from "react-hook-form";
import { useFunnel, useFunnelNav } from "@/hooks";

interface FormData {
  name: string;
  email: string;
  phone: string;
}

function MultiStepFormWithRHF({ onClose }: { onClose: () => void }) {
  const steps = ["basicInfo", "contact", "confirmation"];
  const { Funnel, Step, step, setStep } = useFunnel(steps[0]);
  const currentStepIndex = steps.indexOf(step);

  // React Hook Form 설정
  const {
    register,
    handleSubmit,
    watch,
    formState: { errors },
  } = useForm<FormData>();

  const { handleNext, handlePrev, handleCancel, isFirstStep, isLastStep } =
    useFunnelNav({
      steps,
      currentStepIndex,
      setStep,
      onCancel: onClose,
    });

  // 폼 제출 처리
  const onSubmit = (data: FormData) => {
    console.log("제출된 데이터:", data);
    // API 호출 등
    onClose();
  };

  // 현재 폼 값 가져오기
  const formValues = watch();

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <Funnel step={step}>
        <Step name="basicInfo">
          <div>
            <h2>기본 정보</h2>
            <input
              {...register("name", { required: "이름을 입력하세요" })}
              placeholder="이름"
            />
            {errors.name && <span>{errors.name.message}</span>}
          </div>
        </Step>

        <Step name="contact">
          <div>
            <h2>연락처 정보</h2>
            <input
              {...register("email", {
                required: "이메일을 입력하세요",
                pattern: {
                  value: /^[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}$/i,
                  message: "올바른 이메일 형식이 아닙니다",
                },
              })}
              placeholder="이메일"
            />
            {errors.email && <span>{errors.email.message}</span>}
            <input
              {...register("phone", { required: "전화번호를 입력하세요" })}
              placeholder="전화번호"
            />
            {errors.phone && <span>{errors.phone.message}</span>}
          </div>
        </Step>

        <Step name="confirmation">
          <div>
            <h2>확인</h2>
            <p>이름: {formValues.name}</p>
            <p>이메일: {formValues.email}</p>
            <p>전화번호: {formValues.phone}</p>
          </div>
        </Step>
      </Funnel>

      {/* 네비게이션 버튼 */}
      <div>
        <button type="button" onClick={handleCancel}>
          취소
        </button>
        <button type="button" onClick={handlePrev} disabled={isFirstStep}>
          이전
        </button>
        {isLastStep ? (
          <button type="submit">완료</button>
        ) : (
          <button type="button" onClick={handleNext}>
            다음
          </button>
        )}
      </div>
    </form>
  );
}
```
