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

//preferred way to implement 
const sequence = new Sequence()
.insequence(mock1, instance => instance.some())
.insequence(sequence, instance => instance.some());
//act
sequence.verify(Times.Once()); //ok
sequence.verify(Times.Newer()); //fail

const sequence2 = new Sequence();
mock2.insequence(sequence2, instance => instance.some());
mock1.insequence(sequence2, instance => instance.some());
//act
sequence2.verify(); //fail
```