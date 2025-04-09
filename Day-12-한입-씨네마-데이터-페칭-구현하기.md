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

## 

