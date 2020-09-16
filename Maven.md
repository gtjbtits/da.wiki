# Зависимости
* Официальные `spring-boot-starter-*` лучше ручного подключения зависимостей
* Все версии должны быть в одном месте. Не указываем версию зависимости. Используем определенные в `dependencyManagement` родительского maven-проекта `spring-boot-starter-parent`. Если версии для подключаемой зависимости нет, то добавляем ее в `dependencyManagement` модуля `marketplace-dependencies` [Что такое dependencyManagement в maven?](http://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html#Dependency_Management)
* Зависимость должна иметь правильный `scope`