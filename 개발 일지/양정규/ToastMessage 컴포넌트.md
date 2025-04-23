이 문서는 `src/pages/PlaylistCollection` 폴더 내 코드가 어떤 기능을 제공하며, 각 파일·컴포넌트를 통해 어떤 사용자 경험(UX)을 구현했는지 팀원들과 공유하기 위해 작성되었습니다.

---

## 1. 개요

- **플레이리스트 컬렉션 페이지**
- 내 플레이리스트 및 구독 중인 플레이리스트를 React Query 기반 무한 스크롤로 로드・표시
- 카드 UI로 제목, 썸네일, 아이템 개수 등의 메타정보 제공
- 각 카드 메뉴를 통해 삭제, 구독 취소 등의 액션 지원

## 2. 디렉토리 구조

```
src/pages/PlaylistCollection/
├─ components/      # UI 컴포넌트 모음 (리스트, 카드, 모달, 스켈레톤 등)
├─ hooks/           # 커스텀 훅 (무한 스크롤, 데이터 조회, 구독 취소 등)
├─ queries/         # React Query 키 및 쿼리 정의(useInfiniteQuery, useMutation)
├─ services/        # API 호출 로직 (Supabase 기반 CRUD 함수)
└─ model/           # 타입 정의 및 데이터 변환 유틸리티
```

## 3. 주요 기능

- 내 플레이리스트 조회 (`getMyPlaylists`)
- 구독 중인 플레이리스트 조회 (`getSubscribedPlaylists`)
- 플레이리스트 삭제 (`deletePlaylist`)
- 플레이리스트 구독 취소 (`unsubscribePlaylist`)
- 무한 스크롤 페이징(load more) 지원
- 로딩 스켈레톤, 에러 바운더리, 토스트 알림

## 4. 컴포넌트 설명

### PlaylistCollectionPage.tsx

- 최상위 래퍼 컴포넌트
- `<ErrorBoundary>`로 예외 처리, `<Suspense>`로 초기 로딩 대기

### PlaylistContent.tsx

- 페이지 핵심 로직 담당
- `usePlaylistCollectionInfiniteQuery` 훅 이용 데이터 로드
- 탭(`myPlaylists`/`subscribedPlaylists`) 전환 UI
- `CardList`에 데이터 전달, 스크롤 감지 시 다음 페이지 로드
- `usePlaylistCollectionUnsubscribeMutation`으로 구독 취소

### 주요 하위 컴포넌트 (components/)

- `Tab` : 내 플레이리스트, 구독 플레이리스트 탭 헤더
- `CardList` : 카드 배치 레이아웃
- `Card` : 단일 플레이리스트 카드 (썸네일, 제목, 아이템 수 등)
- `CardSkeleton` : 로딩 시 스켈레톤 UI
- `PlaylistMoreMenu` : 카드 내 추가 메뉴(삭제, 구독 취소)
- `DeleteConfirmModal` : 삭제・구독 취소 확인 모달
- `PlaylistLoadingFallback` : Suspense 대체 로딩 UI

## 5. 커스텀 훅 (hooks/)

- **usePlaylistCollectionInfiniteQuery** : `useInfiniteQuery` 기반 무한 스크롤 조회
- **usePlaylistCollectionUnsubscribeMutation** : 구독 취소용 `useMutation`
- **useInfiniteScroll** : 뷰포트 하단 감지 시 콜백 호출

## 6. 쿼리 정의 (queries/)

- **playlistCollectionQueryKeys** : React Query 키 그룹화
- **playlistCollectionQuery** : 쿼리 및 뮤테이션 훅 추출

## 7. 서비스 로직 (services/playlistCollectionService.ts)

- **Supabase**를 통한 CRUD 함수
  - `getMyPlaylists(profileId, {page, pageSize})`
  - `getSubscribedPlaylists(profileId, {page, pageSize})`
  - `getPlaylistCollection`(통합 조회)
  - `deletePlaylist(playlistId)`
  - `unsubscribePlaylist(playlistId)`
  - `getAllHashtags`, `getPlaylistsByHashtag` 등 부가 조회

## 8. 데이터 모델 (model/)

- **types/** : `DBPlaylist` 등 API 응답 타입 정의
- **utils/transformers** : 데이터 형태(UI용)로 변환하는 헬퍼 함수

## 9. 고려사항 및 UX 포인트

1. **무한 스크롤 처리**
   - `useInfiniteScroll`로 하단 도달 시 자동 페이지 로드
2. **로딩・에러 처리**
   - `<Suspense>` + `<ErrorBoundary>`, 스켈레톤 배치
   - `useToast`로 사용자에게 알림
3. **탭 전환 UX**
   - 명확한 분리: 내 플레이리스트 / 구독 중인 리스트
4. **카드 액션**
   - 삭제・구독 취소 시 확인 모달 표시
5. **반응형 레이아웃**
   - 다양한 화면 크기에 따른 그리드/리스트 지원

## 10. 사용 예시 흐름

1. 페이지 진입 (`/playlists`)
2. 기본 `내 플레이리스트` 탭 활성화, 첫 페이지 로드
3. 화면 스크롤 시 다음 페이지 자동 로드
4. `구독 중 플레이리스트` 탭 클릭 시 해당 리스트 로드
5. 카드 메뉴에서 `삭제` 또는 `구독 취소` 선택
6. 모달 확인 후 작업 수행, 토스트 알림, 리스트 갱신

---

> **참고**: 공통 UI 컴포넌트 및 글로벌 상태(`useToast`, `useUserStore`)는 `@/shared`에 위치합니다.
