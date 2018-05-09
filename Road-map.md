Welcome to the moq.ts wiki!

* Ability to play a setup for provided time and after that it would discarded. 
Implemented as 2.6.0.
```typescript
.setup(instance => instance.some())
.play(PlayTimes.Once())
.returns(true)

instance.some() //returns true
instance.some() //the setup is not defined and the call result is not defined as result
```

* Sequence support
```typescript
const mock1 = new Mock()
.setup(instance => instance.some())
.returns(true);

const mock2 = new Mock()
.setup(instance => instance.some())
.returns(true);

mock1.object().some();
mock2.object().some();

const sequence = new Sequence();
mock1.insequence(sequence, instance => instance.some());
mock2.insequence(sequence, instance => instance.some());
sequence.verify(Times.Once()); //ok
sequence.verify(Times.Newer()); //fail

const sequence2 = new Sequence();
mock2.insequence(sequence2, instance => instance.some());
mock1.insequence(sequence2, instance => instance.some());
sequence2.verify(); //fail
```

* Match rest parameters
```typescript
    interface IFoo {
      bar(...p: any[]): void;
    }
    
    const fooMock = new Mock<IFoo>()
      .setup(instance => instance.bar(It.IsAnyRestParameters()))
      .callback((...args) => console.log(args));

    fooMock.object().bar(1, 2, 3); // logs [1, 2, 3]
```