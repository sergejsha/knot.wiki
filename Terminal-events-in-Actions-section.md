Perform-handlers declared in `actions {}` section must never terminate in order to perform actions multiple times.

In the example below, the `Action.Load` observable will complete when `onErrorReturn` is executed. 

```kotlin
actions {
    perform<Action.Load> {
        flatMapSingle<String> { loadData() }
            .map<Change> { Change.Load.Success(it) }
            .onErrorReturn { Change.Load.Failure(it) }
    }
}
```

Knot will throw an `IllegalStateException` when the observable terminates in order to signal the implementation error. Applying `onErrorReturn` onto the single inside the `flatMapSingle` operator solves the issue. Here is the corrected implementation.

```kotlin
actions {
    perform<Action.Load> {
        flatMapSingle<String> { 
            loadData()
                .map<Change> { Change.Load.Success(it) }
                .onErrorReturn { Change.Load.Failure(it) }
        }
    }
}
```