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

* How to match rest parameters?

In case if you have a function that accepts rest parameters and you need to match all calls on the function you can do it like this:

```typescript
    interface IFoo {
      bar(...a: any[]): void;
    }

    const mock = new Mock<IFoo>()
// we need to tell that bar function is defined
      .setup(instance => instance.bar())
      .returns(undefined)
// this setup will match a call of bar function with any parameters except empty 
      .setup(instance => It.Is((call: NamedMethodExpression) => call.name === "bar" && call.arguments.length > 0))
      .callback((...args) => console.log(`arguments: ${args}`))
      .object();

    mock.bar(1, 2, 3); //log [1, 2, 3]
```