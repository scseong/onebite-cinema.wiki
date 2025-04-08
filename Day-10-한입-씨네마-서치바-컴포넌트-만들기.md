### 요구사항
- 프로젝트에서 모든 페이지에 공통으로 노출되는 서치바(SearchBar)를 레이아웃 컴포넌트에 구현
- SearchBar 컴포넌트에서 input의 초기값을 검색 결과 쿼리 스트링 q의 값으로 설정

#### 초기 form 구현
`<Form>`의 `action="/search"` 속성으로 인해 검색 버튼 클릭 혹은 Enter 입력 시 ~/search?q={검색어}로 이동
```tsx
// app/(with-searchbar)/search/_components/searchbar.tsx
"use client";

import Form from "next/form";

export default function SearchBar() {
  return (
    <Form action="/search" role="search">
      <input
        id="search-input"
        name="q"
        placeholder="검색어를 입력하세요 ..."
        required
      />
      <button type="submit">검색</button>
    </Form>
  );
}

```

### 시도 1. layout에서 SearchBar 컴포넌트로 쿼리 스트링 전달
layout의 props에서 searchParams의 값을 가져와 SearchBar 컴포넌트로 전달하려 했으나 실패
➡️ layout 컴포넌트는 searchParams를 props로 전달받지 않음
> https://nextjs.org/docs/app/api-reference/file-conventions/layout#layouts-do-not-receive-searchparams

**Next.js 레이아웃은 페이지 컴포넌트와 달리 서버 측에서 초기 로드 시 단 한 번만 생성되며, 클라이언트 측 네비게이션 시 재렌더링되지 않는다**

### 시도 2. 클라이언트 컴포넌트에서 훅을 이용한 실시간 동기화




```tsx
// app/(with-searchbar)/search/_components/searchbar.tsx
"use client";

import Form from "next/form";
import { useSearchParams } from "next/navigation";
import SearchButton from "./search-button";

export default function SearchBar() {
  const searchParams = useSearchParams();
  const q = searchParams.get("q") ?? "";

  return (
    <Form action="/search" role="search">
      <input
        id="search-input"
        defaultValue={q}
        name="q"
        placeholder="검색어를 입력하세요 ..."
        required
      />
      <SearchButton />
    </Form>
  );
}
```

#### ⚠️ 검색 버튼 텍스트가 "검색중..."으로 변경되지 않는 문제 발생
SearchButton 컴포넌트를 사용하면 동작하지만, `<button>`을 직접 사용 시 텍스트 변경 안 됨

**원인**: `useFormStatus`는 동일한 컴포넌트에서 렌더링한 `<form>`에 대한 상태 정보를 반환 X

> https://ko.react.dev/reference/react-dom/hooks/useFormStatus

```jsx
function Form() {
  // 🚩 `pending`은 절대 true가 되지 않습니다
  // useFormStatus는 현재 컴포넌트에서 렌더링한 폼을 추적하지 않습니다
  const { pending } = useFormStatus();
  return <form action={submit}></form>;
}
```

**해결**: `<form>` 내부에 위치한 컴포넌트에서 useFormStatus를 호출

```tsx
// app/(with-searchbar)/search/_components/search-button.tsx
import { useFormStatus } from "react-dom";

export default function SearchButton() {
  const status = useFormStatus();

  return <button type="submit">{status.pending ? "검색중..." : "검색"}</button>;
}
```

### 구현 결과
![스크린 캡처_20250408_162823](https://github.com/user-attachments/assets/43356c31-3198-4e7e-92d1-5ff6604dd9cc)

