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


# rpmgraph

[rpmgraph](https://codeberg.org/htgoebel/rpmgraph/)

Позволяет строить граф зависимостей в формате dot. Минималистичный скрипт, алгоритм рекурсивного получения зависимостей:
```python
def draw_req(pkg, depth):
    if pkg in seen or depth >= MAX_DEPTH:
        return
    seen.add(pkg)
    pn =  nodename(pkg)

    print ('%s[label="%s"]' % (pn, pkg))
    try:
        req = subprocess.check_output(['rpm', '--query', '--requires', pkg])
    except:
        return
    if not req:
        contine
    for req in req.strip().splitlines():
        req = req.split(None, 1)[0]
        if '/' in req or '(' in req:
            continue
        rn = nodename(req)
        print ('%s[label="%s"]' % (rn, req))
        print ('%s -> %s [color=plum]' % (pn, rn))
        draw_req(req, depth+1)
```

## Преимущества

* Минималистичный, легко понять логику работы

## Недостатки

* Не имеет даже внутреннего представления для визуализации


# rpmdepsize

[rpmdepsize](https://people.redhat.com/rjones/rpmdepsize/)

Позволяет анализировать размер RPM пакетов

![image](https://github.com/AbsoluteNikola/risv-binary-watcher/assets/21011268/426daaa2-cff2-4397-a7f5-4f758377dede)

## Преимущества

* Интерактивный инструмент

## Недостатки

* Очень старый код, который сложно поддерживать и доделывать

# React graph libraries

Большой выбор библиотек для отрисовки схем на любой вкус. Схемы интерактивные и кастомизируемые. Также JS позволит реализовать различные уровни вложенности и детализации, удобно регулируемые пользователем.

https://bestofreactjs.com/tag/flowchart

![](https://user-images.githubusercontent.com/3797215/156259138-fb9f59f8-52f2-474a-b78c-6570867e4ead.svg#gh-light-mode-only)


