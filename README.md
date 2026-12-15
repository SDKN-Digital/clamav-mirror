# clamav-mirror

Зеркало общедоступных баз сигнатур ClamAV (`main.cvd`, `daily.cvd`, `bytecode.cvd`) в GHCR образом контейнера (`/db/*.cvd`, на основе busybox):
`ghcr.io/sdkn-digital/clamav-db:latest` (+ теги `YYYYMMDD-HHMM` для отката).

Зачем: из Беларуси `database.clamav.net` отвечает 403, штатный `freshclam` в кластере не работает.
Workflow `ClamAV mirror` раз в 6 часов скачивает базы через [cvdupdate](https://github.com/Cisco-Talos/cvdupdate)
на раннере GitHub и публикует их образом. Потребитель — clamd в k3s (манифесты и порядок работы —
`docs/clamav.md` в приватном репозитории `sdkn-k8s`).

Здесь нет ничего, кроме этого workflow: только публичные сигнатуры ClamAV, без кода и данных SDKN.
