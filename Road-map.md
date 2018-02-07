Welcome to the moq.ts wiki!

Ability to play a setup for provided time and after that it would discarded.
```typescript
.setup(instance => instance.some(), 1)
.returns(true)

instance.some() //returns true
instance.some() //the setup is not defined and the call result is not defined as result
```




