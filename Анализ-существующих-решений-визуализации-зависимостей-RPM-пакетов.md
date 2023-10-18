# rpm-showme

[rpm-showme](https://github.com/minimization/rpm-showme/)

Инструмент позволяет получать все пакеты из системы или из образов для подмана. Есть экспорт результата в svg и dot.

[svg](https://asamalik.fedorapeople.org/showme/fedora-base-image.svg)
![](https://asamalik.fedorapeople.org/showme/fedora-base-image.svg)

![](https://asamalik.fedorapeople.org/showme/httpd-directed-graph.svg)
[dot](https://asamalik.fedorapeople.org/showme/httpd-directed-graph.svg)

## Преимущества

* Собирает информацию о пакетах, в том числе и их зависимости, информацию о рекомендованных зависимостях и что из этого установлено в системе

* Можно задать кастомную папку установки пакетов

* Анализируется размер пакета, их зависимости друг от друга

## Почему не подходит

* Необходимость установки пакетов в системе

* Визуализирует в dot/svg, из-за чего нельзя скрывать части графа, как и сделать его интерактивным


