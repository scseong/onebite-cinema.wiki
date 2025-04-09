## Next.js에서 환경변수를 사용하는 방법
**1. 환경변수 파일 생성**

프로젝트 루트 디렉토리에 .env 파일을 생성하고 환경변수를 정의한다.

환경변수를 브라우저에서도 사용하려면 변수 이름에 `NEXT_PUBLIC_` 접두사를 붙여야 한다. Next.js는 `NEXT_PUBLIC_` 접두사를 붙이지 않으면 자동으로 서버에서만 사용하는 환경변수로 설정한다. 

```
# .env.local
NEXT_PUBLIC_API_SERVER_URL=http://localhost:12345
```

**2. 환경변수 읽기**

   환경변수는 `process.env`를 통해 접근할 수 있다.

```tsx
async function AllMovies() {
  const response = await fetch(`${process.env.NEXT_PUBLIC_API_SERVER_URL}/movie`);
  const allMovies: MovieData[] = await response.json();

  return (
    <ul>
      {allMovies.map((movie) => (
        <MovieItem key={movie.id} {...movie} />
      ))}
    </ul>
  );
}
```

## 디버깅을 위해 로깅

Next.js에서 fetch 메서드를 사용해 데이터 페칭을 할 때 데이터 캐싱이 어떻게 이루어지고 있는지 확인하기 위해 로깅을 설정한다. fetch를 사용하는 코드가 있다면 해당 요청에 대한 디버깅 로그가 출력된다.

fetch 호출 시 로깅을 활성화하고, 요청 URL을 전체(full URL)로 표시 (기본적으로 개발 환경에서만 활성화된다.)

```tsx
const response = await fetch(
  `${process.env.NEXT_PUBLIC_API_SERVER_URL}/movie`,
  { cache: "no-store" }
);
```

```ts
// next.config.ts
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  logging: {
    fetches: {
      fullUrl: true, // fetch 요청 URL 전체 표시
    },
  },
};

export default nextConfig;
```

```cmd
 │ GET https://onebite-cinema-api-chi.vercel.app/movie 200 in 1616ms (cache skip)
 │ │ Cache skipped reason: (cache: no-store)
```