# Task 3 -- Smart Home System

You are supposed to implement the following UML diagram in the next sections. Setters and getters are intentionally omitted, you also **SHOULD** implement them.

**Compared to Task 2, this task adds:**
- An abstract method `getStatus()` that each subclass implements differently
- A class that implements **two** interfaces simultaneously
- Three concrete classes instead of two
- Five custom exceptions


```mermaid
classDiagram
    class PowerMode {
        <<enumeration>>
        BATTERY
        WIRED
        HYBRID
    }

    class Room {
        <<enumeration>>
        KITCHEN
        LIVING_ROOM
        BEDROOM
        GARAGE
        -String description
        -Room(String)
    }

    class Device {
        <<abstract>>
        +int MIN_POWER
        +int MAX_POWER
        -PowerMode powerMode
        -Room room
        -String name
        -int powerLevel
        -boolean isOnline
        #Device(PowerMode, Room, String, int)
        +turnOn() void
        +turnOff() void
        +getStatus() String*
    }

    class Controllable {
        <<interface>>
        +adjustSetting(String, int) void
        +resetToDefault() void
    }

    class Schedulable {
        <<interface>>
        +setTimer(int) void
        +cancelTimer() void
    }

    class Thermostat {
        -double targetTemp
        -double currentTemp
        +Thermostat(PowerMode, Room, String, int, double)
    }

    class SmartLight {
        -int brightness
        -int maxBrightness
        -int timerMinutes
        +SmartLight(PowerMode, Room, String, int, int)
    }

    class SecurityCamera {
        -double storageCapacity
        -double usedStorage
        -int timerMinutes
        +SecurityCamera(PowerMode, Room, String, int, double)
        +record(double) void
        +clearStorage() void
    }

    class DeviceStateException {
        +getMessage() String
    }

    class PowerOutOfRangeException {
        +getMessage() String
    }

    class SettingOutOfRangeException {
        +getMessage() String
    }

    class StorageFullException {
        +getMessage() String
    }

    class TimerConflictException {
        +getMessage() String
    }

    Device --> PowerMode
    Device --> Room
    Device <|-- Thermostat
    Device <|-- SmartLight
    Device <|-- SecurityCamera
    Controllable <|.. Thermostat
    Controllable <|.. SmartLight
    Schedulable <|.. SmartLight
    Schedulable <|.. SecurityCamera
    Device ..> DeviceStateException
    Device ..> PowerOutOfRangeException
    Thermostat ..> SettingOutOfRangeException
    SmartLight ..> SettingOutOfRangeException
    SecurityCamera ..> StorageFullException
    SmartLight ..> TimerConflictException
    SecurityCamera ..> TimerConflictException

```
## UML Diagram

```
+-------------------------------+                         +-----------------+
|          <<enum>>             |                         |    <<enum>>     |
|            Room               |                         |   PowerMode     |
|-------------------------------|                         |-----------------|
| + KITCHEN("Where meals        |                         | BATTERY         |
|           are made")          |                         | WIRED           |
| + LIVING_ROOM("Heart of      |                         | HYBRID          |
|               the home")     |                         +-----------------+
| + BEDROOM("Rest zone")       |
| + GARAGE("Workshop and       |
|           storage")           |
|-------------------------------|
| - description: String         |
| - Room(String)                |
+-------------------------------+


+-------------------------+   +-----------------------------+
| DeviceOffline-          |   | PowerOutOfRange-            |
| Exception               |   | Exception                   |
|-------------------------|   |-----------------------------|
| + getMessage(): String  |   | + getMessage(): String      |
+-------------------------+   +-----------------------------+
            ^                             ^
            |  throws                     |  throws
            +-------------+  +-----------+
                          |  |
         +------------------------------------------+
         |        <<abstract>>  Device               |
         |--------------------------------------------|
         | + MIN_POWER: int                           |
         | + MAX_POWER: int                           |
         | - powerMode: PowerMode                     |
         | - room: Room                               |
         | - name: String                             |
         | - powerLevel: int                          |
         | - isOnline: boolean                        |
         |--------------------------------------------|
         | # Device(PowerMode, Room, String, int)     |
         | + turnOn(): void                           |
         | + turnOff(): void                          |
         | + {abstract} getStatus(): String           |
         +--------------------------------------------+
                  ^              ^              ^
       extends   |              |              |   extends
        +--------+    extends   |              +----------+
        |                       |                         |
+-------+-------------------+   |   +---------------------+---------+
|   <<interface>>           |   |   |      <<interface>>             |
|   Controllable            |   |   |      Schedulable               |
|---------------------------|   |   |--------------------------------|
| + adjustSetting(String,   |   |   | + setTimer(int): void          |
|       int): void          |   |   | + cancelTimer(): void          |
| + resetToDefault(): void  |   |   +--------------------------------+
+---------------------------+   |          ^            ^
        ^                      |          |            |
        | implements           |     implements   implements
        |                      |          |            |
+-------+-------------------+  |  +-------+-------------------------+
|      Thermostat           |  |  |       SecurityCamera            |
|---------------------------|  |  |---------------------------------|
| - targetTemp: double      |  |  | - storageCapacity: double       |
| - currentTemp: double     |  |  | - usedStorage: double           |
|---------------------------|  |  | - timerMinutes: int             |
| + Thermostat(PowerMode,   |  |  |---------------------------------|
|   Room, String, int,      |  |  | + SecurityCamera(PowerMode,     |
|   double)                 |  |  |   Room, String, int, double)    |
+---------------------------+  |  +---------------------------------+
                               |               |
                               |               | throws
        implements             |               v
  Controllable & Schedulable   |  +----------------------+  +---------------------+
                               |  | StorageFull-         |  | TimerConflict-      |
+------------------------------+  | Exception            |  | Exception           |
|       SmartLight             |  |----------------------|  |---------------------|
|------------------------------|  | + getMessage():      |  | + getMessage():     |
| - brightness: int            |  |   String             |  |   String            |
| - maxBrightness: int         |  +----------------------+  +---------------------+
| - timerMinutes: int          |
|------------------------------|
| + SmartLight(PowerMode, Room,|
|   String, int, int)          |
+------------------------------+
        |
        | throws
        v
+------------------------+
| SettingOutOfRange-     |
| Exception              |
|------------------------|
| + getMessage(): String |
+------------------------+
```

