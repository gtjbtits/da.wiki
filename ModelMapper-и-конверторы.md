# Общее
1. Для маппинга Entiry<->Dto используем **мапперы** (modelMapper). 
2. Для конвертации нескольких Entity/Dto в одну Dto/Entity используем **конверторы**.

## Работа с мапперами

Каждый новый маппер:
1. Наследуется от `ru.vtb.marketplace.common.converter.pckg.AbstractMapper`
2. Маппинг полей настраивается в
 ```Java
@PostConstruct
  public void setupMapper() {
    mapper.createTypeMap(Subscription.class, SubscriptionInfoDto.class)
        .addMapping(Subscription::getId, SubscriptionInfoDto::setId)
        .addMapping(Subscription::getSubscriptionStatus, SubscriptionInfoDto::setStatus)
```

Для сложных полей реализуются методы
```Java
  @Override
  public void mapSpecificFields(SubscriptionInfoDto source, Subscription destination) {
  }

  @Override
  public void mapSpecificFields(Subscription source, SubscriptionInfoDto destination) {
  }
```
 

Дальше продолжит Павел Сергеевич :)
