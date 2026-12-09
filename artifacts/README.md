# artifacts — готовые выпуски

Автор: SnowCat

Раскладка повторяет пакет публикации проекта (`publication/artifacts` в
приватной магистрали): `<platform>/<variant>/`.

```
artifacts/
└── macos/
    └── release/   Radio KER-O-SIN-0.1.0-alpha.dmg, SHA256SUMS, RELEASE.md
```

- `<platform>` — имя платформы: сейчас только `macos`; iOS, Android и другие
  платформы в реестре проекта помечены как не портированные;
- `<variant>` — тип сборки: `release`.

Установщик собирается из приватной магистрали (`./build.sh build macos Release`
-> `./build.sh package macos`) и кладётся сюда вместе с суммами и фактами
сборки. Исходный код в публичной ветке не публикуется.
