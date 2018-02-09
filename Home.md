Welcome to the moq.ts wiki!

How to compare object by value not by a reference?
Just use one of packages for deep equality of objects.

``` typescript

import equal from "fast-deep-equal";
import { It } from "moq.ts";

export class Is<T> extends It<T> {
    public static Eq<T>(expected: T): T {
        const predicate = actual => equal(expected, actual);
        return new It<T>(predicate) as any;
    }
}
```

So you can use it like this
``` typescript
resolve<angular.IHttpService>($injections.angular.$httpService)
   .setup(instance => instance.get(url, Is.Eq({params: {budgetId: budgetId}})))
   .returns(resolvedPromise({data: [budgetUnionTransport]}));
```