# artifacts — готовые выпуски

Автор: SnowCat

Раскладка повторяет пакет публикации проекта (`publication/artifacts` в
приватной магистрали): `<platform>/<variant>/`.

```
artifacts/
├── macos/
│   └── release/   Radio-KER-O-SIN-0.2.0-alpha.dmg, SHA256SUMS, RELEASE.md
└── plugins/       RadioReviver-0.2.0-macos.zip, RadioReviver-0.2.0-windows.zip, SHA256SUMS
```

- `<platform>` — имя платформы: сейчас только `macos`; iOS, Android и другие
  платформы в реестре проекта помечены как не портированные;
- `<variant>` — тип сборки: `release`.

Установщик и архивы плагинов собираются из приватной магистрали (`./build.sh build macos Release`
-> `./build.sh package macos`) и кладётся сюда вместе с суммами и фактами
сборки. Исходный код в публичной ветке не публикуется.
