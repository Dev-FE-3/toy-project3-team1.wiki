> 본 글에서는 FOUT 현상을 개선하여 UX를 개선하는 과정을 설명합니다.

<br>

## 폰트 로딩과 UX
웹사이트의 사용자 경험을 개선하는 중요한 요소 중 하나는 폰트 로딩 최적화입니다. 잘못된 폰트 로딩 방식은 페이지 속도를 저하시킬 뿐만 아니라, 콘텐츠가 갑자기 움직이는 레이아웃 시프트(Layout Shift) 문제가 발생하기도 합니다.

이러한 문제를 방지하고 원활한 폰트 렌더링을 구현하기 위해 `font-display: swap;`를 활용하여 폴백 폰트를 설정하는 방식에 대해 알아보겠습니다. 

먼저 CDN, 폴백, 폰트 로드 과정에 대해 간단히 알아보겠습니다.

<br>

## CDN
### Content Delivery Network

CDN(콘텐츠 전송 네트워크)은 전 세계 여러 서버에 웹 콘텐츠(이미지, CSS, JavaScript, 폰트 등)를 배포하여 빠르게 제공하는 기술입니다. 대표적으로 Google Fonts와 같은 서비스가 CDN을 기반으로 합니다.

>✅ 장점
- **빠른 로딩 속도**: 사용자의 물리적 위치와 가까운 서버에서 폰트를 다운로드, 지연 시간을 대폭 줄임
- **브라우저 캐싱 활용**: 동일한 CDN에서 폰트를 제공하는 경우, 캐싱된 폰트 재사용 가능
- **서버 부담 감소**: CDN이 제공하는 폰트 사용으로 서버 부하가 줄어듦

특히 캐싱된 폰트를 재사용 할 수 있다는 장점이 있어 많은 서비스에서 CDN을 활용합니다.

>📌 Google Fonts
```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@400;700">
```

그러나 웹 폰트를 사용하면 인터넷 연결 상태에 따라 폰트가 호출되기 전까지 텍스트가 뜨지 않을 수 있습니다. 사용자 입장에서는 매우 난감하겠죠? 웹 폰트 호출 전까지 텍스트 콘텐츠를 보여줄 폴백 폰트가 필요합니다.

<br>

## 폴백
### Fallback

폴백은 주어진 리소스를 사용할 수 없을 때 대체할 옵션을 제공하는 것을 의미합니다.
폴백 폰트는 웹폰트가 로드되지 않을 경우 임시로 표시되는 대체 폰트입니다. 폴백 폰트가 적절하지 않으면 레이아웃 시프트가 발생할 수 있기에, 설정한 폰트와 비슷한 크기와 스타일을 가진 폰트를 선택하는 것이 중요합니다.

>📌 Noto Sans KR 폴백 설정
```css
body {
  font-family: "Noto Sans KR", "맑은 고딕", sans-serif;
}
```

위 코드에서는 Noto Sans KR이 없을 경우, 한글 폰트와 크기가 유사한 맑은 고딕을 대신 사용합니다.

<br>

