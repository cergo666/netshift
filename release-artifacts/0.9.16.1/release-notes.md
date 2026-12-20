## Что нового в 0.9.16.1

- Добавлена поддержка списков маршрутизации из [`legiz-ru/sb-rule-sets`](https://github.com/legiz-ru/sb-rule-sets):
  - `legiz_ru_bundle` — RU Bundle (`ru-bundle.srs`: `itdoginfo-inside-russia` + `no-russia-hosts` + `antifilter-community`)
  - `legiz_rknasnblock` — RKN ASN Block (`rknasnblock.srs` + `rknasnblock.json` для nftables)
  - `legiz_no_russia_hosts` — No Russia Hosts (`no-russia-hosts.srs`)
  - `legiz_discord_voice` — Discord Voice IPs (`discord-voice-ip-list.srs` + `discord-voice-ip-list.json` для nftables)
- Списки только по подсетям (`legiz_rknasnblock`, `legiz_discord_voice`) добавляются только в правила маршрутизации и nftables-набор подсетей (без добавления в FakeIP DNS-правила и пропускаются в `dns`-секциях).
- Обновлён интерфейс LuCI: новые пункты добавлены в «Community Lists» (с корректными ограничениями совместимости для `legiz_ru_bundle` и `russia_inside`) и ссылка на репозиторий `legiz-ru/sb-rule-sets`.

## Участники

- `@cergo666`
