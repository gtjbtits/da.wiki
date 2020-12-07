# Git flow
Используем [GitHub flow](https://guides.github.com/introduction/flow/)

# Оформление коммита (GitHub Issue)
* Сообщение должно быть на **русском языке**
* Сообщение должно содержать в начале номер задачи и краткое описание изменений. Желательно, чтобы это были причины изменений, а не сухое перечисление что изменилось, потому что это git и так фиксирует: `#28 Добавил новую библиотеку обработки JSON, потому что Jackson не вывозит такой кейс... (описание кейса)`

# Оформление PR
* Перед тем, как оформить PR всегда:
  * Проверяем код статическим анализатором [SonarLint](https://plugins.jetbrains.com/plugin/7973-sonarlint)
  * Выполняем [оптимизацию импортов в Idea](https://github.com/gtjbtits/da/wiki/Idea-Settings#%D0%9A%D0%B0%D0%BA-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B8%D1%82%D1%8C-optimize-imports-%D1%82%D0%B0%D0%BA-%D1%87%D1%82%D0%BE%D0%B1%D1%8B-%D0%BD%D0%B5-%D0%B1%D1%8B%D0%BB%D0%BE-). <details><summary>Как настроить, чтобы выполнялась автоматически при коммите?</summary> ![Idea Optimize imports](https://github.com/gtjbtits/da/raw/master/static/idea_optimize_imports.png)</details> 
* Рекомендуемый объем PR: <1000 строк кода && <20 файлов 
* Указываем номер задачи и ее полное название
* Не готовые к слиянию PR помечаем меткой **[WIP]** вначале имени <details><summary>Пример</summary>![Пример правильного оформления PR](https://github.com/gtjbtits/da/raw/master/static/pr_example.jpg)</details>

# Именование веточек
* _Google-таблица (Legacy)_ `T-0001` или `T-0001-main-page`
* _GitHub Issue_ `issues/110` или  `issues/110-fixing-maven-dependencies`
* _Jira_ Имя ветки = код задачи: `PLVAS-175`