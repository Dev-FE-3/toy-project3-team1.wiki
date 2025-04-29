Vite의 설정으로 번들 사이즈를 최적화 하는 방법을 알아보겠습니다!

### 우선 Terser란?

Terser는 JavaScript 코드를 압축하고 최적화하는 도구입니다. 주요 기능은 다음과 같습니다
- 코드 압축 (minification)
- 불필요한 코드 제거 (dead code elimination)

### 설정 방법

1. **의존성 설치**
```bash
npm install -D terser
```

2. **vite.config.ts 설정**
```typescript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  build: {
    minify: 'terser',
    terserOptions: {
      compress: {
        drop_console: true,    // console.* 구문 제거
        drop_debugger: true    // debugger 구문 제거
      },
      format: {
        comments: false       // 주석 제거(false가 주석 제거입니다)
      }
    }
  }
})
```

## 최적화 결과 확인

빌드 전후 사이즈를 비교해보겠습니다:

```bash
npm run build
```

최적화 전:
<img width="557" alt="image" src="https://github.com/user-attachments/assets/47010d3e-5d64-422e-b26c-b8e4a7b65d4f" />


최적화 후:
<img width="556" alt="image" src="https://github.com/user-attachments/assets/a943b855-1eed-4460-b31f-80d2803d94ca" />


## 마무리

vite의 간단한 설정으로 번들 사이즈를 줄임으로써 초기 로딩 속도 개선에 큰 도움이 됩니다
