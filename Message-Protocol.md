# Message Protocol

Mentioned classes
* [Message Buffers](#mBuffer)
* [Floor Messages](#fMessage)
* [Elevator Messages](#eMessage)
* [Signal](#Signal)

## <a name="mBuffer"></a> Message Buffers

Different subsystems will have unique classes of message passed between each other. Messages are records which are created with their respective factories. This is done so that each message will automatically be associated with a UUID while the message themselves are still records.

Messages are passed between systems using two global shared MessageBuffers, one inbound buffer and one outbound buffer, from the perspective of the `Scheduler`.

Message buffers are created as follows:

```kotlin
MessageBuffer buf = MessageBuffer(int size);
```


## <a name="fMessage"></a> Floor Message

Floor messages are created as follows:

```kotlin
FloorMessageFactory<T> factory = new FloorMessageFactory<T>();
FloorMessage<T> floorMessage = factory.createFloorMessage(String floorID, Map<String, T> data, Signal signal);
```

The `data` parameter of the create method must have its generic type `T` be a `String` and at least contain to the following structure:

```kotlin
// Generic:
"Time": "{hh}:{mm}:{ss}.{mmm}", "ServiceFloor": "{number}", "RequestDirection": {"up"/"down"}, "Floor": "{number}"

// Implementation:
"Time": "14:05:15.0", "ServiceFloor": "2", "RequestDirection": "up", "Floor": "4"
```

Floor Messages are used when:
* `FloorSystem` sends messages to `Scheduler`
* _tbd_

##  <a name="eMessage"></a> Elevator Message

Elevator messages are created as follows:

```kotlin
ElevatorMessageFactory<T> factory = new ElevatorMessageFactory<T>();
ElevatorMessage<T> elevatorMessage = factory.createElevatorMessage(String elevatorID, Map<String, T> data, Signal signal);
```

The `data` parameter of the create method must have its generic type `T` be `FloorMessage` and at least contain the following structure:
```kotlin
"Servicing": FloorMessage
```

Elevator Messages are used when:
* `Elevator` sends messages to `Scheduler`
* `Scheduler` sends messages to `Elevator`
* `Scheduler` sends messages to `FloorSystem`

## <a name="fSignal"></a> Signal
Signal is an enum which contains the fields `WORK_REQ`, `EMERG`, `IDLE`, `WORKING`, `DONE`. This enum is used as a field inside a FloorMessage which is to be interpreted by the receiver of this message.
```kotlin
public enum Signal {
    WORK_REQ, EMERG, IDLE, WORKING, DONE
}
```

