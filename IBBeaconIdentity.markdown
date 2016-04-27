# Идентификатор маяка. (IBBeaconIdentity)

Интерфейс используется для идентификации маяков и регионов.

Для маяков все поля обязательны, кроме строки-идентификатора.

Для регионов обязательны только строка-идентификатор и Proximity UUID.

## Свойства.

1. [Строка-идентификатор.](#1)
2. [Proximity UUID.](#2-proximity-uuid)
3. [Major.](#3-major)
4. [Minor.](#4-minor)

### 1. Строка-идентификатор.

#### Описание
Уникальный идентификатор маяка или региона.

#### Значение
Уникальная строка.

#### Интерфейс iOS

```objc
 @property NSString* identifier;
```

#### Интерфейс Android

```java
 String getIdentifier();
 void setIdentifier (String identifier);
```

### 2. Proximity UUID.

#### Описание
Proximity UUID стандарта iBeacon.

#### Значение
Системный объект типа UUID.

#### Интерфейс iOS

```objc
 @property NSUUID* proximityUUID;
```

#### Интерфейс Android

```java
 UUID getProximityUUID();
 void setProximityUUID(UUID proximityUUID);
```

### 3. Major.

#### Описание
Major стандарта iBeacon.

#### Значение
Число 0-65535.

#### Интерфейс iOS

```objc
 @property NSNumber* major;
```

#### Интерфейс Android

```java
 Integer getMajor();
 void setMajor(Integer major);
```

### 4. Minor.

#### Описание
Minor стандарта iBeacon.

#### Значение
Число 0-65535.

#### Интерфейс iOS

```objc
 @property NSNumber* minor;
```

#### Интерфейс Android

```java
 Integer get Minor();
 void set Minor(Integer minor);
```

---
[Назад](home)