Sometimes it is needed to configure a mock object in a way when an arbitrary property returns a spy function.
Here you can find a full configuration for such behaviour:

``` typescript
it("Returns a spy function", () => {
        const mock = new Mock<any>();
        mock
            .setup(() => It.IsAny())
            .callback(interaction => {
                const source: { __map: any } = (mock as any);
                source.__map = source.__map || {};
                if (interaction instanceof GetPropertyInteraction) {
                    if (source.__map[interaction.name] === undefined) {
                        source.__map[interaction.name] = (...args) => {
                            mock.tracker.add(new NamedMethodInteraction(interaction.name, args));
                        };
                    }
                    return source.__map[interaction.name];
                }
                if (interaction instanceof SetPropertyInteraction) {
                    return true;
                }
            });

        const actual = mock.object().func(1);
        expect(actual).toBe(undefined);
        mock.verify(instance => instance.func(1));
    });
```

You can find more tests for this configuration in [loose.spec.ts](https://github.com/dvabuzyarov/moq.ts/blob/master/projects/moq/src/integration.specs/loose.spec.ts)