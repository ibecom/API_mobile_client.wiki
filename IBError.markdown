# Структура ошибки (IBError)

|Тип ошибки|Описание|
|----------|--------|
|IBErrorGeneralProblem|Общая ошибка|
|IBErrorUpperLevelNestedProblem|Ошибка, вызванная проблемой ПО более низкого уровня|
|IBErrorAPIAlreadyInitialized|Попытка повторной инициализации API|
|IBErrorAPIInitializationProblem|Ошибка инициализации API|
|IBErrorZoneMonitoringProblem|Ошибка мониторинга зон|
|IBErrorLocationCalculatorCreationProblem|Ошибка при создании объекта, используемого для определения местоположения|
|IBErrorDataPreparationProblem|Ошибка обработки входных данных|
|IBErrorLocationDeterminationProblem|Ошибка определения местоположения|
|IBErrorUnsupportedConfiguration|Запрошена неподдерживаемая конфигурация|


## Интерфейс

1. [Получение типа ошибки.](#1)
2. [Получение детальной информации.](#2)
3. [Получение текстового описания ошибки.](#3)

### 1. Получение типа ошибки.

#### Описание
Получение типа ошибки в виде объекта-перечисления.

#### Параметры
Отсутствуют.

#### Возвращаемое значение
Тип ошибки.

#### Интерфейс iOS

```objc
 @property (readonly) IBErrorType type;
```

#### Интерфейс Android

```java
 public IBError.Error getError();
```

### 2. Получение детальной информации.

#### Описание
Получение строки с детальной информацией об ошибке. (Присутствует не для всех ошибок).

#### Параметры
Отсутствуют.

#### Возвращаемое значение
Строка с детальной информацией об ошибке.


#### Интерфейс iOS

```objc
 @property (readonly) NSString* details;
```

#### Интерфейс Android

```java
 public String getDetails();
```

### 3. Получение текстового описания ошибки.

#### Описание
 Получение человекочитаемого описания ошибки. (Требует настройки клиентского ПО)

#### Параметры
context - контекст приложения (только Android).

#### Возвращаемое значение
Строка с описанием ошибки.

#### Интерфейс iOS

```objc
 @property (readonly) NSString* description;
```

#### Интерфейс Android

```java
 public String getDescription(Context context);
```

---
[Назад](home)