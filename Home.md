Welcome to the tb wiki!

Тест предназначен для локального запуска(не через Selenium Grid). Выполняется в браузере Chrome(используется последняя версия ChromeDriver), необходим установленный браузер Chrome,установленный по пути по по-умолчанию.
Запускать с помощью Maven - mvn clean test.
Отчёт формируется в Allure2 (https://docs.qameta.io/allure/2.0/)
В корне проекта формируется каталог allure-results, формирование отчёта происходит в консоле, командой 
'allure serve path/to/allure-results'.