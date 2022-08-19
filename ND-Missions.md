Этот мод является преемником моего предыдущего мода Radiation Zone. Он обеспечивает большую совместимость с модами и улучшает все функции. Он предлагает много, но также требует некоторых навыков для его правильной настройки.
К сожалению, обратной совместимости с Radiation Zone или Next Days тоже нет! И уж точно не запускайте эти моды вместе!

# СХЕМА МОДА
![](https://github.com/AlPepino/Next-Days/raw/main/ND_Missions_scheme.png)

# ОСОБЕННОСТИ МОДА


уникальная система миссий, которая дает вам возможность динамически создавать миссии с любыми структурами, предметами или существами во время игры. Вы даже можете создать свой собственный полный сценарий миссий.

## ТИПЫ МИССИЙ:
* статический (триггер исчезновения: время жизни миссии)
* статическая / радиационная миссия (дополнительный триггер исчезновения: все существа мертвы)
* торговец (дополнительный триггер исчезновения: все торговцы мертвы)
* автомобильная авария (дополнительный триггер исчезновения: машина снова захвачена)
* заправочная станция (дополнительный триггер деспавна: запасы топлива слиты)

## РАДИАЦИЯ
* предметы, помогающие выжить в условиях радиации, такие как противорадиационные таблетки, счетчик Гейгера
* лучевые болезни
* загрязненные предметы (загрязненная вода) при нахождении в радиационной зоне. Обеззараживание предметов под душем
* деградация предметов во время пребывания в зоне очень сильного излучения

## ТОРГОВАЯ СИСТЕМА 
* Трейдеры имеют собственные денежные средства и расходные материалы
* Чешские кроны и доллары США
* Ключи от автомобиля

## БАНКОВСКАЯ СИСТЕМА
* добавлен банкомат и платежная карта
* мультивалютная поддержка
* плавающий обменный курс, определяемый мировым банковским балансом
* Доступ к банкомату по платежной карте (снятие, депозит, кредиты и т. д.)
* охота на должников

## РОЛЕВАЯ ИГРА
* возможность восстановить предметы до первозданного состояния
* маски предотвращают потребление
* управление транспортными средствами, например: свойства транспортного средства, блокировка / взлом транспортных средств и запрос ключа от двигателя автомобиля на
* управление ресурсами скважин и заправочных станций. Больше нет бесконечного количества этих стратегических жидкостей!
* уведомления сервера
* информационная панель геймплея
* информационная панель персонажа

> Я добавил тег для каждой папки/файла в этой структуре, чтобы вы понимали, какая папка/файл создается автоматически [A], а какая вручную [M].

* Next-Days [A]
* * Exports[A]
* * MissionSystem[A]
* * * [Missions](https://github.com/FreddyCruge1/Next-Days-RU/wiki/Missions-(Миссии)) [A]
* * * [MissionsList.json](https://github.com/FreddyCruge1/Next-Days-RU/wiki/MissionsList.json-(список-миссий)) [M]
* * * [ProtectionBonuses.json](https://github.com/FreddyCruge1/Next-Days-RU/wiki/ProtectionBonuses.json-(Параметры-защиты-предметов-от-радиации)) [A]
* * * [NPCquests.json](https://github.com/FreddyCruge1/Next-Days-RU/wiki/NPCquests.json-(Квесты-от-НПС)) [M]
* * * [MissionsLootTable.json](https://github.com/FreddyCruge1/Next-Days-RU/wiki/MissionsLootTable.json-(таблица-лута-для-миссии)) [M]
* * * [Vehicles.json](https://github.com/FreddyCruge1/Next-Days-RU/wiki/Vehicles.json-(Техника)) [M]
* * Notification [A]
* * * InfoSites [A]
* * * * [m0_ENG.json](https://github.com/FreddyCruge1/Next-Days-RU/wiki/m0_ENG.json-(Инфо-сервера)) [A]
* * * * [sites.json](https://github.com/FreddyCruge1/Next-Days-RU/wiki/sites.json-(Панель-информации)) [A]
* * * Messages [A]
* * * * [messagees.json](https://github.com/FreddyCruge1/Next-Days-RU/wiki/messagees.json-(Сообщения)) [A]
* * Players [A]
* * * BankAccounts [A]
* * * * [1.json](https://github.com/FreddyCruge1/Next-Days-RU/wiki/1.json-(Банковская-система)) [A]
* * * * [BankBalance.json](https://github.com/FreddyCruge1/Next-Days-RU/wiki/BankBalance.json-(Банковская-система)) [A]
* * * * [PlayersBalance.json](https://github.com/FreddyCruge1/Next-Days-RU/wiki/PlayersBalance.json) [A]
* * * PlayersID [A]
* * * * [PlayersID.json](https://github.com/FreddyCruge1/Next-Days-RU/wiki/PlayersID.json-(ID-игрока)) [A]
* * * [01234567890123456.json](https://github.com/FreddyCruge1/Next-Days-RU/wiki/01234567890123456.json-(Файл-игрока)) [A]
* * Resources [A]
* * * Fuelstations[A]
* * * * [12344.json](https://github.com/FreddyCruge1/Next-Days-RU/wiki/12344.json) [A]
* * * Wells[A]
* * * * [12345.json](https://github.com/FreddyCruge1/Next-Days-RU/wiki/12344.json) [A]
* * Trader [A]
* * * [CarConfigurator.json](https://github.com/FreddyCruge1/Next-Days-RU/wiki/CarConfigurator.json-(Конфигуратор-техники)) [M]
* * * [Categories_NOTSYNC.json](https://github.com/FreddyCruge1/Next-Days-RU/wiki/Categories_NOTSYNC.json-(Категории-товаров)) [A]
* * * [Categories.json](https://github.com/FreddyCruge1/Next-Days-RU/wiki/Categories.json-(Категории-товаров)) [M]
* * * [Items_NOTSYNC.json](https://github.com/FreddyCruge1/Next-Days-RU/wiki/Items_NOTSYNC.json-(Продаваемые-товары)) [A]
* * * [Items.json](https://github.com/FreddyCruge1/Next-Days-RU/wiki/Items.json-(Продаваемые-товары)) [M]
* * * [Stock_1.json](https://github.com/FreddyCruge1/Next-Days-RU/wiki/Stock_1.json-(Склад-товаров)) [A]
* * [ND_0_MS.json](https://github.com/FreddyCruge1/Next-Days-RU/wiki/ND_0_MS.json-(Основные)) [A]
* * [ND_0_MS_contamined.json](https://github.com/FreddyCruge1/Next-Days-RU/wiki/ND_0_MS_contamined.json-(Загрязненные-зоны)) [A]
* * [ND_0_MS_trader.json](https://github.com/FreddyCruge1/Next-Days-RU/wiki/ND_0_MS_trader.json-(Трейдеры)) [A]
* * [ND_0_notf.json](https://github.com/FreddyCruge1/Next-Days-RU/wiki/ND_0_notf.json-(Уведомления)) [A]
* * [ND_0_Resources.json](https://github.com/FreddyCruge1/Next-Days-RU/wiki/ND_0_Resources.json-(Ресурсы-вода-и-топливо)) [A]
* * [ND_0_RP_players.json](https://github.com/FreddyCruge1/Next-Days-RU/wiki/ND_0_RP_players.json-(Игроки)) [A]
* * [ND_0_RP_vehicles.json](https://github.com/FreddyCruge1/Next-Days-RU/wiki/ND_0_RP_vehicles.json-(Техника)) [A]
* * [ND_0_RP_vehicles_settings.json](https://github.com/FreddyCruge1/Next-Days-RU/wiki/ND_0_RP_vehicles_settings.json-(Настройки-техники)) [A]
* * [ND_version.json](https://github.com/FreddyCruge1/Next-Days-RU/wiki/ND_version.json) [A]









































