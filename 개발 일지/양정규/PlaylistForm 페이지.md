# PlaylistForm 페이지 문서

이 문서는 `src/pages/PlaylistForm` 폴더 내 코드가 어떤 기능을 제공하며, 각 파일·컴포넌트를 통해 어떤 사용자 경험(UX)을 구현했는지 팀원들과 공유하기 위해 작성되었습니다.

---

## 1. 개요

- **플레이리스트 등록/수정 페이지**
- React Hook Form, Zod, React Query를 기반으로 구현
- 탭 구조를 통해 `제목/내용`과 `영상 목록` 단계를 구분하여 입력 유도
- 드래그 앤 드롭으로 영상 순서 변경, 썸네일·해시태그 설정, 공개 여부 토글 제공

## 2. 디렉토리 구조

```
src/pages/PlaylistForm/
├─ components/      # 페이지를 구성하는 UI 컴포넌트 모음
├─ hooks/           # 커스텀 훅 (폼 관리, API 호출, 드래그 앤 드롭 등)
├─ queries/         # React Query 키·쿼리 정의
├─ services/        # API 호출 로직 (fetch/create/update)
└─ model/           # 타입 정의 및 Zod 스키마
```

## 3. 주요 기능

- 플레이리스트 생성 및 수정
- `제목`, `설명`, `해시태그`, `공개 여부`, `썸네일` 필드
- `영상 추가·삭제·재정렬(Drag & Drop)`
- 실시간 유효성 검사(제목 길이, 영상 존재 여부 등)
- 단계별 탭 UI로 입력 상태 표시 및 이동 제어
- 로딩 상태, 에러 바운더리, 토스트 알림

## 4. 컴포넌트 설명

### PlaylistFormPage.tsx

- 최상위 컴포넌트
- `<ErrorBoundary>`로 예외 처리, `<Suspense>`로 서버 데이터 로딩 대기

### PlaylistFormContent.tsx

- 실제 폼 로직 담당
- `useForm<PlaylistFormValues>` + `zodResolver(playlistFormSchema)`
- `useGetPlaylistQuery`로 수정 모드 데이터 초기화
- 탭 전환, 버튼 텍스트·활성화 제어, 폼 제출 핸들러

### 주요 하위 컴포넌트 (components/)

- `FormHeader` : 뒤로가기, 제목 표시
- `PlaylistInfoForm` : 제목, 설명, 해시태그, 공개 여부, 썸네일 입력 UI
- `VideoListForm` : 영상 URL 입력, 목록 표시, 삭제 모달, Drag & Drop
- `Tabs` / `TabItem` : 단계별 네비게이션
- `VideoItem` : 리스트 내 개별 영상 아이템
- `DeleteConfirmModal` : 영상 삭제 확인 모달
- `FormLoadingFallback` : 초기 로딩 UI

## 5. 커스텀 훅 (hooks/)

- **useSubmitPlaylist** : 신규 플레이리스트 등록 뮤테이션
- **useUpdatePlaylistForm** : 기존 플레이리스트 수정 뮤테이션
- **useGetPlaylistQuery** : 단일 플레이리스트 조회 (React Query)
- **useDragAndDrop** : HTML5 Drag & Drop API 래핑
- **useVideoManagement** : 영상 추가·삭제·중복 검사 로직
- **useFormNavigation** : 탭별 이동 로직 (완료 기준, 활성화 제어)

## 6. 쿼리 정의 (queries/)

- **playlistQueryKeys** : React Query 키 관리
- **playlistQuery** : `getPlaylist` API 호출 함수

## 7. 서비스 로직 (services/playlistService.ts)

- API 함수
  - `getPlaylist(playlistId)`
  - `createPlaylist(values)`
  - `updatePlaylist(playlistId, values)`

## 8. 데이터 모델 (model/)

- **types/** : `PlaylistFormValues`, `VideoFormItem` 등 TS 타입 정의
- **playlistFormSchema** : Zod 스키마로 각 필드 유효성 검증 규칙 선언

## 9. 고려사항 및 UX 포인트

1. **생성 vs 수정 모드 분기**
   - `useParams`에서 `id` 유무로 모드 판단
2. **실시간 검증**
   - `mode: 'onChange'` 설정으로 즉각 피드백
3. **단계별 완료 상태 표시**
   - 제목 입력, 영상 추가 유무에 따라 탭 체크 표시
4. **버튼 활성화/비활성화**
   - 입력 단계에 따라 ‘다음’, ‘생성하기/수정하기’ 토글
5. **로딩·에러 처리**
   - `<Suspense>` + `<ErrorBoundary>`
   - `useToast`로 사용자에게 에러 메시지 표시
6. **영상 관리**
   - URL 파싱, 썸네일 미리보기
   - 중복 URL 검사, 삭제 확인 모달
   - Drag & Drop 순서 변경 반영

## 10. 사용 예시 흐름

1. 페이지 진입 (`/playlists/new` 또는 `/playlists/:id/edit`)
2. 제목/설명/해시태그 등 입력 후 ‘다음’ 클릭
3. 영상 URL 추가 → 목록에 쌓임
4. 필요 시 순서 변경, 삭제
5. ‘생성하기’ 또는 ‘수정하기’ 클릭 → API 호출
6. 성공 시 `/playlists` 목록 페이지로 리다이렉트

---

> **참고**: 공통 UI 컴포넌트(`Button`, `Form`, `Modal` 등)와 글로벌 상태(`useToast`, `useUserStore`)는 `@/shared`에서 관리됩니다.
