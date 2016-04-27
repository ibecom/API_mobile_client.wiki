# iBecom API

---
**ВНИМАНИЕ!!! Версия Lite более не поддерживается.***
---

## Техническая спецификация

### Архитектура решения

![API2 Architecture - New Page](https://raw.githubusercontent.com/ibecom/API_mobile_client/master/images/API2_Architecture_-_New_Page.png))

iBecom API построено по принципу Источник-Потребитель. При инициализации API создается 3 основных источника событий - Ranging Manager, Location Manager и Zone Manager. Источник Zone Manager также содержит набор объектов типа Зона (Zone), который в свою очередь также может служить источником.

Клиентское ПО для использования функциональности iBecom API должно реализовывать один или несколько интерфейсов(протоколов) и подписываться на обновления источника событий при необходимости получения событий источника и отписываться от них при завершении работы. При осуществлении подписки и отписки клиентов-потребителей источник данных автоматически определяет необходимость запуска и остановки необходимых сервисов сканирования, зонирования, определения местоположения итп.

iBecom API выпускается в двух редакциях:

* Стандартная редакция - доступны все возможности iBecom API
* Lite редакция - доступна только низкоуровневая работа с маяками через [менеджер маяков и регионов.](IBRangingManager)


### Основные сущности iBecom API

1. [Корневая сущность. (IBApi)](IBApi)
2. [Менеджер зон. (IBZoneManager)](IBZoneManager) (недоступно в редакции Lite)
 1. [Потребитель единичной зоны. (SingleZoneMonitoringConsumer)](SingleZoneMonitoringConsumer)
 2. [Потребитель мульти-зоны. (MultiZoneMonitoringConsumer)](MultiZoneMonitoringConsumer)
 3. [Правила сортировки. (IBZoneSortRule)](IBZoneSortRule)
3. [Зона. (IBZone)](IBZone) (недоступно в редакции Lite)
 1. [Потребитель статуса зоны. (IBZoneStateConsumer)](IBZoneStateConsumer)
 2. [Статус зоны. (IBZoneState)](IBZoneState)
4. [Менеджер местоположения. (IBLocationManager)](IBLocationManager) (недоступно в редакции Lite)
 1. [Потребитель местоположения. (IBLocationMonitoringConsumer)](IBLocationMonitoringConsumer)
 2. [Точка. (IBPoint)](IBPoint)
 3. [Местоположение. (IBLocation)](IBLocation)
 4. [Местоположение во времени. (IBTimedLocation)](IBTimedLocation)
5. [Менеджер маяков и регионов. (IBRangingManager)](IBRangingManager)
 1. [Потребитель маяков и регионов. (IBRangingConsumer)](IBRangingConsumer)
 2. [Идентификатор маяка. (IBBeaconIdentity)](IBBeaconIdentity)
 3. [Маяк. (IBBeacon)](IBBeacon)
6. [Структура ошибки. (IBError)](IBError)

## Требования

### Версия для iOS

- iOS SDK 8.1 или более новый
- iOS 7.1 или более новый
- Apple iPhone 4s или более новый, либо Apple iPad 3 (3rd generation iPad, The New iPad, iPad with Retina Display)  или более новый, либо iPod Touch 5th Generation или более новый
- Подключенный Core Location Framework в клиентском приложении
- Флаг линкера "-ObjC" должен быть выставлен при сборке клиентского приложения (не требуется начиная с версии 0.1.1)
- Для работы под iOS8 или более поздней следующие строки должны быть добавлены в Info.plist (строки могут быть заменены на пользовательские):

```
	<key>NSLocationAlwaysUsageDescription</key>
	<string>This program requires background permission to monitor regions.</string>
	<key>NSLocationWhenInUseUsageDescription</key>
	<string>This program requires foreground permission to scan beacons.</string>
``` 

- В случае если клиентскому приложению необходимо получать события от API в фоновом режиме должен быть выставлен Capability Background Modes -> Location Updates. 

### Версия для Android

- Android API level 18 или более новый
- Android OS 4.3 или более новый
- JDK7 или более новый
- Поддержка стандартов Bluetooth 4.0 и Bluetooth Low Energy в устройстве
- Клиентское приложение должно иметь следующие права доступа прописанные в файле AndroidManifest.xml: 

```
    <uses-permission android:name="android.permission.BLUETOOTH"/>
    <uses-permission android:name="android.permission.BLUETOOTH_ADMIN"/>
    <uses-permission android:name="android.permission.WAKE_LOCK" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```

- Клиентское приложение должно запрашивать функциональность bluetooth_le в файле AndroidManifest.xml:

```
    <uses-feature android:name="android.hardware.bluetooth_le" android:required="true"/>
```
