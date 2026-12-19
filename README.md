# Infinity Mod

[Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3851173717) · [Discord](https://discord.gg/JyrTUKtGU)

## Установка

- **Из игры (проще всего):** «Модификации» ⇒ «Браузер модификаций» ⇒ найдите Infinity Mod ⇒ «Скачать». Игра сама скачает последний релиз и потом подскажет, когда выйдет обновление.
- **Вручную:** скачайте `infinity-mod.jar` из [последнего релиза](https://github.com/MZHZE/infinity-mod/releases/latest), затем в игре «Модификации» ⇒ «Импортировать модификацию» ⇒ «Импортировать файл».
- **Steam:** тот же мод есть в [Мастерской](https://steamcommunity.com/sharedfiles/filedetails/?id=3851173717). Если вы уже подписаны там, из браузера модов ставить не нужно: будет два одинаковых мода.

Нужна Mindustry v8, сборка 160 или новее. Делался и проверялся на ПК. На Android 8+ должен работать, но на телефонах проверен мало: если вылетает, пришлите infinity-mod-log.txt в [Discord](https://discord.gg/JyrTUKtGU). На iOS игра Java-моды не запускает.

**Движок Infinity** — доработанная Mindustry той же версии (подземный ярус, свечение предметов, схемы любого размера). Мод работает и без него; на ПК в Steam при запуске предложит поставить его одной кнопкой: подменяется один файл игры, сохранения и моды не трогаются. Исходники и ручная установка — [MZHZE/infinity-engine](https://github.com/MZHZE/infinity-engine).

## Install

- **In game (easiest):** Mods ⇒ Mod Browser ⇒ find Infinity Mod ⇒ Install. The game downloads the latest release and tells you when an update is out.
- **Manually:** download `infinity-mod.jar` from the [latest release](https://github.com/MZHZE/infinity-mod/releases/latest), then in game go to Mods ⇒ Import Mod ⇒ Import File.
- **Steam:** the same mod is on the [Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3851173717). If you're already subscribed there, don't install it from the browser too, or you'll end up with two copies.

Needs Mindustry v8, build 160 or newer. Made and tested on PC. It should run on Android 8+, but it hasn't seen many phones yet: if it crashes, send infinity-mod-log.txt on [Discord](https://discord.gg/JyrTUKtGU). iOS doesn't run Java mods.

**The Infinity engine** is a reworked Mindustry of the same version (underground layer, item glow, schematics of any size). The mod works without it; on PC in Steam it offers to install it with one button on start: one game file is replaced, saves and mods are not touched. Source code and manual install: [MZHZE/infinity-engine](https://github.com/MZHZE/infinity-engine).

---

# Infinity Mod 0.96.1 beta
**Командная работа**

В Infinity можно собрать юнита под свою задачу, поставить на него пушки и отправить на фронт. А можно весь вечер переделывать подачу меди и свинца на один завод. Для второго случая я наконец добавил разгрузчик с выбором нескольких предметов.


## Что нового в 0.96.1
- **Пластановый разгрузчик.** До 40 предметов в секунду против 11 у обычного. Можно выбрать один ресурс или оставить фильтр пустым. Если конвейер забит, быстрее он от этого не поедет.
- **Мульти-разгрузчик.** Отметьте, например, медь, свинец и титан. Пока титана на складе нет, разгрузчик чередует медь и свинец. Когда титан появится, он сам вернётся в очередь. Общая скорость до 20 предметов в секунду. Снимете все отметки — выдача остановится.
- **Водный разгрузчик.** Два одинаковых завода теперь могут делиться сырьём без труб. Поставьте разгрузчик между компрессорами пластана и выберите нефть. Если у одного было 30 единиц, а у второго 0, без расхода у обоих останется по 15.
- **Права на сервере.** Хост может запретить новичкам строить ториевые реакторы на первые 2–30 минут. Таймер идёт с первого входа или только во время игры. Отдельно настраиваются снос, стрельба, управление юнитами, чат и другие действия. Есть режим «Только полёт».


## Где включить ограничения
Откройте «Настройки → Игра → Права на сервере». Та же кнопка есть в разделе Infinity Mod. Включите ограничения и временные запреты, задайте время и откройте «Запреты для новичков». Галочка означает запрет. Личные права игрока заменяют общие и временные правила. На выделенном сервере администратор открывает меню командой /rights.


## Что починил
- В сетевой игре у юнитов из сборочного цеха теперь видны пушки и у других игроков. На Серпуло при автоматическом заполнении вражеского ядра туда больше не попадают плутоний и другие предметы мода.
- Исправил вылет при разборке основания рельсотрона. Поправил учёт дальности у Росянки, излучателя луча и линзы.
- Поправил цепную реакцию криопушки. После раскола юнит на две секунды получает иммунитет к повторной заморозке.
- У Пересмешника можно стрелять трофейным оружием вручную. Поправил трофеи с юнитов ядра.
- При прокладке карбонового моста видно весь пролёт. Гидронасосы перестали брать воду сквозь понтон.


## Если пропустили 0.96
В оружейном обновлении появились шахта «Гром», Баллиста, модульная пушка и рельсотрон с наборным стволом. Луч излучателя можно повернуть зеркалом, разделить призмой и снова собрать линзой. В сборочном цехе выбираете шасси, оружие и модули для своего юнита. Подлодки уходят под воду, а турель «Отшельник» умеет сама дойти до новой позиции.


## Что ещё есть в моде
- Юниты Т5+, Т6, Т7 и Т8 для ванильных линеек.
- Около сорока турелей, новые и улучшенные ванильные. Ванильную турель можно улучшить кнопкой прямо на месте, сносить не надо.
- Материалы и жидкости со своими цепочками: платина, алмаз, карбон, композит, квантовая ткань, плазма, кислота, магма.
- Поршни, сигналы, монорельс, кран, гарпун, пушка, которая стреляет юнитами, и корабли, которые собираются из обычных блоков и взлетают.
- Своё дерево исследований, достижения, управление временем и автобур.


## Перед установкой
- Нужна Mindustry v8, сборка 160 или новее.
- **Движок Infinity.** При запуске мод предложит поставить движок Infinity — доработанную Mindustry той же версии: подземный ярус, свечение предметов, схемы любого размера. В Steam на Windows он ставится одной кнопкой: подменяется один файл игры, а сохранения, моды, настройки, подписки и достижения остаются как есть. Вернуть обычную игру можно кнопкой в настройках мода. По сети на движке играют только с теми, у кого он тоже стоит. Мод работает и без движка, просто без этих механик.
- Это бета. Баланс ещё правится, баги бывают. Нашли баг, напишите в комментарии или в Discord и приложите last_log.txt и infinity-mod-log.txt из папки Mindustry/saves.
- По сети у всех должна стоять одна и та же версия мода.
- Достижения выдаются только в кампании. В песочнице и на своих картах их нет специально, чтобы их не фармили.
- Планета Нексус пока закрыта, я её доделываю.
- Языки: русский и английский.


## Discord и GitHub
Новости, баги и идеи: [discord.gg/JyrTUKtGU](https://discord.gg/JyrTUKtGU)
Версия без Steam, в том числе для Android: [github.com/MZHZE/infinity-mod](https://github.com/MZHZE/infinity-mod)
Движок Infinity с исходниками: [github.com/MZHZE/infinity-engine](https://github.com/MZHZE/infinity-engine)


## Авторы
Автор: Zero.
Спасибо darkvisages за идею главного меню. Часть спрайтов сделана на основе спрайтов Mindustry (Anuken, GPLv3), звуки бура от Kenney (CC0). Бур «Голиаф», управление временем и автобур сделаны по мотивам модов Exogenesis, Time Control и AutoDrill.

---

# Infinity Mod 0.96.1 beta
**Teamwork**

You can spend an evening designing a unit and fitting it with weapons, or you can spend it trying to feed copper and lead into the same factory. I finally added a multi-item unloader for the second group.


## New in 0.96.1
- **Plastanium Unloader.** Moves up to 40 items per second. The standard unloader moves 11. Pick one item or leave the filter empty to move anything the destination accepts. A full belt will still hold up the line.
- **Multi-Unloader.** Select copper, lead and titanium. While the vault is out of titanium, the unloader alternates between copper and lead. Titanium rejoins the rotation as soon as it arrives. The total limit is 20 items per second. Clear all selections to stop it.
- **Water Unloader.** Identical factories can now share liquid inputs without pipes. Place one between two Plastanium Compressors and select oil. With production paused, 30 units in one and none in the other will settle at 15 each.
- **Server permissions.** Hosts can restrict thorium reactor construction for the first 2 to 30 minutes. Count from the first join or count only time online. Set separate rules for dismantling, firing, unit control, chat and more. A flight-only preset is included.


## Where to find permissions
Open Settings → Game or Settings → Infinity Mod. Look for the server permissions button at the top, labelled «Права на сервере». Enable restrictions and temporary rules, set the timer and choose which actions to block. A check mark means an action is blocked. Personal permissions replace the default and newcomer rules. Dedicated server admins can use /rights.


## Fixes
- Other players can now see the weapons on custom units in multiplayer. On Serpulo, automatic enemy core filling now excludes plutonium and other mod items.
- Fixed a crash when dismantling the railgun base. Corrected range handling for the Sundew, Beam Emitter and Lens.
- Fixed repeated shattering of the same frozen target during a Cryo Cannon chain reaction.
- The Mockingbird can fire captured weapons under manual control. Fixed trophies from core units.
- The full span of a carbon bridge is visible during placement. Pumps no longer draw water through pontoons.


## If you missed 0.96
The Weapons Update brought the Thunder missile silo, Ballista, Modular Cannon and a railgun with an extendable barrel. Turn a beam with a mirror, split it with a prism and focus it with a lens. Pick a chassis, weapons and modules for a custom unit, dive in a submarine or walk a Hermit turret to a new position.


## What else is in the mod
- T5+, T6, T7 and T8 units for the vanilla unit lines.
- About forty turrets, new ones and upgraded vanilla ones. You can upgrade a vanilla turret in place with one button, no rebuilding.
- Materials and liquids with their own production chains: platinum, diamond, carbon, composite, quantum fabric, plasma, acid, magma.
- Pistons, signals, a monorail, a crane, a harpoon, a cannon that fires units, and ships you build out of regular blocks and then take off in.
- Its own tech tree, achievements, time control and auto-drills.


## Before you install
- Needs Mindustry v8, build 160 or newer.
- **The Infinity engine.** On start the mod offers to install the Infinity engine, a reworked Mindustry of the same version: an underground layer, item glow, schematics of any size. In Steam on Windows it installs with one button: one game file is replaced, and your saves, mods, settings, subscriptions and achievements stay as they are. To go back, use the button in the mod settings. In multiplayer the engine only plays with people who have it too. The mod works without it, just without these mechanics.
- It's a beta. Balance still changes and bugs happen. If you find one, leave a comment or tell me on Discord, and attach last_log.txt and infinity-mod-log.txt from the Mindustry/saves folder.
- For multiplayer, everyone needs the same version of the mod.
- Achievements are only awarded in the campaign. Sandbox and custom maps don't give them on purpose, so nobody farms them.
- Planet Nexus is locked for now. I'm still working on it.
- Languages: English and Russian.


## Discord and GitHub
News, bug reports and ideas: [discord.gg/JyrTUKtGU](https://discord.gg/JyrTUKtGU)
Without Steam, or on Android: [github.com/MZHZE/infinity-mod](https://github.com/MZHZE/infinity-mod)
The Infinity engine with its source code: [github.com/MZHZE/infinity-engine](https://github.com/MZHZE/infinity-engine)


## Credits
Made by Zero.
Thanks to darkvisages for the main menu idea. Some sprites are based on Mindustry sprites (Anuken, GPLv3), drill sounds by Kenney (CC0). The Goliath drill, time control and auto-drill were inspired by the Exogenesis, Time Control and AutoDrill mods.
