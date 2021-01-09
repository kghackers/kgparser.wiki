На каждый **push** и **pull request** (события) автоматически запускаются действия

Действия описаны в файлах yml и находятся в `/.github/workflows`

Когда происходит событие, GitHub на своей виртуальной машине воспроизводит описанные шаги

## Java

При старте действия клонируется репозиторий, настраивается JavaJDK, а также загружатся из кэша maven пакеты

Проект имеет зависимость от [kefir](https://github.com/dmitry-weirdo/pda-kefir). kefir клонируется и устанавливается, а исходники удаляются

Для проекта настроены для статические анализаторы - [CodeQL](https://github.com/github/codeql) и [SonarCloud](https://sonarcloud.io/dashboard?id=kghackers_kgparser)

CodeQL к проверкам по умолчанию настроен также проверять условия security-and-quality. Результаты проверки загружаются автоматически в раздел [Security](https://github.com/kghackers/kgparser/security) репозитория.



