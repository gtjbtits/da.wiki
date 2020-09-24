# Git flow
Используем [GitHub flow](https://guides.github.com/introduction/flow/)

# Оформление PR
* Перед тем, как оформить PR всегда:
  * Проверяем код статическим анализатором [SonarLint](https://plugins.jetbrains.com/plugin/7973-sonarlint)
  * Выполняем оптимизацию импортов в Idea. Она будет выполняться автоматически, если установить галочку при создании коммита ![Idea Optimize imports](https://github.com/gtjbtits/da/raw/master/static/idea_optimize_imports.png) 
* Рекомендуемый объем PR: <1000 строк кода && <20 файлов 
* Указываем номер задачи и ее полное название
* Не готовые к слиянию PR помечаем меткой **[WIP]** вначале имени
![Пример правильного оформления PR](https://github.com/gtjbtits/static/raw/master/pr_example.jpg)