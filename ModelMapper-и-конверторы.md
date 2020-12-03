# Общее
1. Для маппинга Entiry<->Dto используем **мапперы** (modelMapper). 
```Java
@Component
public class SubscriptionSubscriptionInfoDtoMapper extends AbstractMapper<Subscription, SubscriptionInfoDto> {


  private final ModelMapper mapper;

  public SubscriptionSubscriptionInfoDtoMapper(ModelMapper mapper) {
    super(Subscription.class, SubscriptionInfoDto.class, mapper);
    this.mapper = mapper;
  }

  @PostConstruct
  public void setupMapper() {
    mapper.createTypeMap(Subscription.class, SubscriptionInfoDto.class)
        .addMapping(Subscription::getId, SubscriptionInfoDto::setId)
        .addMapping(Subscription::getSubscriptionStatus, SubscriptionInfoDto::setStatus)
        .addMapping(src -> src.getService().getId(), SubscriptionInfoDto::setServiceId)
        .addMapping(src -> src.getService().getServiceType(), SubscriptionInfoDto::setServiceType)
        .addMapping(src -> src.getService().getServiceStatus(), SubscriptionInfoDto::setServiceStatus)
        .addMapping(src -> src.getService().getShowcaseName(), SubscriptionInfoDto::setServiceName)
        .addMapping(src -> src.getTariff().getId(), SubscriptionInfoDto::setTariffId)
        .addMapping(Subscription::getEndDate, SubscriptionInfoDto::setEndDate)
        .addMapping(Subscription::getPrice, SubscriptionInfoDto::setPrice)
        .setPostConverter(toDtoConverter());

    mapper.createTypeMap(SubscriptionInfoDto.class, Subscription.class).setPostConverter(toEntityConverter());
  }


  @Override
  public void mapSpecificFields(SubscriptionInfoDto source, Subscription destination) {
//        destination.setId(subscriptionRepository.getByName(source.getName()).getId());
  }

  @Override
  public void mapSpecificFields(Subscription source, SubscriptionInfoDto destination) {

  }

}
```
2. Для конвертации нескольких Entity/Dto в одну Dto/Entity используем **конверторы**.
```Java
@Component
public class RegisterResponseConverter {

  public RegisterResponse convert(@NonNull final User user,
                                  @NonNull final Company company) {
    return RegisterResponse.builder()
        .phone(user.getPhone())
        .email(user.getEmail())
        .shortName(company.getShortName())
        .inn(company.getInn())
        .kpp(company.getKpp())
        .ogrn(company.getOgrn())
        .address(company.getLegalAddress())
        .mdmId(company.getMdmId())
        .build();
  }
}
```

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
Маппинг специфических полей в 
``` @Override
  public void mapSpecificFields(SubscriptionInfoDto source, Subscription destination) {
//        destination.setId(subscriptionRepository.getByName(source.getName()).getId());
  }

  @Override
  public void mapSpecificFields(Subscription source, SubscriptionInfoDto destination) {

  }
```
 