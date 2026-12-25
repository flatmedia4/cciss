kmod-cciss для OpenWrt 25.12.7 (сборка в GitHub Actions)
Пакет содержит вычищенный из SCSI-зависимостей исходник драйвера
HP Smart Array cciss (база: ядро 4.13.16, v3.6.26) и порт-заметки.
Как собрать
Создайте публичный репозиторий на GitHub (например, `kmod-cciss-openwrt`).
Загрузите в него все файлы этой папки, сохранив структуру:
`.github/workflows/build.yml`, `package/kernel/kmod-cciss/...`, `NOTES.md`.
Через веб-интерфейс: "Add file -> Upload files", перетащив всё содержимое
папки (скрытый каталог `.github` тоже нужен!).
Вкладка Actions: если workflow не включился — нажмите "Enable workflow".
Запустите вручную: Actions -> Build kmod-cciss -> Run workflow, либо
просто запушьте любой коммит.
Первая сборка: ~40-70 минут (toolchain с нуля). Повторные: 5-15 минут
благодаря кешу (actions/cache).
Готовый пакет: в списке завершённой работы (run) -> Artifacts ->
`kmod-cciss-apk` -> внутри `kmod-cciss_<версия>_<ядро>.apk`.
Как установить на роутер
    # скопировать apk на устройство (scp через ssh)
    scp kmod-cciss_*.apk root@192.168.1.1:/tmp/
    ssh root@192.168.1.1
    apk add --allow-untrusted /tmp/kmod-cciss_*.apk
    dmesg | grep cciss          # ожидаемо сообщения драйвера
    ls /dev/cciss/              # c0d0, c0d0p1, ...

Важно
Это порт-заготовка для ядра 6.12: конверсия legacy request_fn в blk-mq
ещё НЕ выполнена. Правки и план — в NOTES.md. Первые сборки почти
наверняка падут на blk-mq-API — это нормально, итерируемся по логам.
Если сборка падает, в артефакте `build-logs` лежит лог и патченный
cciss.c, которые нужно прислать обратно.
