## Next.js 스트리밍과 스켈레톤 UI 적용: React Suspense와 react-loading-skeleton을 활용한 데이터 로딩 최적화

### 1. 추천 영화 섹션과 모든 영화 섹션을 스트리밍 적용

Suspense 컴포넌트를 활용해 각 섹션별로 데이터를 병렬로 불러오도록 구성

```tsx
export default function Home() {
  return (
    <>
      <div className={style.container}>
        <section className={style.recommend}>
          <h2>지금 가장 추천하는 영화</h2>
          <Suspense fallback={<MovieListSkeleton count={3} />}>
            <MovieContainer fetchFn={fetchRecoMovies} />
          </Suspense>
        </section>
        <section className={style.all}>
          <h2>등록된 모든 영화</h2>
          <Suspense fallback={<MovieListSkeleton count={5} />}>
            <MovieContainer fetchFn={fetchAllMovies} />
          </Suspense>
        </section>
      </div>
    </>
  );
}
```

### 2. 스켈레톤 UI 구현

데이터가 로딩되는 동안 보여줄 스켈레톤 UI는 react-loading-skeleton 라이브러리를 사용

스켈레톤 아이템의 개수를 쉽게 전달하기 위해 MovieListSkeleton과 MovieItemSkeleton 두 단계로 나누어 구현

```tsx
import MovieItemSkeleton from "./movie-item-skeleton";
import "react-loading-skeleton/dist/skeleton.css";

export default function MovieListSkeleton({ count }: { count: number }) {
  return (
    <ul>
      {Array.from({ length: count }).map((_, i) => (
        <MovieItemSkeleton key={i} />
      ))}
    </ul>
  );
}
```
```tsx
import Skeleton, { SkeletonTheme } from "react-loading-skeleton";
import style from "./movie-item-skeleton.module.scss";

export default function MovieItemSkeleton() {
  return (
    <SkeletonTheme baseColor="#202020">
      <div className={style.container}>
        <Skeleton className={style.poster} />
        <div className={style.info}>
          <Skeleton className={style.title} />
          <Skeleton className={style.genre} />
        </div>
      </div>
    </SkeletonTheme>
  );
}
```

### (+) 애니메이션 적용과 접근성 문제

- 문제: SkeletonTheme 컴포넌트에 baseColor와 highlightColor를 지정해 애니메이션 효과를 적용하려고 했는데 애니메이션이 동작하지 않음
- 원인: 개발자 도구로 살펴보니, CSS에서 .react-loading-skeleton 클래스에 display: none이 적용
  - 이유: "모션 감소(prefer-reduced-motion)" 설정이 켜져 있을 때 애니메이션을 비활성화하도록 WCAG 2.2 접근성 가이드라인에 따라 기본 설정된 것 (애니메이션으로 인한 어지러움/메스꺼움 유발)
- 해결방법: 글로벌 CSS에 해당 변수를 `block !important`로 덮어쓰기. (하지만, 접근성 준수를 위해 애니메이션 적용하지 않음)
