# Один сайт четырьмя способами

Возьмите [главу 42](../../chapters/42-capstone.tex) за основу. Она указывает требования к окружениям, команды проверки и порядок уборки.

| Файл | Назначение |
| --- | --- |
| [index.html](index.html) | Одинаковая страница для всех четырёх окружений |
| [site.jail.conf](site.jail.conf) | Конфигурация FreeBSD jail. Сверьте интерфейс и свободный адрес со стендом |
| [user-data](user-data), [meta-data](meta-data) | Конфигурация cloud-init. Подставьте свой открытый SSH-ключ в user-data |
| [Dockerfile](Dockerfile), [compose.yaml](compose.yaml) | Сборка и локальный запуск сайта. Compose использует порт 8080 на loopback |
| [publish-image.yml](publish-image.yml) | Учебный workflow для сборки, публикации и подписи сайта в GHCR |

Для глав 37–38 скопируйте workflow в .github/workflows/publish-image.yml в своём учебном репозитории, сохранив путь book/examples/site к контексту сборки. Запустите workflow из ветки main через вкладку Actions. Полная ссылка на образ по digest появится в сводке запуска. Для закрытого пакета потребуется вход в GHCR с правом чтения. Команда проверки и ожидаемая идентичность описаны в [главе 38](../../chapters/38-supply-chain.tex).