## 폰트 로드 과정
폰트를 로드하는 과정을 살펴보면 앞서 나누었던 내용들이 더 와닿을 것 같습니다.
![image](https://web.dev/static/articles/optimize-webfont-loading/image/font-critical-rendering_1920.png?hl=ko)

>
1. HTML 문서 요청
2. HTML 응답 파싱 -> DOM 구성
3. CSS, JS, 기타 리소스 검색 -> 요청 전달
4. 모든 CSS 콘텐츠 수신 -> CSSOM 생성 후 DOM 트리와 결합 -> 렌더링 트리 생성
💡 렌더링 트리가 페이지에서 지정된 텍스트를 렌더링하는 데 필요한 폰트 변형을 나타낸 후에 **폰트 요청 전달**
5. 브라우저가 레이아웃을 실행 -> 콘텐츠 페인트
💡 폴백 폰트가 없는 경우, 브라우저에서 텍스트 픽셀을 렌더 못할 수 있음( **FOIT** )
💡 폴백 폰트가 있는 경우, 먼저 표시되었다가 웹폰트가 로드되면 교체될 수 있음 ( **FOUT** )
6. 폰트를 사용할 수 있게 되면 브라우저가 텍스트 픽셀을 그림<br>

브라우저가 폰트를 적용하는 과정에서 방식에 따라 글자가 안보이다가 보이거나(**FOIT**), 폰트가 달라지며(**FOUT**) UX에 나쁜 영향을 줄 수 있음 발생할 수 있습니다.

>- **🤔 `rel="preload"`를 써서 로드를 앞당기면 안되나요?**
기본적으로 브라우저는 렌더링 트리를 생성할 때까지 폰트 요청을 지연합니다.
1~2개의 폰트를 `preload`하면 렌더링 트리 생성 전에 폰트를 다운로드 하여 FOIT/FOUT 현상을 줄이고 렌더링 속도를 개선할 수 있습니다.<br>
모든 폰트를 `preload`하는 것은 성능에 부담을 줄 수도 있습니다. 따라서 주요 weight(400, 700)만 `preload`하는 것이 좋습니다. <br>
💡 꼭 필요한 weight만 `preload` 합니다
```
<link rel="preload" href="https://cdn.example.com/fonts/MyFont-400.woff2" as="font" type="font/woff2" crossorigin="anonymous">
<link rel="preload" href="https://cdn.example.com/fonts/MyFont-700.woff2" as="font" type="font/woff2" crossorigin="anonymous">
```

<br>

## font-display: swap;

CSS의 `font-display` 속성을 사용하면 폰트 로딩 방식을 제어할 수 있습니다. 그중 `swap` 옵션은 폴백 폰트를 먼저 표시한 후, 웹폰트가 로드되면 교체하는 방식을 의미합니다.
![image](https://simonhearne.com/images/layout-shifts-webfonts/font-display.png)
>📌 Google Fonts - `display = swap`
```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@400;700&display=swap">
```
 📌 Noto Sans KR - `font-display = swap`
```css
@font-face {
  font-family: "Noto Sans KR";
  font-weight: 100;
  font-style: normal;
  src: local("Noto Sans KR Thin"),
       url("/fonts/NotoSansKR-Thin.woff2") format("woff2");
  font-display: swap;
}
```

<br>

>✅ 장점
- FOIT(Flash of Invisible Text) 문제 방지 → 웹폰트가 로드될 때까지 텍스트를 숨기지 않음
- 폴백 폰트가 먼저 표시되므로 콘텐츠 가독성이 향상됨

>⚠️ 주의할 점
- 웹폰트와 폴백 폰트의 크기 차이가 크다면 텍스트가 이동하는 레이아웃 시프트 문제가 발생할 수 있음 → 비슷한 크기의 폴백 폰트를 선택해야 함


<br>

## 👀 최적의 폰트 로딩 전략이란 무엇인가
### 실무에서는 어떨까? 강사님께서 답변해주셨습니다.

>**CDN을 사용하는지?**

규모가 있는 회사라면 CDN을 구축한다고 합니다.
하지만 보이는 것에 비해 많은 리소스를 투자해야 하기 때문에
브랜드 아이덴티티를 보여줄 수 있는 몇 군데에만 웹폰트를 사용하고 본문에는 되도록이면 사용하지 않는다고 합니다.

> **FOUT 현상을 고려하는지?**

FOUT 현상이 서비스에 얼마나 영향을 끼치는지 고려해야 한다고 합니다.
깜빡이는 단 1초를 개선하기 위해 신경 써야할 게 더 늘어나기 때문이죠. 

<br>

### 내가 생각하는 해답은...
저는 UX를 고려하여 사용자가 깜빡임 없는 부드러운 화면을 보았으면 하는 마음에
웹폰트 사용 시 발생하는 FOUT 현상을 최대한 막고자 했습니다. 
CDN 대신 폰트 파일을 배보파일에 포함시키는 방식을 채택했습니다.

FOUT 현상을 신경쓰지 않는다면, **CDN을 사용하는 것이** 가장 효율적인 것 같습니다.

<br>

## 팀원의 아이디어

이번에 진행하는 토이프로젝트 3 팀원 분께서 해결책을 제안해주셨습니다.

<image src="https://velog.velcdn.com/images/j0n0m2/post/0900a091-aa2b-45be-aebc-22577a782fd1/image.png" width="450px"/>

해당 방법에서 조금 더 나아가 웹 폰트를 preload하여 FOUT에서 현상을 완전히 방지할 수 있게되었습니다.

>**html**
```html
    <link
      rel="preload"
      href="/fonts/NotoSansKR-Medium.woff2"
      as="font"
      type="font/woff2"
      crossorigin="anonymous"
    />
    <link
      rel="preload"
      href="/fonts/NotoSansKR-Regular.woff2"
      as="font"
      type="font/woff2"
      crossorigin="anonymous"
    />
```

>**globals.css**
```css
@layer base {
  html,
  body {
    font-family: 'Noto Sans KR', 'Noto Sans KR Local', sans-serif;
  }
}
```

<br><br>

### 과정
Vite 개발 환경에서 앱을 확인할 때는 직접 올린 폰트 파일이 캐싱되지 않았습니다. 직접 http 서버를 열어본 후 웹 폰트를`@font-face`로 등록 해두면 캐싱을 알아서 해준다는 사실을 알게되었습니다.
>**font.css**
```css
@font-face {
  font-family: 'Noto Sans KR';
  font-weight: 400;
  font-style: normal;
  src: url('/fonts/NotoSansKR-Regular.woff2') format('woff2');
  font-display: swap;
}
@font-face {
  font-family: 'Noto Sans KR';
  font-weight: 500;
  font-style: normal;
  src: url('/fonts/NotoSansKR-Medium.woff2') format('woff2');
  font-display: swap;
}
```

![](https://velog.velcdn.com/images/j0n0m2/post/2d4bf13b-e949-4a26-9d87-19f461fa3d2c/image.png)

---
<br>

### 결론
<image src="https://velog.velcdn.com/images/j0n0m2/post/bd2babe8-8ec4-4b98-be7f-12143e31d3cf/image.png" width="500px"/>

기본 폰트 두께를 500으로 설정하고 나머지 본문 폰트 두께를 400으로 설정하여 두께에서도 flash가 일어나지 않도록 수정했습니다.

기획하고 있는 서비스에서 사용하는 폰트는 하나이며 그 중에서도 사용하는 두께가 두 개뿐이라 가능한 방법인 것 같습니다. 

FOUT를 경험하고 보니 폰트를 다양하게 사용하면 안되는 이유를 알것 같네요 🧐

---

## 배포 그 이후,,,
### 캐싱 외않되?
이번 프로젝트는 Netlify로 배포하고 있습니다. 그렇다보니 배포 설정 파일에서 폰트 파일 캐싱 설정을 따로 하지 않았더니 폰트 파일을 매번 요청하고 있었습니다. FOUT를 고려하고 CDN을 쓰는 이유를 알 것 같습니다. 😮‍💨

>폰트 파일 캐싱 설정
**Netlif.toml**
```toml
[[headers]]
  for = "/fonts/*"
    [headers.values]
    Cache-Control = "public, max-age=31536000, immutable"
    Access-Control-Allow-Origin = "*"
```



## **용어 정리**
>FOUT : flash of unstyled text
FOIT : flash of invisible text
FOUC : flash of unstyled content

---
## 참고
- [본문 - FOUT 현상을 막아보자](https://velog.io/@j0n0m2/%ED%8F%B0%ED%8A%B8-CDN-%EA%B7%B8%EB%A6%AC%EA%B3%A0-%ED%8F%B4%EB%B0%B1)
- [웹 폰트(Web Font) 최적화 하는 법](https://www.datoybi.com/Web-font-optimization/)
- [WebFont 로드 및 렌더링 최적화 - Ilya Grigorik](https://web.dev/articles/optimize-webfont-loading?hl=ko)
- [How to avoid layout shifts caused by web fonts - Simon Hearne](https://simonhearne.com/2021/layout-shifts-webfonts/)