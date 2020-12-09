# Общее
1. Для маппинга Entiry<->Dto используем **мапперы** (modelMapper). 
```Java
@Component
public class TariffTariffDtoMapper extends AbstractMapper<Tariff, TariffDto> {

  private final TariffPriceDtoMapper tariffPriceDtoMapper;
  private final SubscriptionUserSubscriptionCompactDtoMapper subscriptionUserSubscriptionCompactDtoMapper;

  public TariffTariffDtoMapper(ModelMapper mapper,
                               TariffPriceDtoMapper tariffPriceDtoMapper,
                               SubscriptionUserSubscriptionCompactDtoMapper subscriptionUserSubscriptionCompactDtoMapper) {
    super(Tariff.class, TariffDto.class, mapper);
    this.tariffPriceDtoMapper = tariffPriceDtoMapper;
    this.subscriptionUserSubscriptionCompactDtoMapper = subscriptionUserSubscriptionCompactDtoMapper;
  }

  @PostConstruct
  public void setupMapper() {
    getMapper().createTypeMap(Tariff.class, TariffDto.class)
        .addMapping(Tariff::getId, TariffDto::setId)
        .addMapping(Tariff::getSlug, TariffDto::setName)
        .addMapping(Tariff::getAdditionalName, TariffDto::setAdditionalName)
        .addMapping(Tariff::isTrial, TariffDto::setActivationUnavailable)
        .setPostConverter(toSecondConverter());

    getMapper().createTypeMap(TariffDto.class, Tariff.class).setPostConverter(toFirstConverter());
  }

  @Override
  public void mapSpecificFieldsToFirst(TariffDto source, Tariff destination) {
  }

  @Override
  public void mapSpecificFieldsToSecond(Tariff source, TariffDto destination) {
    Optional<Subscription> subOptional = source.getSubscriptionList()
        .stream()
        .findFirst();
    if (subOptional.isPresent()) {
      Subscription sub = subOptional.get();
      destination.setPrice(tariffPriceDtoMapper.toSecond(sub.getTariff()));
      destination.setUserSubscription(subscriptionUserSubscriptionCompactDtoMapper.toSecond(sub));
    }
  }
}
```
  Необходимо придерживаться нейминга мапперов - FirstTypeSecondTypeMapper extends AbstractMapper<FirstType,SecondType>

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
    getMapper().createTypeMap(Tariff.class, TariffDto.class)
        .addMapping(Tariff::getId, TariffDto::setId)
        .addMapping(Tariff::getSlug, TariffDto::setName)
        .addMapping(Tariff::getAdditionalName, TariffDto::setAdditionalName)
        ...  
  }
```
Маппинг специфических полей в методах
```Java
  @Override
  public void mapSpecificFieldsToFirst(TariffDto source, Tariff destination) {
  }

  @Override
  public void mapSpecificFieldsToSecond(Tariff source, TariffDto destination) {
    Optional<Subscription> subOptional = source.getSubscriptionList()
        .stream()
        .findFirst();
    if (subOptional.isPresent()) {
      Subscription sub = subOptional.get();
      destination.setPrice(tariffPriceDtoMapper.toSecond(sub.getTariff()));
      destination.setUserSubscription(subscriptionUserSubscriptionCompactDtoMapper.toSecond(sub));
    }
  }
```
 