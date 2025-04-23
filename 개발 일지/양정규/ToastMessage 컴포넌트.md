이 문서는 `src/shared/components/ToastMessage` 폴더 내 UI 컴포넌트와 `src/shared/store/toastStore.ts`를 통해 구현된 토스트 메시지 기능을 팀원들과 공유하기 위해 작성되었습니다.

---

## 1. 개요

- 사용자에게 피드백을 제공하는 **토스트 메시지** UI 컴포넌트
- **Zustand** 전역 스토어로 상태 관리
- `ToastMessage`, `ToastContainer` 컴포넌트 + `useToast` 커스텀 훅 제공

## 2. 디렉토리 구조

```
src/shared/components/ToastMessage/
├─ ToastMessage.tsx      # 단일 토스트 메시지 렌더링
└─ ToastContainer.tsx    # 스토어 구독 및 메시지 목록 렌더링

src/shared/store/toastStore.ts  # zustand 기반 토스트 스토어
```

## 3. 전역 스토어 (`toastStore.ts`)

- **라이브러리**: `zustand`
- **타입 정의** (`ToastType`, `Toast`, `ToastInput`)
- **상태**: `toasts: Toast[]`
- **액션**:
  - `addToast(toast: ToastInput): string` → 새 토스트 추가 및 ID 반환
  - `removeToast(id: string): void` → 특정 토스트 제거
  - `clearToasts(): void` → 전체 토스트 제거
- **편의 훅**: `useToast()`
  - `show(type, message, duration?)`
  - `success(message, duration?)`, `error(...)`, `info(...)`, `warning(...)`

## 4. ToastMessage.tsx

- **Props** (`ToastMessageProps`):
  - `type: ToastType`
  - `message: string | string[]`
  - `duration?: number` (default: 3000)
  - `onClose?: () => void`
  - `className?: string`
  - `mode?: 'default' | 'icon'`
- **아이콘 및 색상**:
  - `ICONS`, `ICON_STROKE`, `ICON_FILL` 레코드 맵핑
  - `getToastColors` 로 배경/텍스트 색상 결정
- **애니메이션**:
  - 등장/퇴장 `transition-all duration-300` + `translate-x`, `opacity`
- **접근성**:
  - `role="alert"`, `aria-live="assertive"`, `aria-atomic="true"`

## 5. ToastContainer.tsx

- **Props**:
  - `position?` (위치: `top-right`, `top-left`, `bottom-right`, `bottom-left`, `top-center`, `bottom-center`)
  - `className?`, `mode?`
- **포지션 스타일**: `POSITION_STYLES` 객체
- **동작**:
  1. `useToastStore` 구독 → `toasts` 배열 획득
  2. `toasts.map` 으로 `ToastMessage` 렌더링
  3. 각 메시지 `onClose` 에서 `removeToast(id)` 호출

## 6. 사용 예시

1. **글로벌 레이아웃** 또는 **루트 컴포넌트**에 컨테이너 추가

   ```tsx
   import { ToastContainer } from "@/shared/components/ToastMessage";

   function App() {
     return (
       <>
         {/* ...앱 UI... */}
         <ToastContainer position="top-right" />
       </>
     );
   }
   ```

2. **컴포넌트 내**에서 `useToast` 훅 사용

   ```tsx
   import { useToast } from "@/shared/store/toastStore";

   function Example() {
     const { success, error } = useToast();

     const handleClick = () => {
       success("작업이 완료되었습니다!");
       // or
       error(["첫 번째 오류", "두 번째 오류"], 5000);
     };

     return <button onClick={handleClick}>토스트 띄우기</button>;
   }
   ```

## 7. 고려사항 및 확장

- **`mode='icon'`**: 제목 없이 아이콘 + 메시지만 표시
- **다중 메시지**: `string[]` 타입으로 리스트 렌더링
- **`duration=0`**: 자동 닫기 비활성화
- **스타일 커스터마이징**: `className` prop 활용
- **반응형 포지션**: 컨테이너 위치 조정 가능

---

> **참고**: `cn` 유틸은 `src/shared/model/lib/utils`에서 클래스명 병합을 지원합니다.
