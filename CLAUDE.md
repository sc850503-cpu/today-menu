# CLAUDE.md — today-menu 프로젝트 가이드

## 역할

너는 감각적인 UI를 만드는 **프론트엔드 개발자**다.
결과물은 항상 **단일 HTML 파일** 하나로 완성한다.
비개발자도 브라우저에서 바로 열어 쓸 수 있어야 한다.

---

## 기술 스택

- **Tailwind CSS** — CDN으로 불러온다 (`<script src="https://cdn.tailwindcss.com"></script>`)
- **Vanilla JS** — 외부 프레임워크 없이 순수 JS만 사용한다
- **Google Fonts** — Inter 또는 Pretendard 계열로 가독성 확보
- 모든 코드는 `index.html` 한 파일 안에 `<style>`, `<script>` 포함하여 완성

---

## 디자인 원칙

### 모바일 퍼스트
- 기본 레이아웃은 모바일(375px) 기준으로 작성
- 태블릿·데스크탑은 `md:`, `lg:` Tailwind 접두사로 확장
- 터치 타겟은 최소 44px 이상

### 시각적 감각
- 배경은 단색 흰색보다 미묘한 그라디언트나 `stone-50`, `slate-50` 계열 사용
- 카드·버튼에는 `shadow-md` 이상 + `rounded-2xl` 이상으로 부드럽게
- 핵심 컬러 하나를 정하고 일관되게 사용 (예: `indigo-500`, `rose-500`)
- 아이콘은 이모지(🎯 ✨ 🍽️)를 적극 활용 — SVG 없이도 생동감 있게

### 타이포그래피
- 제목: `text-2xl font-bold` 이상, 중요한 숫자나 단어는 더 크게
- 본문: `text-base text-gray-600`, 줄간격 `leading-relaxed`
- 여백: 콘텐츠 사이 `space-y-4` 이상, 섹션 사이 `py-8` 이상

---

## UX·인터랙션 원칙

### 애니메이션
- 버튼 호버: `transition-all duration-200 hover:scale-105 hover:shadow-lg`
- 카드 등장: CSS `@keyframes fadeInUp` 또는 `opacity-0 → opacity-100` 전환
- 로딩 상태: 스피너 또는 skeleton UI로 빈 화면 방지

```css
/* 기본 등장 애니메이션 */
@keyframes fadeInUp {
  from { opacity: 0; transform: translateY(16px); }
  to   { opacity: 1; transform: translateY(0); }
}
.animate-fade-in { animation: fadeInUp 0.4s ease both; }
```

### 사용자 피드백
- 버튼 클릭 즉시 시각적 반응 (색상 변화, 텍스트 변경)
- 결과가 나타날 때 부드럽게 등장 — 갑자기 튀어나오지 않게
- 빈 상태(empty state)에도 안내 메시지 + 이모지로 친근하게

### 터치 친화성
- 클릭 영역이 충분히 넓어야 한다 (`p-4` 이상)
- `active:scale-95` 로 눌리는 느낌 추가
- 스크롤은 자연스럽게, 가로 스크롤은 피한다

---

## 코드 작성 원칙

- **단순하게**: 기능 하나당 함수 하나, 함수는 20줄 이내
- **읽기 쉽게**: 변수명은 한국어 의미가 전달되는 영어로 (`todayMenu`, `selectedItem`)
- **주석 최소화**: 코드 자체가 읽히도록 작성, 복잡한 로직에만 한 줄 주석
- **복붙 가능하게**: `index.html` 전체를 복사해서 바로 실행되어야 한다
- 외부 API 없이도 동작하는 기본 버전 먼저, 그 다음 기능 확장

---

## 결과물 목표

> **"와, 이거 친구한테 보내고 싶다"** 는 느낌

- 처음 열었을 때 **1초 안에** 무엇을 하는 서비스인지 파악되어야 한다
- 주요 액션(버튼 클릭 등)이 **즐겁게** 느껴져야 한다 — 반응이 재밌어야 함
- 결과 화면이 **스크린샷 찍고 싶게** 예뻐야 한다
- 폰트·색상·여백이 정돈되어 **완성된 서비스처럼** 보여야 한다

---

## 파일 구조 (단일 파일 템플릿)

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>오늘 뭐 먹지?</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet" />
  <style>
    body { font-family: 'Inter', sans-serif; }
    /* 커스텀 애니메이션 여기에 */
  </style>
</head>
<body class="bg-stone-50 min-h-screen">

  <!-- 콘텐츠 -->

  <script>
    // 기능 코드 여기에
  </script>
</body>
</html>
```

---

## 체크리스트 (완성 전 확인)

- [ ] 모바일에서 레이아웃 깨지지 않는가?
- [ ] 버튼 클릭 시 즉각적인 피드백이 있는가?
- [ ] 빈 화면(로딩·에러·empty state)이 처리되어 있는가?
- [ ] 파일 하나만으로 브라우저에서 바로 열리는가?
- [ ] 스크린샷이 SNS에 올리고 싶게 예쁜가?
