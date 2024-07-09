## 🧗‍♂️문제 상황

현 프로젝트에서는 모달창을 띄울 때와 서로 독립적인 데이터를 가진 레이아웃을 렌더링할 때 사용한다.

그런데 마이페이지에서는 SalesTable, ShoppingTable 컴포넌트에서 2개의 API 를 호출하고 page.tsx 에서 Point, 개인정보 API 2개를 호출한다.
그 데이터를 관리하여 컴포넌트에서 렌더링하는 식으로 진행하였다.

하나의 페이지에서 아래와 같은 컴포넌트가 4개가 있으니 /auth/profile 페이지를 접근하였을 때 로딩 시간이 길어졌다.
동일하게 admin 페이지에서도 동일하게 3개의 API를 호출하니 로딩시간이 길어졌다.

![admin directory](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FYRGUr%2FbtsIrbefPPx%2FabUZ092dAvtdPgdAvEUGGk%2Fimg.png)
![profile directory](https://img1.daumcdn.net/thumb/R640x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FN8sHo%2FbtsIryNRGc1%2FtzgdxKIFrlt84RIkA1vQrK%2Fimg.png)

---

## 📝해결 접근 방법

페이지 접근 시에 page.tsx 는 server-side 에서 실행하고 client component 를 호출하는 식으로 진행되었다.

페이지 로드시간을 줄이기위해 아래와 같은 방법들을 생각하였다.

1. `useEffect` 로 fetch 메서드를 활용하여 `React`에서 `Suspense` 를 이용하여 렌더링이 준비되지 않았을 때 로딩화면을 보여주는 것은 사용자경험 측면에서는 좋지만 문제해결은 되지 않을 것 같았다.

2. 서버의 스펙이 좋으므로 서버에서 데이터를 모두 불러온 후 client component 에 전달하면 어떨까? 라는 생각을 했는데 이 또한 **server component** 에서 **client component** 로 전달할 수 있지만 이력서 승인테이블과 이력서 수정 승인테이블, 구매한 이력서 들은 페이지네이션으로 동작하기에 클라이언트에서 호출해야 했다.

3. 병렬라우팅을 진행하여 서버에서 동일한 레이아웃에서 여러개의 페이지를 동시에 렌더링을 진행하게 하여 **client component** 들도 렌더링 되는 시간이 빨라지고 서버에서 렌더링하는 것 또한 부담이 없기에 복잡한 라우팅 패턴을 구현할 수 있을 것 같았다.

Next.JS 의 **서버사이드 렌더링**의 이점을 살릴 수 있고 Modal 창을 클릭했을 때 url 조작도 할 수 있으며, 독립적인 페이지도 생성할 수 있기에 3번을 선택하기로 진행하고 문제해결에 나섰다.

---

## 🦾해결 방법

![병렬라우팅 소개](https://img1.daumcdn.net/thumb/R640x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FLh4p6%2FbtsIrbFiI3c%2Flny2TCTnQFSczkBsuPL7IK%2Fimg.png)

병렬라우팅은 layout.tsx 에서 props 로 컴포넌트를 받아와서 작성하면 된다. 

loading.tsx, error.tsx, 호출컴포넌트.tsx 를 정의하면 그에 맞게 오류, 로딩 컴포넌트이 렌더링이 된다.

이를 통해서 동일한 레이아웃에서 여러개의 페이지를 렌더링을 동시에 할 수 있도록 하는 기능이다.

### 🧑‍💼마이페이지


/auth/profile 페이지에서는 여러개의 독립적인 데이터를 호출해야하는 컴포넌트들이 있었으며 여러개의 슬롯을 정의하여 컴포넌트 분리를 하였다.

* 개인정보 수정
* 포인트
* 구매목록
* 판매목록
* 구매한 이력서 모달창
* 판매한 이력서 모달창

모달창도 추가적으로 분리하여 해당 모달창에서 새로고침, 직접적으로 접근 시 해당 페이지를 들어 갈 수 있는 `parallel routes interception` 을 이용하였다.

모든 슬롯에는 에러, 로딩, 호출컴포넌트 를 정의. 아래와 같이 정의하였다.

<div style="display: flex; justify-content: space-around;">
  <img src="https://img1.daumcdn.net/thumb/R640x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fnb2fO%2FbtsIrbk0VeM%2F7XCbkRMgKytAikbX9rB4u0%2Fimg.png" alt="profile directory 구조" style="width: 45%;">
  <img src="https://img1.daumcdn.net/thumb/R320x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fz6b2z%2FbtsItCviKek%2FtfXqq53Y4VUBRWluRmgkXk%2Fimg.png" alt="마이페이지 독립적이미지" style="width: 45%;">
</div>


```tsx
import { ReactNode } from 'react';

export default function Layout({
  children,
  point,
  orderlist,
  saleslist,
  orderModal,
  salesModal
}: {
  children: ReactNode;
  point: ReactNode;
  orderlist: ReactNode;
  saleslist: ReactNode;
  orderModal: ReactNode;
  salesModal: ReactNode;
}) {
  return (
    <div className="flex flex-col gap-12">
      <div>{children}</div>
      <hr />
      <div>{point}</div>
      <hr />
      <div>
        {orderModal}
        {orderlist}
      </div>
      <hr />
      <div>
        {salesModal}
        {saleslist}
      </div>
    </div>
  );
}
```

### 👮‍♂️관리자

/admin 페이지에서는 모든 컴포넌트들이 페이지네이션을 사용중이었기에 parallel routes interception 을 이용하여 모달창만을 분리시켰다. 

이력서를 클릭 시 모달창을 생성하고 URI 조작, 직접 그 페이지에 접근, 새로고침 시 하나의 독립적인 페이지를 들어갈 수 있게된다.

![profile directory](https://img1.daumcdn.net/thumb/R640x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fnb2fO%2FbtsIrbk0VeM%2F7XCbkRMgKytAikbX9rB4u0%2Fimg.png)

```tsx
import { ReactNode } from 'react';

export default function Layout({
  modal,
  children
}: {
  modal: ReactNode;
  children: ReactNode;
}) {
  return (
    <div>
      {children}
      {modal}
    </div>
  );
}
```

---

## 문제해결로 인한 얻은 점

 **1\. 모달창 구현**

  - **향상된 사용자 경험:** 이전에는 클라이언트 측에서 모달창을 렌더링했지만, 병렬 라우팅을 통해 서버 측에서 렌더링하여 더 빠른 로딩 속도와 향상된 사용자 경험을 제공합니다.
  - **URI 유지:** 모달창이 띄워져도 기존 페이지 URI가 유지되어 사용자 혼란을 방지하고 북마크 및 공유 기능을 용이하게 합니다.
  - **독립적인 코드 관리:** 모달창은 별도의 페이지로 관리되어 코드 분리성을 높이고 유지 관리를 용이하게 합니다.
  - **다양한 모달 유형 지원:** 이벤트 생성, 이력서 승인 등 다양한 모달 유형을 쉽게 구현할 수 있습니다.

  **2\. 독립적인 데이터 레이아웃 구현**

  - **개별 데이터 관리:** 프로필 페이지에서 본인 정보 수정, 포인트, 승인 이력서, 판매 이력서 등 서로 독립적인 데이터를 가진 컴포넌트를 분리하여 관리합니다.
  - **향상된 유연성:** 각 데이터 컴포넌트를 독립적으로 렌더링하여 레이아웃을 자유롭게 구성하고 필요에 따라 재사용할 수 있습니다.
  - **개선된 코드 가독성:** 코드 분리가 코드 가독성을 높이고 유지 관리를 용이하게 합니다.
  - **성능 최적화:** 서버 측 렌더링을 통해 각 데이터 컴포넌트에 필요한 데이터만 로드하여 성능을 최적화합니다.

  **3\. 서버 측 렌더링 활용**

  - **빠른 로딩 속도:** 서버 측에서 HTML을 렌더링하여 초기 페이지 로딩 속도를 크게 향상시킵니다.
  - **간편한 코드 작성:** 클라이언트 측 로직 없이도 서버 측에서 데이터를 처리하고 UI를 렌더링할 수 있습니다.
  - **코드 분리:** 클라이언트 측 코드와 서버 측 코드를 분리하여 코드 관리를 용이하게 합니다.

  **4\. 인터셉팅 라우팅 활용**

  - **모달창 URL 관리:** /admin/resumePending/\[id\] 와 같은 URL로 모달창을 호출하면서 실제 렌더링되는 경로는 (.)resumePending/\[id\] 로 설정하여 URL 구조를 명확하게 유지합니다.
  - **조건부 렌더링:** 인증 상태와 같은 특정 조건에 따라 슬롯을 렌더링하여 사용자 맞춤형 경험을 제공합니다.
  - **코드 재사용:** 동일한 URL이지만 완전히 분리된 코드를 사용하여 코드 재사용성을 높입니다.
