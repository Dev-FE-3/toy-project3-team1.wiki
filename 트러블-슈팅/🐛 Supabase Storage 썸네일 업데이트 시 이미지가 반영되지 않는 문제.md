## 🐛 Supabase Storage 썸네일 업데이트 시 이미지가 반영되지 않는 문제

### 문제 요약

Supabase Storage에서 사용자의 플레이리스트 썸네일 이미지를 업로드한 뒤, 해당 URL을 DB에 업데이트했지만  
**UI에선 여전히 이전 썸네일 이미지가 표시되는 문제가 발생**함.

> 즉, Storage 이미지는 정상적으로 바뀌었지만, 브라우저에서는 이전 캐시된 이미지를 불러오는 현상.

---

### 원인 분석

- Supabase Storage에서 발급되는 공개 URL (`getPublicUrl`)은 **파일 경로 기반 고정 URL**이다.
- 브라우저나 CDN은 같은 URL이면 동일한 리소스로 간주하고 캐싱한다.
- 썸네일 이미지를 교체해도 URL이 같기 때문에, 브라우저는 캐시된 이미지를 그대로 표시하게 됨.

---

### 해결 방법: **캐시 무효화를 위한 쿼리 파라미터 추가**

이미지 URL에 타임스탬프를 쿼리 파라미터로 추가하여 브라우저가 **매번 새로운 리소스로 인식**하도록 유도함.

#### 📌 적용 코드

```ts
const {
  data: { publicUrl },
} = client.storage
  .from("images")
  .getPublicUrl(`playlist/${userId}/${playlistId}`);

// 캐시 무효화용 타임스탬프 추가
const cacheBustedUrl = `${publicUrl}?t=${Date.now()}`;

const { error: updateError } = await client
  .from("playlists")
  .update({ thumbnail_url: cacheBustedUrl })
  .eq("id", playlistId);
```

#### ✅ 결과

- 같은 경로라도 쿼리 파라미터가 다르기 때문에, 브라우저는 새로운 URL로 판단
- 이미지가 즉시 갱신되어 사용자에게 **정상적으로 새 썸네일이 표시됨**

---

### 기타 참고

- Supabase Storage 자체에는 CDN 캐시 설정 제어 권한이 없으므로, 쿼리 파라미터를 활용한 우회적 캐시 무효화는 현실적인 해결책임
- 이는 Cloudflare 등 CDN이 앞단에 있는 경우에도 동일하게 적용됨

---

### 개선 여지

- 일정 주기마다 `t=Date.now()`가 아닌 **날짜 기반 버전(`t=YYYYMMDDHHmm`)**을 사용하면 불필요한 캐시 미스 감소 가능
- 파일명 자체에 버전을 붙이는 방식(`thumbnail_v2.png`)도 구조적으로는 더 명확하지만, 관리 복잡도가 증가함