---

## Part A. Exceptions

Complete implementation of exceptions with suitable messages according to the UML diagram.

```java
public class DeviceOfflineException ________________ {
    @Override
    ______________ getMessage() {
        __________________________________________
    }
}
```

```java
public class PowerOutOfRangeException ________________ {
    @Override
    ______________ getMessage() {
        __________________________________________
    }
}
```

```java
public class SettingOutOfRangeException ________________ {
    @Override
    ______________ getMessage() {
        __________________________________________
    }
}
```

```java
public class StorageFullException ________________ {
    @Override
    ______________ getMessage() {
        __________________________________________
    }
}
```

```java
public class TimerConflictException ________________ {
    @Override
    ______________ getMessage() {
        __________________________________________
    }
}
```

---

## Part B. Interfaces

Provide an implementation of interfaces according to the UML diagram.

```java
public interface Controllable {
    // ...
}
```

```java
public interface Schedulable {
    // ...
}
```

---

## Part C. Enums

Complete implementation of enums according to the UML diagram.

```java
public enum Room {
    KITCHEN("Where meals are made"),
    LIVING_ROOM("Heart of the home"),
    BEDROOM("Rest zone"),
    GARAGE("Workshop and storage")

    // ...
}
```

```java
public enum PowerMode {
    // ...
}
```

---

## Part D. Abstract Class

Provide an implementation for an abstract class `Device` according to the UML diagram.

Note: `getStatus()` is **abstract** -- each subclass must provide its own implementation returning a meaningful status string.

```java
________________ class Device {
    // ...
}
```

---

## Part E. Classes

Complete implementation for a class `Thermostat` according to the UML diagram.

```java
// Adjusting settings and resetting as well as turning
// device on or off should provide text messages.
// getStatus() should return current and target temperature info.
public class Thermostat {
    private final double targetTemp;

    // ...
}
```

Complete implementation for a class `SmartLight` according to the UML diagram.

**Note:** `SmartLight` implements **both** `Controllable` and `Schedulable`.

```java
// Adjusting brightness, setting timers, and turning
// device on or off should provide text messages.
// getStatus() should return brightness info.
public class SmartLight {
    private final int maxBrightness;

    // ...
}
```

Complete implementation for a class `SecurityCamera` according to the UML diagram.

```java
// Setting timers, recording, and turning
// device on or off should provide text messages.
// getStatus() should return storage usage info.
public class SecurityCamera {
    private final double storageCapacity;

    // ...
}
```

---

## Part F. Runtime

Complete the implementation of `Main` and provide the expected output of the program.

```java
public class Main {
    public static void main(String[] args) {
        List<Device> devices = new ArrayList<>();
        Thermostat thermostat;
        SmartLight light;
        SecurityCamera camera;
        Controllable controllable;
        Schedulable schedulable;

        /*
         Initialize at least 4 objects (including at least one of each type),
         add them to the list, then for each of them:
         1. turn on
         2. print getStatus()
         3. if Controllable -- adjustSetting, then resetToDefault
         4. if Schedulable -- setTimer, then cancelTimer
         5. turn off
         */
    }
}
```
