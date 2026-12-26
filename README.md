<div align="center">

<img src="Assets/Hero.png" width="80" alt="Лицар, головний герой">

# Azure Fable

**2D-гра-лабіринт про лицаря, який шукає ключ і вихід крізь портал**

![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)
![.NET 8](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet&logoColor=white)
![WPF](https://img.shields.io/badge/UI-WPF-0078D4)
![Windows](https://img.shields.io/badge/платформа-Windows-0078D6?logo=windows&logoColor=white)

<img src="docs/screenshots/menu.png" width="700" alt="Головне меню">

</div>

## Про гру

Ви керуєте лицарем у крижаному лабіринті. Щоб перемогти, знайдіть **ключ**, дочекайтеся появи **порталу** й увійдіть у нього. Дорогою уникайте ворогів: якщо здоров'я закінчиться, гру програно.

Форма лабіринту стала, а герой, ключ, серця та вороги щоразу з'являються в нових місцях.

Гру створено як курсову роботу з об'єктно-орієнтованого програмування. Ідея руху лабіринтом натхненна *Pac-Man*, але правила власні.

<div align="center">
<img src="docs/screenshots/game.png" width="700" alt="Ігрове поле">
</div>

## Як грати

| Клавіша / кнопка | Дія |
|---|---|
| `↑` `↓` `←` `→` | Рух на одну клітинку |
| `Esc` або «Пауза» | Призупинити гру |
| «Довідка» | Правила (гра стає на паузу) |

| | Об'єкт | Що робить |
|:---:|---|---|
| <img src="Assets/Key.png" width="32" alt="Ключ"> | Ключ | Після нього з'являється портал |
| <img src="Assets/Portal.png" width="32" alt="Портал"> | Портал | Приносить перемогу |
| <img src="Assets/Heart.png" width="32" alt="Серце"> | Серце | Відновлює 1 здоров'я (максимум 3) |
| <img src="Assets/Enemy.png" width="32" alt="Кам'яний монстр"> | Кам'яний монстр | Стоїть на місці, забирає 1 здоров'я і зникає |
| <img src="Assets/Ghost.png" width="32" alt="Привид"> | Привид | Блукає лабіринтом, забирає 1 здоров'я і відскакує |

На старті на полі є 2 серця. Після удару ворога, якщо герой вижив, з'являється ще одне.

### Рівні складності

| Рівень | Монстри | Привиди | Крок привидів |
|---|:---:|:---:|:---:|
| Легкий | 2 | 1 | 700 мс |
| Звичайний | 3 | 2 | 500 мс |
| Важкий | 4 | 3 | 300 мс |

## Запуск

Потрібні **Windows** та [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0).

```bash
git clone https://github.com/OlgaRyzhenkova/AzureFable.git
cd AzureFable
dotnet run --project AzureFable.csproj
```

Або відкрийте `AzureFable.sln` у Visual Studio 2022 (компонент *.NET desktop development*) і натисніть `F5`.

## Архітектура

Вигляд (XAML), стан екранів (ViewModel) та ігрова логіка розділені.

```
AzureFable/
├── Models/       # герой, вороги, предмети, клітинки, лабіринт
├── Services/     # ігровий рушій, генерація, зіткнення, рух ворогів
├── ViewModels/   # дані та команди для екранів
├── Views/        # XAML-екрани
├── Converters/   # перетворення значень для інтерфейсу
└── Assets/       # графіка
```

### Ієрархія класів

```mermaid
classDiagram
    GameObject <|-- Unit
    GameObject <|-- Item
    GameObject <|-- Cell
    Unit <|-- Hero
    Unit <|-- Enemy
    Enemy <|-- Ghost
    Enemy <|-- StandingEnemy
    Item <|-- Key
    Item <|-- Heart
    Item <|-- Portal
    Cell <|-- Floor
    Cell <|-- Wall
    IInteractable <|.. Item
```

### Принципи ООП у проєкті

| Принцип | Приклад |
|---|---|
| **Абстракція** | `GameObject`, `Unit`, `Enemy`, `Item`, `Cell` описують спільні поняття |
| **Інкапсуляція** | Здоров'я змінюється лише через `TakeDamage()` і `Heal()` |
| **Наслідування** | `Hero` та `Enemy` отримують здоров'я від `Unit` |
| **Поліморфізм** | `Interact()` по-різному працює для ключа, серця й порталу, а `CanEnter()` для стіни та підлоги |

Сервіси підключаються через інтерфейси (`IGameEngine`, `IMazeGenerator`, `ICollisionService` тощо). Рушій реагує на натискання клавіш, а ворогів рухає `DispatcherTimer`.

## Екрани

| Пауза | Перемога | Поразка |
|:---:|:---:|:---:|
| <img src="docs/screenshots/pause.png" alt="Пауза"> | <img src="docs/screenshots/win.png" alt="Перемога"> | <img src="docs/screenshots/game-over.png" alt="Поразка"> |

## Плани на майбутнє

- нові рівні та лабіринти
- нові типи ворогів і предметів
- складніша поведінка ворогів

## Авторка

**Риженкова Ольга**, група КС-24, спеціальність «Інженерія програмного забезпечення», Черкаський національний університет імені Богдана Хмельницького, 2026.

Графічні ресурси згенеровано за допомогою Gemini.

## Ліцензія

Проєкт поширюється за ліцензією [MIT](LICENSE.txt).
