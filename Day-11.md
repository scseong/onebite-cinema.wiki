https://nextjs.org/docs/messages/missing-suspense-with-csr-bailout

Error occurred prerendering page "/". Read more: https://nextjs.org/docs/messages/prerender-error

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