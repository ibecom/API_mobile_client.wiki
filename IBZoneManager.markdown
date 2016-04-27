# Менеджер зон (IBZoneManager)

Менеджер зон является источником событий для процесса мониторинга зон (зонирования). Зона может быть как обычной, так и координатной.

Объект не доступен в Lite-редакции API.

## Методы и свойства.

1. [Получение всех сконфигурированных зон.](#1)
2. [Получение зоны по ее идентификатору.](#2)
3. [Подписать потребителя.](#3)
4. [Отписать потребителя.](#4)
5. [Получение текущей зоны потребителя.](#5)
6. [Получение всех зон в которых находится потребитель.](#6)

### 1. Получение всех сконфигурированных зон.

#### Описание
Получения всех зон, сконфигурированных в системе. 

#### Параметры
Отсутствуют.

#### Возвращаемое значение
Список (массив), содержащий объекты, реализующие интерфейс ["зона" (IBZone)](IBZone).

#### Интерфейс iOS

```objc
 @property (readonly, nonatomic) NSArray* allZones;
```

#### Интерфейс Android

```java
 List<IBZone> getAllZones();
```

### 2. Получение зоны по ее идентификатору.

#### Описание
Получить объект зоны по ее строковому идентификатору.

#### Параметры
identifier - строка, идентифицирующая зону.

#### Возвращаемое значение
Объект, реализующий интерфейс ["зона" (IBZone)](IBZone) или нулевой указатель в случае, если зона с таким идентификатором не найдена.

#### Интерфейс iOS

```objc
 - (id<IBZone>) getZoneByIdentifier:(NSString*)identifier;
```

#### Интерфейс Android

```java
 IBZone getZone(String identifier);
```

### 3. Подписать потребителя.

#### Описание
Подписать потребителя на получение обновлений процесса мониторинга зон (зонирования).

#### Параметры
consumer - объект потребителя, реализующий 1 из двух видов потребителя (или оба сразу):
* [Потребитель единичной зоны. (SingleZoneMonitoringConsumer)](SingleZoneMonitoringConsumer)
* [Потребитель мульти-зоны. (MultiZoneMonitoringConsumer)](MultiZoneMonitoringConsumer)

*Примечание:* в iOS-версии API потребитель единичной и мульти-зоны представлены единым интерфейсом IBZoneMonitoringConsumer, предоставляющим методы обоих потребителей в виде опциональных (@optional).

#### Возвращаемое значение
Отсутствует.

#### Интерфейс iOS

```objc
 - (void) subscribeConsumer:(id<IBZoneMonitoringConsumer>) consumer;
```

#### Интерфейс Android

```java
 void subscribeConsumer(IBZoneManager.Consumer consumer);
```

**Внимание:** при использовании Android не стоит реализовывать абстрактный интерфейс IBZoneManager.Consumer, вместо него следует реализовывать один из двух реальных интерфейсов (или оба сразу): IBZoneManager.SingleZoneMonitoringConsumer, IBZoneManager.MultiZoneMonitoringConsumer

### 4. Отписать потребителя.

#### Описание
Отписать потребителя от получения обновлений процесса мониторинга зон (зонирования).

#### Параметры
consumer - объект потребителя, реализующий 1 из двух видов потребителя (или оба сразу):
* [Потребитель единичной зоны. (SingleZoneMonitoringConsumer)](SingleZoneMonitoringConsumer)
* [Потребитель мульти-зоны. (MultiZoneMonitoringConsumer)](MultiZoneMonitoringConsumer)

#### Возвращаемое значение
Отсутствует.

#### Интерфейс iOS

```objc
 - (void) unsubscribeConsumer:(id<IBZoneMonitoringConsumer>) consumer;
```

#### Интерфейс Android

```java
 void unsubscribeConsumer(IBZoneManager.Consumer consumer);
```

### 5. Получение текущей зоны потребителя.

#### Описание
Получить зону в которой находится потребитель в текущий момент времени.

#### Параметры
consumer - объект потребителя, реализующий 1 из двух видов потребителя (или оба сразу):
* [Потребитель единичной зоны. (SingleZoneMonitoringConsumer)](SingleZoneMonitoringConsumer)
* [Потребитель мульти-зоны. (MultiZoneMonitoringConsumer)](MultiZoneMonitoringConsumer)

#### Возвращаемое значение
Объект, реализующий интерфейс ["зона" (IBZone)](IBZone) или нулевой указатель в случае, если потребитель не находится ни в одной из зон.

#### Интерфейс iOS

```objc
 - (id<IBZone>) currentZoneForConsumer:(id<IBZoneMonitoringConsumer>) consumer;
```

#### Интерфейс Android

```java
 IBZone getCurrentZone(IBZoneManager.Consumer consumer);
```

### 6. Получение всех зон в которых находится потребитель.

#### Описание
Получить все зоны в которых находится потребитель в текущий момент времени.

#### Параметры
consumer - объект потребителя, реализующий 1 из двух видов потребителя (или оба сразу):
* [Потребитель единичной зоны. (SingleZoneMonitoringConsumer)](SingleZoneMonitoringConsumer)
* [Потребитель мульти-зоны. (MultiZoneMonitoringConsumer)](MultiZoneMonitoringConsumer)

#### Возвращаемое значение
Список (массив) объектов, реализующих интерфейс ["зона" (IBZone)](IBZone) или пустой список (массив) в случае, если потребитель не находится ни в одной из зон.

#### Интерфейс iOS

```objc
 - (NSArray*) currentZonesForConsumer:(id<IBZoneMonitoringConsumer>) consumer;
```

#### Интерфейс Android

```java
 List<IBZone> getCurrentZones(IBZoneManager.Consumer consumer);
```

---
[Назад](home)