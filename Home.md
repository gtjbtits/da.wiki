# Предисловие
На данной странице перечислены и расписаны категории, которые еще не стали достаточно большими, чтобы получить собственную страницу - общие принципы. Большие разделы доступны справа в меню навигации

# Перед тем как коммитить изменения и оформлять PR
1. Настроить [проверку CodeStyle в Idea](https://github.com/gtjbtits/da/wiki/Idea-Settings#%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-codestyle-%D0%B2-idea)
2. Проверить [чек-лист PR](https://github.com/gtjbtits/da/wiki/Git#%D0%9E%D1%84%D0%BE%D1%80%D0%BC%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-pr)


# Общие положения
* Комментарии в коде:
  * Комментарии в коде - всегда на **русском языке**
  * JavaDoc. Помним, что если покрыли JavaDoc'ом интерфейс, реализации автоматически подтянет их
  * Однострочные комментарии сложных элементов логики при необходимости
  * *Не используем TODO в коде*. Если нужно что-то поправить в будущем - заводим задачу<details><summary>Почему?</summary>![Подборка TODO](https://github.com/gtjbtits/da/raw/master/static/todo_example.png)</details>
  * *Не комментируем блоки кода*. Если нужно удалить код, то удаляем его. В противном случае - заводим задачу, если какой-то код может пригодиться на будущее
* Сообщения в `Exception` - всегда на английском языке, чтобы текст был читабельным при любой локале на сервере
* Не использоваться this когда это не требуется
* Не ловить `Exception`, а ловить конкретных наследников

## Именование тестов
- **ClassName***Test* - имя тестового класса, содержащего **unit-тесты**
  - `ClassName` - имя тестируемого класса из src
- **ClassName***IntegrationTest* - имя тестового класса, додержащего **интеграционные тесты**
- **MethodName_ExpectedBehavior_StateUnder***Test* - имя тестового метода
  - `MethodName` - имя тестируемого метода в классе
  - `ExpectedBehavior` - ожидаемое поведение теста: *False*, *ThrowsException**, *DoesNotThrowsException*, ...
  - `StateUnder` - входное условие теста: *IfUserIdIsNull*, *IfAddressIsEmpty*, ...
  - Примеры:
    - isAdult_False_AgeLessThan18
    - withdrawMoney_ThrowsException_IfAccountIsInvalid
    - admitStudent_FailToAdmit_IfMandatoryFieldsAreMissing


### Формула имени тестового метода
Формула: `MethodName_ExpectedBehavior_StateUnderTest`, где
- `MethodName
* prepareReport_Must_generate_correct_report - позитивный кейс
* prepareReport_Must_throw_exception_when_userId_is_null

## Константы
Константы которые могут изменяться в  Runtime посредством рестов храним в БД.

Если есть хотя бы 10% вероятность, что константы могут меняться в процессе работы
или при установке приложения, то храним их в properties


Константы - всегда `static final`. Именуем их _капсом_:
```
private static final int MAX_SIZE_FILE;
private static final long FILE_CAPACITY;
```
Поля принадлежащие экземпляру не являются константами:
```
private final int maxSizeFile;
private final long fileCapacity;
```

## Java-doc
```
 /**
   * Поиск тарифа.
   *
   * @param id идентификатор тарифа
   * @return {@link Rate}
   */
  @NonNull
  public Rate findRate(final long id) {...}
```
Java-doc пишем на русском, перед всеми публичными методами. В случае возвращаемого значения - стандартного типа Java( Boolean, Long... а так же  List<String> например), лучше написать смысловое значение возвращаемого значения( например если возвращаем булеву-переменную то `@return разрешение редактирования` будет лучше чем `@return {@link Boolean}`)

# Оформление ченджсетов Flyway

Формат названий файлов

V1.0.0_20200609043516__FIO_Init

V1.0.0_20200709043516__FIO_OldPR

V1.0.0_20201009110010__FIO_Feedback

V1.0.0_20201009110153__FIO_News

V1.1.0_20201107110153__FIO_Fix

V1.1.0_20201109110153__FIO_Fix

Версии завязаны на 2-х недельные спринты.