При использовании Lombok наш исходный код **не будет** валидным кодом Java. Поэтому потребуется установить плагин для IDE ([тык](https://plugins.jetbrains.com/plugin/6317-lombok)).


# Основные аннотации
* `@Data` — аккумулирует в себе следующее: @ToString @EqualsAndHashCode @Getter @Setter @RequiredArgsConstructor
  * Использование: когда нам нужны все её элементы и мы уверены что @ToString не вызовет StackOverflowException или ненужных инициализаций Lazy элементов.