При использовании Lombok наш исходный код **не будет** валидным кодом Java. Поэтому потребуется установить плагин для IDE ([тык](https://plugins.jetbrains.com/plugin/6317-lombok)).


# Основные аннотации
* Блоки кода всегда должны быть обрамлены в *фигурные скобки* `{ ... }`
@Data — просто удобная аннотация, включает следующее: @ToString @EqualsAndHashCode @Getter @Setter @RequiredArgsConstructor