На каждый **push** и **pull request** (события, actions) автоматически запускаются задачи (jobs)

Задачи описаны в файлах yml и находятся в `/.github/workflows` и состоят из шагов (steps)


Когда происходит событие, GitHub на своей виртуальной машине воспроизводит описанные шаги, процесс доступен во вкладке [Actions](https://github.com/kghackers/kgparser/actions)

## Процесс (workflow) Code Analysis

Этот процесс описан в файле `/.github/workflows/analyze.yaml`

Состоит из 3 задач, которые запускаются параллельно:

### 1. sonarcloud 
В этой задаче клонируется репозиторий, устанавливается Java JDK 11, загружаются из кэша maven пакеты. (Во время сборки maven проекта отсутствующие в кэше пакеты скачиваются с сети и загружаются в кэш и потом доступны при следующем запуске задачи)

Код анализируется с помощью SonarCube. Для правильной интеграции с SonarCloud нужно указать следующие параметры:

-Dsonar.projectKey=[kghackers_kgparser](https://sonarcloud.io/dashboard?id=kghackers_kgparser) 

-Dsonar.organization=[kghackers](https://sonarcloud.io/organizations/kghackers/projects)   
     
-Dsonar.host.url=[https://sonarcloud.io](https://sonarcloud.io)

-Dsonar.login=[$SONAR_TOKEN](https://sonarcloud.io/account/security/)

В не зависимости от результата выполнения шагов в задаче (fail/success), приходит оповещение в телеграмм группу KG Parser CI/CD

### 2. codeql_js

В этом задаче клонируется репозиторий и инициализируется CodeQL с указанием настроек:

`config-file`: путь к файлу с конфигами [Using a custom configuration file](https://docs.github.com/en/free-pro-team@latest/github/finding-security-vulnerabilities-and-errors-in-your-code/configuring-code-scanning#using-a-custom-configuration-file)

`languages`: язык, который будем анализировать, в данном случае javascript

`queries`: условия, какие проверяются, можно указывать несколько групп условия (безопасность, стиль и т.д.) или же писать свои условия и подключать их [Running Additional Queries](https://docs.github.com/en/free-pro-team@latest/github/finding-security-vulnerabilities-and-errors-in-your-code/configuring-code-scanning#running-additional-queries)

Результаты анализа доступны во вкладке [Security](https://github.com/kghackers/kgparser/security) меню [Code Scanning Alerts](https://github.com/kghackers/kgparser/security/code-scanning) подменю [CodeQL](https://github.com/kghackers/kgparser/security/code-scanning?query=tool%3ACodeQL)

### 3. codeql_java

В этой задаче клонируется репозиторий, устанавливается Java JDK 11, загружаются из кэша maven пакеты и инициализируется CodeQL с указанием настроек, подобно codeql_js

Дополнительно в этой задаче есть шаг Autobuild, который автоматически собирает maven проект и потом производит анализ. Результаты доступны там же, где и результаты codeql_js 



