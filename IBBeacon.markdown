# Маяк. (IBBeacon)

Интерфейс маяка возвращаемый из Ranging Manager.

## Свойства.

1. [Идентификатор.](#1)
2. [Расстояние.](#2)
3. [Сила сигнала (rssi).](#3-rssi)
4. [Флаг доступности.](#4)

### 1. Идентификатор. (Только чтение)

#### Описание
[Идентификатор маяка](IBBeaconIdentity).

#### Интерфейс iOS
В iOS идентификатор является свойством объекта.

```objc
 @property (readonly) id<IBBeaconIdentity> identity;
```

#### Интерфейс Android
В Android идентификатор наследуется от интерфейса [IBBeaconIdentity](IBBeaconIdentity).

```java
 public interface IBBeacon extends IBBeaconIdentity;
```

### 2. Расстояние. (Только чтение)

#### Описание
Текущее расстояние до маяка.

#### Значение
Расстояние в метрах.

#### Интерфейс iOS

```objc
 @property (readonly) float distance;
```

#### Интерфейс Android

```java
 Float getDistance();
```

### 3. Сила сигнала (rssi). (Только чтение)

#### Описание
Сила сигнала (rssi).

#### Значение
Сила сигнала в дбм (децибеллах мощности).

#### Интерфейс iOS

```objc
 @property (readonly) float rssi;
```

#### Интерфейс Android

```java
 Float getRssi();
```

### 4. Флаг доступности.

#### Описание
Указывает текущую доступность маяка.

#### Возвращаемое значение
* true - маяк доступен
* false - маяк недоступен

#### Интерфейс iOS

```objc
 @property BOOL available;
```

#### Интерфейс Android

```java
 boolean isAvailable();
 void setAvailable(boolean available);
```

---
[Назад](home)