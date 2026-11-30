# Изоляция и контейнеры

Актуальная редакция учебника находится в [book/](book/main.tex). Она охватывает BSD Jails, KVM/QEMU и libvirt, LXC/LXD и Docker.

## Сборка PDF

Понадобятся TeX Live с LuaLaTeX, latexmk и шрифты PT Serif, PT Sans и PT Mono.

    make -C book

Готовый файл появится в book/main.pdf. Варианты стенда и требования по маршрутам чтения описаны в [главе 4](book/chapters/04-lab.tex). Исходные файлы итогового практикума и пример GitHub Actions находятся в [book/examples/site/](book/examples/site/README.md).
