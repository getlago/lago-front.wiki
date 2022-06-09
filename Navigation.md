# Navigation

We use [React Router V6](https://reactrouter.com/docs/en/v6) to deal with the navigation in the app.

You can find all the route definitions in the router file : [~/core/router/index.js](https://github.com/getlago/lago-front/blob/main/src/core/router/index.tsx).

## Route definitions

### Path definition

Always define the route as `const` and use it wherever you need it in the app :

```ts
// ⛔️ No
navigate("lago-route");

// ✅ Yes
const LAGO_ROUTE = "/whaterver";

navigate(LAGO_ROUTE);

// --------------------
const id = "param";
// ⛔️ No

navigate(`/route-with-param/${id}`);

// ✅ Yes
import { generatePath } from "react-router-dom";

const WITH_PARAM_ROUTE = "/route-with-param/:id";

navigate(generatePath(WITH_PARAM_ROUTE, { id }));
```

_Note_ : all route const name should follow the following pattern : `{ROUTE_NAME}_ROUTE`

### Route object

The route object can be of the following pattern :

```ts
import type { RouteObject } from "react-router-dom";

interface CustomRouteObject extends Omit<RouteObject, "children" | "path"> {
  path?: string | string[]; // Several paths can render the same Component
  private?: boolean; // Route is accessible only when user is logged in
  onlyPublic?: boolean; // Route is only accessible when user is NOT logged in
  redirect?: string; // Act as an alias but implies a redirection (used to maintain an old route)
  children?: CustomRouteObject[]; // Child routes -- used when the main component is a layout for example
}
```

## Navigation options

### disableScrollTop

React router has a behaviour on navigation, particularly with layouts : if you scroll in a page and then navigate, it will keep the position of the scroll.
You can find more infos about it from the [V5 doc](https://v5.reactrouter.com/web/guides/scroll-restoration) and multiple [issues/questions](https://stackoverflow.com/questions/36904185/react-router-scroll-to-top-on-every-transition).
In our app, the logic to prevent this behaviour is located in the [~/layout/SideNavLayout](https://github.com/getlago/lago-front/blob/main/src/layouts/SideNavLayout.tsx) file.

But on some cases we would like to keep the scroll (ex while navigating through tabs on a particular page).
To do that, you can use the following code while navigating :

```ts
navigate(WHATEVER_ROUTE, {
  state: { disableScrollTop: true },
});
```
