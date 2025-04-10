## useSearchParams() should be wrapped in a suspense boundary at page "/". 문제 해결
SearchBar 컴포넌트에서 useSearchParams 훅을 사용하여 URL의 검색 파라미터를 읽고 페이지가 로드될 때 input의 초기값을 설정해주는 기능을 구현하고 있었다. 

```tsx
"use client";

import Form from "next/form";
import { useSearchParams } from "next/navigation";
import { useState, useEffect } from "react";
import SearchButton from "./search-button";
import style from "./searchbar.module.scss";

export default function SearchBar() {
  const [search, setSearch] = useState("");
  const searchParams = useSearchParams();
  const q = searchParams.get("q") ?? "";

  const handleInputChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    setSearch(e.target.value);
  };

  useEffect(() => {
    setSearch(q);

    return () => setSearch("");
  }, [q]);

  return (
    <div>
      <Form action="/search" role="search" className={style.form}>
        <div className={style.searchbox_container}>
          <input
            id="search-input"
            value={search}
            onChange={handleInputChange}
            name="q"
            type="search"
            placeholder="검색어를 입력하세요 ..."
            required
          />
        </div>
        <SearchButton />
      </Form>
    </div>
  );
}
```
```tsx
import { PropsWithChildren } from "react";
import SearchBar from "./search/_components/searchbar";

export default function layout({ children }: PropsWithChildren) {
  return (
    <>
      <div>
        <SearchBar />
      </div>
      {children}
    </>
  );
}
```
개발 환경에서는 문제가 없었으나 테스트를 위해 빌드하고 실행하니 오류가 발생했다.

> ❌ useSearchParams() should be wrapped in a suspense boundary at page "/". Read more: https://nextjs.org/docs/messages/missing-suspense-with-csr-bailout

useSearchParams 훅을 사용하는 컴포넌트가 Suspense 컴포넌트로 감싸져 있지 않아 발생한 문제인 듯 했다. 오류에서 제공해준 페이지로 이동해서 확인해보았다.

> useSearchParams를 Suspense 없이 사용하면 페이지 전체가 클라이언트 사이드 렌더링(CSR)으로 처리됩니다. 이로 인해 초기 로딩 시 빈 페이지가 나타날 수 있습니다.

useSearchParams는 클라이언트에서만 동작하는 훅이다. useSearchParams는 쿼리스트링에 접근하는데 브라우저에서 전달하는 값이므로 빌드 타임에는 쿼리 스트링이 존재하지 않는다. 빌드 타임에 컴포넌트를 실행하면 useSearchParams 훅이 호출이 되어야하므로 에러가 발생한다. 빌드 타임에는 값을 알 수 없다.
 
➡️ useSearchParams를 사용하고 있는 컴포넌트를 클라이언트 측에서만 실행되도록, 사전 렌더링 과정에서 배제되도록 Suspense 컴포넌트를 감싸 fallback props로 대체 UI를 설정한다.

Suspense 컴포넌트는 사전 렌더링을 진행할 때 컴포넌트의 비동기 작업이 끝날 때까지 미완성 상태로 두고 넘어간다. useSearchParams는 비동기로 동작하여 쿼리스트링을 불러왔을 때 종료된다. 


```tsx
import { PropsWithChildren, Suspense } from "react";
import SearchBar from "./search/_components/searchbar";

export default function layout({ children }: PropsWithChildren) {
  return (
    <>
      <div>
        <Suspense>
          <SearchBar />
        </Suspense>
      </div>
      {children}
    </>
  );
}
```


그런데 [github discussion](https://github.com/vercel/next.js/discussions/61654)에서 app 디렉토리에 `loading.tsx`를 생성하여 해결한 사례도 있었다.
```tsx
// /app/loading.tsx
export default function Loading() {
  return <div>loading..</div>;
}
```

https://nextjs.org/docs/app/building-your-application/routing/loading-ui-and-streaming

Next.js는 loading.tsx 파일이 존재하면 해당 경로의 페이지 컴포넌트 전체를 Suspense로 자동으로 감싸준다. 그리고 fallback UI로 `loading.tsx`를 렌더링한다. 
**즉, `loading.tsx` 파일 생성 시 Next.js가 내부적으로 자동으로 Suspense 경계를 추가하기 때문에 Suspense 컴포넌트를 작성하지 않아도 오류가 발생하지 않는다.**

하지만 `loading.tsx`는 동일 경로의 모든 페이지에 적용되므로 특정 컴포넌트만 제어하려면 명시적 Suspense 사용할 것을 권장


##  SVG 파일을 React 컴포넌트처럼 사용하기
**1. SVG 를 컴포넌트로 변환시켜 주는 플러그인 패키지인 @svgr/webpack 설치**
```cmd
npm install @svgr/webpack
```

**2. webpack 설정 추가: next.config.js 파일에 설정 추가**
```mjs
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  /* config options here */
  webpack: (config) => {
    config.module.rules.push({
      test: /\.svg$/i,
      issuer: /\.[jt]sx?$/,
      use: ["@svgr/webpack"],
    });
    return config;
  },
};

export default nextConfig;
```

**3. SVG 파일을 컴포넌트처럼 import**
```tsx
import CancelIcon from "/public/cancel.svg";

<CancelIcon role="image" aria-label="검색어 초기화" />
```

### 상대 경로 ➡️ 절대 경로
public 폴더에 있는 svg 파일을 import 할 때 상대경로로 접근했었다. (자동 import가 되지 않아서..) 
```tsx
import CancelIcon from "../../../../../public/cancel.svg";
```
그런데 만약 파일의 위치가 이동되거나 구조가 바뀌면 수정하기 어려울 듯 했다. 따라서 절대 경로를 사용할 필요가 있었다.
`tsconfig.json` 파일에서 경로를 추가하려고 보니 
```json
    "paths": {
      "@/*": ["./src/*"]
    }
```
루트 디렉토리를 기준으로 경로가 설정되어 있다는 것을 알았다. paths의 상대 경로(./src/*)가 프로젝트 최상위에서 시작하기 때문에.
다음과 같이 수정했다.
```tsx
import CancelIcon from "/public/cancel.svg";
```

