# Toasts

Toasts are at the root of the app. They can be called anywhere in the app as they're "stored" in the apollo cache.

You can use them as follow :

```tsx
import { addToast } from "~/core/apolloClient";

// In you component
addToast({
  message: "I am a super toast",
  severity: "info",
  autoDismiss: false,
});

// In the need of using only a translation key
addToast({
  message: "Whatever I will be override",
  severity: "danger",
  translateKey: "core:utils:translation-key",
});
```

Severity can either be `info`, `success` or `danger`.

You can find the code [here](https://github.com/getlago/lago-front/blob/main/src/core/apolloClient/cache/toastVar.ts)
