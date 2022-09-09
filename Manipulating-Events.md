In some cases event data may require some interceptions or debug logging. In this case, clients can register custom Event Modifier implementations to the SDK. We can say that they work as a middleware between app and Event Dispatcher.

<br><img src="https://user-images.githubusercontent.com/9117082/189353627-58ab64b3-be88-4e2a-b82d-7e3ad7b3e785.png" alt="Event Modifiers" width="50%"/><br><br>

All of the events sent by application are being delivered to the all event modifiers. So, the decision of which events will be processed in any event modifier is made in each event modifier itself. All of the decisions and modifications are made in modify method implementation specified in the EventModifier interface. Simply, the modify method accepts an event instance and returns a new modified instance.

```kotlin
interface EventModifier {

    fun modify(event: Event): Event
}
```
