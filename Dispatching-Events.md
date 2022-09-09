In order to distribute analytics events to the regarding Analytics Services, SDK allows clients to register their own Event Dispatchers. Every dispatcher is responsible for delivering analytics events to a specific Analytics Service. 

<br><img src="https://user-images.githubusercontent.com/9117082/189352552-bf576f19-c20b-4228-b459-334c7de4362b.png" alt="Event Dispatchers" width="50%"/><br><br>

Decision of which events will be processed in any dispatcher is made in each dispatcher itself. The logic of this decision is implemented in the isSatisfied method specified in EventDispatcher interface.

```kotlin
interface EventDispatcher {

    fun logEvent(event: Event)

    fun isSatisfied(event: Event): Boolean
}
```

By this logic, essentially all events are delivered to all dispatcher implementations, but the dispatcher filters only those that are suitable to it.

​​For instance, to dispatch events to Firebase Analytics service, we can create an EventDispatcher implementation like below. Dispatcher checks for if the event is a Firebase event, then it returns the result by the isSatisfied method. After that, it maps the event to the data suitable for Firebase Analytics.


```kotlin 
class FirebaseDispatcher : EventDispatcher {

    private val firebase: FirebaseAnalytics = Firebase.analytics

    private val mapper by lazy { FirebaseEventMapper() }

    override fun logEvent(event: Event) {
        val firebaseEvent = event as FirebaseEvent
        val bundle = mapper.map(event)
        firebase.logEvent(firebaseEvent.name, bundle)
    }

    override fun isSatisfied(event: Event): Boolean {
        return event is FirebaseEvent
    }
}
````