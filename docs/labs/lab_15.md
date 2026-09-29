---
sidebar_position: 16
sidebar_label: "Лабораторна робота №15"
title: "Лабораторна робота №15. Абстрактні класи та інтерфейси. Реалізація IComparable"
---

# Лабораторна робота №15

## Тема
Абстрактні класи та інтерфейси. Реалізація IComparable

## Мета
Навчитися відділяти опис спільної поведінки від її реалізації: оголошувати абстрактні класи й абстрактні методи там, де базовий тип не має самостійного сенсу. Закріпити поняття контракту через інтерфейси, навчитися реалізовувати кілька інтерфейсів одним класом. Набути навичок упорядкування власних об'єктів засобами `IComparable<T>` та `IComparer<T>`. Спроєктувати власний узагальнений інтерфейс сховища `IRepository<T>` і реалізувати його поверх CSV-файлу, щоб дані проєкту вперше пережили закриття програми.

## Тривалість
2 академічні години.

## Обладнання та програмне забезпечення
Персональний комп'ютер, .NET 8 SDK, будь-яке середовище розробки або текстовий редактор і термінал, система контролю версій Git.

## Що було на попередньому кроці

Це четвертий крок наскрізного проєкту. На виході з лабораторної роботи №14 ваш застосунок мав такий вигляд.

- Є **базовий клас** головної сутності з властивостями, перевіркою значень у сеттерах, однією обчислюваною властивістю й перевизначеним `ToString()`.
- Від базового класу успадковано **два-три нащадки**, у кожного — власні додаткові поля.
- У базовому класі оголошено метод, позначений `virtual`, а в кожному нащадку — його `override`. Саме на ньому ви побачили **поліморфізм**: один виклик через посилання базового типу виконує різний код залежно від фактичного типу об'єкта.
- Усі записи зберігаються в одній колекції `List<БазовийКлас>`, працює консольне меню: додати, показати всі, знайти, видалити.
- **Дані живуть тільки в пам'яті.** Після виходу з програми все зникає — при кожному запуску список порожній.

У демонстраційній темі викладача «Облік ноутбуків у сервісному центрі» головна сутність — **заявка на ремонт**, клас `RepairOrder` з властивостями `Id`, `OwnerName`, `Brand`, `Model`, `ReceivedDate`, `RepairCost`, `IsDone`, обчислюваною властивістю `DaysInService` і трьома нащадками: `WarrantyRepair` (поле `WarrantyUntil`), `PaidRepair` (поля `PartsCost`, `LaborCost`), `Diagnostics` (поле `FixedFee`). Спільний метод — `public virtual decimal GetTotal()`.

## Що змінюємо

Нічого не переписуємо з нуля. Цього тижня в проєкті відбуваються чотири зміни.

1. **Базовий клас стає абстрактним.** Створити «заявку взагалі», яка не є ні гарантійною, ні платною, ні діагностикою, неможливо в реальному сервісному центрі — отже, це має бути неможливим і в програмі. Слово `abstract` перед `class` цю можливість прибирає.
2. **Метод `GetTotal()` із `virtual` стає `abstract`.** У базовому класі він більше не має тіла: базовий клас не знає й не може знати, скільки коштує ремонт. Тепер компілятор **змусить** кожного нащадка написати свій `override`, а не мовчки успадкувати безглузду реалізацію.
3. **Клас реалізує два інтерфейси** — стандартний `IComparable<T>` (щоб `Sort()` умів упорядковувати заявки) і власний `IHasId` (щоб сховище вміло знаходити запис за номером).
4. **З'являється сховище.** Ви оголошуєте власний узагальнений інтерфейс `IRepository<T>` з операціями `Add`, `GetAll`, `GetById`, `Remove`, `Save`, `Load` і пишете його реалізацію `CsvRepository`, яка читає й пише CSV-файл — рівно те, що ви робили в лабораторній роботі №11. Список `List<...>` більше не лежить у `Program`: він захований усередині сховища. Після цієї роботи ваш застосунок уперше **запам'ятовує дані між запусками**.

## Теоретичні відомості

### 1. Абстрактний клас і абстрактний метод

Погляньте на ієрархію після ЛР14. У колекції лежать гарантійні ремонти, платні ремонти й діагностики. А чи може там лежати просто `RepairOrder`? Що це за заявка, у якої немає жодного різновиду, і скільки вона коштує? Рядок `var order = new RepairOrder();` синтаксично можливий, але змістовно беззмістовний. Ситуація, коли базовий клас потрібен як **спільний знаменник**, але сам по собі не описує жодного реального об'єкта, трапляється постійно: `Фігура` (а яка саме?), `Транспортний засіб`, `Працівник`, `Платіж`. Для таких класів у C# є спеціальне позначення.

**Абстрактний клас** — клас, позначений модифікатором `abstract`, екземпляр якого створити не можна. Він існує тільки для того, щоб від нього успадковувалися.

**Абстрактний метод** — метод, позначений `abstract`, який оголошено без тіла: після списку параметрів ставиться крапка з комою. Нащадок **зобов'язаний** його перевизначити, інакше програма не скомпілюється.

```csharp
// Файли Figure.cs, Circle.cs і Rectangle.cs — один клас в одному файлі
using System;

namespace ServiceCenter
{
    public abstract class Figure
    {
        public string Name { get; set; } = "фігура";

        // абстрактний: тіла немає, кожен нащадок рахує площу по-своєму
        public abstract double Area();

        // звичайний метод: реалізація спільна для всіх нащадків
        public void Print() => Console.WriteLine($"{Name}: площа = {Area():F2}");
    }

    public class Circle : Figure
    {
        public double R { get; set; }
        public override double Area() => Math.PI * R * R;
    }

    public class Rectangle : Figure
    {
        public double W { get; set; }
        public double H { get; set; }
        public override double Area() => W * H;
    }
}
```

```csharp
// Файл Program.cs
namespace ServiceCenter
{
    internal class Program
    {
        static void Main(string[] args)
        {
            // var f = new Figure();   // помилка компіляції: екземпляр абстрактного класу створити не можна
            Figure a = new Circle { Name = "коло", R = 2 };
            Figure b = new Rectangle { Name = "прямокутник", W = 3, H = 4 };
            a.Print();          // коло: площа = 12,57
            b.Print();          // прямокутник: площа = 12,00
        }
    }
}
```

Зверніть увагу на три важливі речі. Абстрактний клас цілком може мати **звичайні** поля, властивості, конструктори й методи з тілом (`Name`, `Print`) — абстрактним є не весь клас, а лише позначені `abstract` члени. Змінна типу `Figure` існує й працює: заборонено не оголошувати змінну абстрактного типу, а виконувати `new` цього типу. І нарешті: якщо клас має хоча б один абстрактний член, сам клас **обов'язково** позначається `abstract`; зворотне не обов'язкове — абстрактний клас без абстрактних членів просто забороняє створювати себе напряму.

### 2. Чим абстрактний метод відрізняється від віртуального

Обидва дозволяють нащадкові підмінити поведінку. Різниця — в тому, чи є в базового класу розумна поведінка за замовчуванням.

| Ознака | `virtual` | `abstract` |
|---|---|---|
| Тіло методу в базовому класі | є | немає |
| Чи зобов'язаний нащадок перевизначати | ні, може успадкувати | так, інакше помилка компіляції |
| Чи можна створити екземпляр базового класу | так | ні (клас теж `abstract`) |
| Коли обирати | базова поведінка розумна, нащадок її уточнює | базовий клас не знає, що робити |
| Виклик `base.Метод()` у нащадкові | можливий і часто доречний | неможливий: тіла немає |

Найпоширеніша помилка початківця — залишати `virtual` там, де тіла нема чим наповнити: `public virtual decimal GetTotal() => 0;`, де нуль є вигадкою, а не значенням. Такий метод небезпечний: нащадок, автор якого забув написати `override`, мовчки поверне нуль, і помилка виявиться не під час компіляції, а в бухгалтерії. Абстрактний метод цю помилку робить неможливою.

### 3. Інтерфейс

**Інтерфейс** — іменований перелік членів (методів, властивостей, індексаторів, подій), які клас зобов'язується надати. Це **контракт**: інтерфейс описує, *що* об'єкт уміє, і нічого не каже про те, *як* він це робить і які має поля.

Оголошення й реалізація (через двокрапку, як і наслідування, але клас інтерфейс **реалізує**, а не успадковує):

```csharp
// Файли IPrintable.cs та Invoice.cs
using System;

namespace ServiceCenter
{
    public interface IPrintable
    {
        // модифікатори доступу не пишуть: усі члени інтерфейсу публічні
        void Print();
        string Caption { get; }
    }

    public class Invoice : IPrintable
    {
        public int Number { get; set; }
        public decimal Sum { get; set; }

        public string Caption => $"Рахунок №{Number}";
        public void Print() => Console.WriteLine($"{Caption}: {Sum:F2} грн");
    }
}
```

```csharp
// Файл Program.cs
using System.Collections.Generic;

namespace ServiceCenter
{
    internal class Program
    {
        static void Main(string[] args)
        {
            // змінна типу інтерфейсу приймає будь-який об'єкт, що його реалізує
            var list = new List<IPrintable> { new Invoice { Number = 7, Sum = 1250 } };
            foreach (var item in list)
                item.Print();                   // Рахунок №7: 1250,00 грн
        }
    }
}
```

Члени, які реалізують інтерфейс, обов'язково `public` і **без** слова `override` — інтерфейс не є базовим класом, тут нема чого перевизначати.

Це той самий поліморфізм, що й у ЛР14, але побудований не на спільному предкові, а на спільному вмінні: класи `Invoice` і `Report` можуть не мати жодного спільного предка, крім `object`, і все одно потрапити в один список — бо обидва вміють друкуватися.

### 4. Множинна, явна й типова реалізація інтерфейсів

C# не має множинного наслідування класів: у класу рівно один базовий клас. Але інтерфейсів клас може реалізувати **скільки завгодно** — саме тому вони й потрібні.

```csharp
// Файли IHasId.cs, IArchivable.cs та Document.cs
using System;

namespace ServiceCenter
{
    public interface IHasId { int Id { get; } }
    public interface IArchivable { void Archive(); }

    public class Document : IPrintable, IHasId, IArchivable   // три контракти одночасно
    {
        public int Id { get; set; }
        public string Caption => $"Документ №{Id}";
        public void Print() => Console.WriteLine(Caption);
        public void Archive() => Console.WriteLine($"{Caption} перенесено в архів");
    }
}
```

Один об'єкт `Document` можна покласти в `List<IPrintable>`, у `List<IHasId>` і в `List<IArchivable>` — залежно від того, яке саме його вміння цікавить конкретний фрагмент коду. Ім'я інтерфейсу з `I` на початку — усталене правило іменування в .NET, дотримуйтеся його.

**Явна реалізація (коротко).** Якщо два інтерфейси вимагають методу з однаковою сигнатурою, але різним змістом, метод реалізують **явно** — указавши перед іменем назву інтерфейсу. Такий член не має модифікатора доступу й доступний лише через змінну типу інтерфейсу.

```csharp
// Файл Guide.cs
namespace ServiceCenter
{
    public class Guide : IUkrainian, IEnglish     // обидва оголошують string Greet();
    {
        string IUkrainian.Greet() => "Вітаю!";
        string IEnglish.Greet() => "Welcome!";
    }
}
```

```csharp
// Файл Program.cs
using System;

namespace ServiceCenter
{
    internal class Program
    {
        static void Main(string[] args)
        {
            var guide = new Guide();                           // guide.Greet() — помилка компіляції
            Console.WriteLine(((IUkrainian)guide).Greet());    // Вітаю!
            Console.WriteLine(((IEnglish)guide).Greet());      // Welcome!
        }
    }
}
```

У навчальному проєкті явна реалізація знадобиться рідко, але ви натрапите на неї в бібліотеках .NET: наприклад, `List<T>` явно реалізує кілька старих не узагальнених інтерфейсів, щоб не засмічувати ними підказку середовища.

**Реалізація за замовчуванням (C# 8+) — згадка.** Починаючи з C# 8, інтерфейс може містити **тіло** методу; клас, що реалізує інтерфейс, може такий метод не писати.

```csharp
// Файл ILogger.cs
namespace ServiceCenter
{
    public interface ILogger
    {
        void Log(string message);
        void LogError(string message) => Log($"ПОМИЛКА: {message}");   // тіло в інтерфейсі
    }
}
```

Механізм додали передусім для того, щоб автори бібліотек могли дописати метод в інтерфейс, не зламавши тисячі вже написаних класів. У навчальному проєкті **не користуйтеся** ним: якщо у вашому «інтерфейсі» з'явилася реалізація, ви майже напевно хотіли абстрактний клас.

### 5. Абстрактний клас проти інтерфейсу: що коли обирати

| Питання | Абстрактний клас | Інтерфейс |
|---|---|---|
| Смислове відношення | «є різновидом» (заявка на гарантійний ремонт **є** заявкою) | «уміє» (заявку **можна** порівняти, зберегти, надрукувати) |
| Скільки їх може бути в класу | один | скільки завгодно |
| Може містити поля й стан | так | ні (лише властивості без поля-сховища) |
| Може містити код методів | так, будь-який | лише реалізацію за замовчуванням, і краще без неї |
| Може мати конструктор | так | ні |
| Може містити `private`/`protected` члени | так | ні, усе публічне |
| Що дає нащадкові | готовий код і стан | тільки зобов'язання |
| Типова роль у проєкті | спільна основа однієї родини класів | спільне вміння класів із різних родин |

Практичне правило: **спільні дані й спільний код — в абстрактний клас, спільні вміння — в інтерфейси**. У вашому проєкті вони працюють разом: абстрактний клас записів реалізує кілька інтерфейсів.

### 6. Інтерфейс `IComparable<T>` і метод `CompareTo`

Щоб відсортувати `List<int>`, достатньо викликати `Sort()`. Для `List<RepairOrder>` той самий виклик закінчиться винятком під час виконання: середовище не знає, яка заявка «менша».

**`IComparable<T>`** — стандартний інтерфейс з одним-єдиним методом `int CompareTo(T? other)`. Контракт методу простий і його треба запам'ятати. Виклик `a.CompareTo(b)` повертає:

| Значення | Означає |
|---|---|
| від'ємне число | `a` передує `b` (умовно «менше») |
| нуль | `a` і `b` рівноцінні щодо порядку |
| додатне число | `a` йде після `b` («більше») |

Конкретна величина значення не має: `-1` і `-17000` для сортування однакові. Тому реалізацію майже ніколи не пишуть вручну — її делегують тому полю, за яким упорядковують:

```csharp
// Файл Student.cs
using System;

namespace ServiceCenter
{
    public class Student : IComparable<Student>
    {
        public string LastName { get; set; } = "";
        public double Average { get; set; }

        // основний порядок: за середнім балом, від меншого до більшого
        public int CompareTo(Student? other)
        {
            if (other is null) return 1;                 // будь-який об'єкт «більший» за null
            return Average.CompareTo(other.Average);     // хай порівнює double
        }
    }
}
```

```csharp
// Файл Program.cs
using System;
using System.Collections.Generic;

namespace ServiceCenter
{
    internal class Program
    {
        static void Main(string[] args)
        {
            var students = new List<Student>
            {
                new Student { LastName = "Мельник", Average = 88.5 },
                new Student { LastName = "Іванчук", Average = 74.0 },
                new Student { LastName = "Кравець", Average = 95.2 },
            };
            students.Sort();                                     // тепер Sort() працює
            foreach (var s in students)
                Console.WriteLine($"{s.LastName,-10} {s.Average:F1}");
        }
    }
}
```

**Вивід:**

```
Іванчук    74,0
Мельник    88,5
Кравець    95,2
```

Щоб отримати спадний порядок, достатньо поміняти місцями операнди: `other.Average.CompareTo(Average)`. Щоб упорядкувати за двома полями — спочатку порівняти перше, і лише якщо результат нуль, порівняти друге (саме так зроблено в демонстраційному проєкті: за датою, а за однакової дати — за номером).

**Як `List.Sort()` цим користується.** Метод `Sort()` без параметрів бере елементи по два й питає в першого: «ти більший чи менший за другого?» — тобто викликає `CompareTo`. На підставі відповіді він переставляє елементи. Сам алгоритм (у .NET це інтроспективне сортування — гібрид швидкого, пірамідального й сортування вставками) вас не обходить: ви відповідаєте лише за правило порівняння. Те саме правило використовують `Array.Sort`, `List.BinarySearch` і сортовані колекції.

### 7. `IComparer<T>` — альтернативний порядок

`IComparable<T>` задає **один** порядок — «природний» для цього типу. А якщо в меню треба сортувати то за датою, то за сумою, то за прізвищем?

Для цього є другий інтерфейс — **`IComparer<T>`**. Його реалізує не сам клас записів, а окремий маленький клас-порівнювач:

```csharp
// Файл ByLastName.cs
using System;
using System.Collections.Generic;

namespace ServiceCenter
{
    public class ByLastName : IComparer<Student>
    {
        public int Compare(Student? a, Student? b)
        {
            if (a is null || b is null) return a is null && b is null ? 0 : (a is null ? 1 : -1);
            return string.Compare(a.LastName, b.LastName, StringComparison.CurrentCulture);
        }
    }
}
```

```csharp
// у методі Main класу Program
students.Sort(new ByLastName());          // порівнювач передається у Sort параметром
// тепер порядок буде Іванчук, Кравець, Мельник — за алфавітом, а не за балом
```

Різниця в одному реченні: `IComparable` — «я вмію порівнювати себе з собі подібними», `IComparer` — «я стороння річ, яка вміє порівнювати двох інших». Скільки потрібно порядків — стільки й класів-порівнювачів; природний порядок при цьому лишається недоторканим.

### 8. Власний узагальнений інтерфейс сховища

У ЛР12–14 список записів лежав просто в `Program` і всі методи меню длубалися в ньому напряму. Це працює, доки застосунок маленький. Щойно з'являється збереження у файл, виникає питання: де саме має бути код читання й запису?

Правильна відповідь — в окремому класі, який відповідає **тільки** за зберігання. А щоб `Program` не залежав від того, куди саме пишуться дані (у CSV-файл, у текстовий файл іншого формату, у пам'ять під час тестування), між ними ставлять інтерфейс.

```csharp
// Файл IHasId.cs
namespace ServiceCenter
{
    // «у мене є числовий ідентифікатор»: потрібно, щоб сховище вміло шукати за номером
    public interface IHasId { int Id { get; } }
}
```

```csharp
// Файл IRepository.cs
using System.Collections.Generic;

namespace ServiceCenter
{
    // узагальнений контракт сховища будь-яких записів з ідентифікатором
    public interface IRepository<T> where T : class, IHasId
    {
        void Add(T item);          // додати запис
        List<T> GetAll();          // отримати всі записи
        T? GetById(int id);        // знайти за номером; null, якщо немає
        bool Remove(int id);       // видалити; false, якщо не знайдено
        void Save();               // вивантажити у файл
        void Load();               // завантажити з файлу
    }
}
```

Запис `where T : class, IHasId` — це **обмеження узагальненого параметра**: «підставляти замість `T` можна лише посилальні типи, що реалізують `IHasId`». Обмеження потрібні з двох причин: по-перше, без `IHasId` компілятор не дозволив би звертатися до `item.Id` усередині реалізації; по-друге, без `class` не можна було б повернути `null` із `GetById`.

**Repository** (від англ. *repository* — сховище) — усталена назва такого класу. Перевага: `Program` оголошує змінну типу `IRepository<RepairOrder>`, а який саме клас за нею стоїть, вирішується в одному рядку. Замінити CSV на будь-що інше — це написати новий клас і змінити цей один рядок; решта програми не змінюється жодним символом.

### 9. Реалізація сховища поверх CSV і обробка помилок

Читання й запис CSV ви робили в ЛР11, тож нового тут лише те, що код заховано в клас. Три правила, про які варто нагадати.

**Кодування.** Записуйте й читайте з явним `Encoding.UTF8`, інакше кирилиця в файлі перетвориться на «кракозябри». **Культура при перетворенні чисел і дат.** Число `1450.75` в українській культурі записується як `1450,75` — із комою, яка в CSV є роздільником полів. Тому в файл числа й дати пишуть у **інваріантній культурі**:

```csharp
var ci = CultureInfo.InvariantCulture;                             // System.Globalization
string s = 1450.75m.ToString(ci);                                  // "1450.75"
string d = new DateTime(2025, 9, 1).ToString("yyyy-MM-dd", ci);    // "2025-09-01"
decimal back = decimal.Parse(s, ci);
```

**Помилки.** Файлові операції зривають виняток за десятком причин: файлу немає, немає прав, файл зайнято іншим процесом. Жодна з них не має завершувати застосунок. Тому кожен вхід у файлову систему обгортають у `try/catch` з окремими блоками для `UnauthorizedAccessException` та `IOException`, а рядок із зіпсованими даними пропускають із повідомленням про його номер, не втрачаючи решту файлу.

## Приклад виконання

**Умова.** Довести демонстраційний проєкт «Облік ноутбуків у сервісному центрі» до стану ЛР15: зробити базовий клас абстрактним, реалізувати `IComparable<RepairOrder>` і `IHasId`, додати клас-порівнювач за сумою, оголосити `IRepository<T>` і реалізувати `CsvRepository`, підключити завантаження при старті й збереження при виході. **Аналіз.** Ієрархія після змін виглядає так:

```
   ┌──────────────────────────┐  ┌──────────┐    ┌──────────────────────┐
   │ IComparable<RepairOrder> │  │  IHasId  │    │   IRepository<T>     │
   └────────────┬─────────────┘  └────┬─────┘    └──────────┬───────────┘
                │ реалізує            │ реалізує            │ реалізує
                └──────────┬──────────┘                     ▼
                           ▼                     ┌──────────────────────┐
          ┌────────────────────────────────┐     │    CsvRepository     │
          │      abstract RepairOrder      │◄────┤ - items: List<...>   │
          │────────────────────────────────│     │ - path: string       │
          │ Id OwnerName Brand Model       │збері│ Add / GetAll         │
          │ ReceivedDate RepairCost IsDone │гає  │ GetById / Remove     │
          │ DaysInService (обчислювана)    │     │ Save / Load ─────────┼──▶ data/orders.csv
          │────────────────────────────────│     └──────────────────────┘
          │ abstract Kind                  │
          │ abstract GetTotal()            │
          │ abstract ExtraToCsv()          │
          │ ToCsv() CompareTo() ToString() │
          └───────────────┬────────────────┘
                          │ успадковують
        ┌─────────────────┼─────────────────┐
        ▼                 ▼                 ▼
┌────────────────┐ ┌───────────────┐ ┌────────────────┐
│ WarrantyRepair │ │  PaidRepair   │ │  Diagnostics   │
│ WarrantyUntil  │ │ PartsCost     │ │ FixedFee       │
│ GetTotal() = 0 │ │ LaborCost     │ │ GetTotal() =   │
│                │ │ GetTotal() =  │ │    FixedFee    │
│                │ │ Parts + Labor │ │                │
└────────────────┘ └───────────────┘ └────────────────┘
```

Природний порядок заявок — **за датою прийому**: у журналі сервісного центру записи завжди йдуть від найдавнішої. Альтернативний порядок — за сумою до сплати, від більшої; його реалізує окремий клас `CostDescendingComparer`. Контракти проєкту — `IHasId` та `IRepository<T>` — лежать у власних файлах `IHasId.cs` та `IRepository.cs` дослівно так, як їх наведено в пункті 8 теоретичних відомостей: один тип — один файл, і кожен файл починається рядком `namespace ServiceCenter;`.

**Файл `RepairOrder.cs`** — абстрактний базовий клас.

```csharp
using System;
using System.Globalization;

namespace ServiceCenter
{
    // Клас абстрактний: «заявки взагалі» не буває, буває гарантійна, платна або діагностика.
    public abstract class RepairOrder : IComparable<RepairOrder>, IHasId
    {
        // --- З ЛР13 без жодної зміни: поля-сховища й властивості з перевіркою у сеттерах ---
        // Id, OwnerName, Brand, Model, ReceivedDate, RepairCost (попередня оцінка, названа
        // клієнтові при прийомі), IsDone, а також обчислювана властивість:
        public int DaysInService => (DateTime.Today - ReceivedDate).Days;

        // --- НОВЕ: абстрактні члени, які зобов'язаний надати кожен нащадок ---
        public abstract string Kind { get; }          // назва різновиду, вона ж перший стовпець CSV
        public abstract decimal GetTotal();           // сума до сплати; базовий клас її не знає
        protected abstract string ExtraToCsv();       // додаткові поля нащадка у вигляді частини рядка

        // --- спільна реалізація для всіх нащадків ---

        // Складання повного рядка CSV. Числа й дати — в інваріантній культурі,
        // щоб десяткова кома не сплуталася з роздільником полів.
        public string ToCsv()
        {
            var ci = CultureInfo.InvariantCulture;
            return string.Join(';', Kind, Id.ToString(ci), OwnerName, Brand, Model,
                ReceivedDate.ToString("yyyy-MM-dd", ci), RepairCost.ToString(ci),
                IsDone ? "1" : "0", ExtraToCsv());
        }

        // Природний порядок заявок — за датою прийому, від найдавнішої.
        public int CompareTo(RepairOrder? other)
        {
            if (other is null) return 1;              // будь-яка заявка «більша» за ніщо
            int byDate = ReceivedDate.CompareTo(other.ReceivedDate);
            return byDate != 0 ? byDate : Id.CompareTo(other.Id);   // далі — за номером
        }

        public override string ToString()
        {
            string status = IsDone ? "виконано" : "у роботі";
            return $"№{Id,-3} {Kind,-12} {OwnerName,-16} {Brand} {Model,-12} " +
                   $"прийнято {ReceivedDate:dd.MM.yyyy} ({DaysInService,2} дн.) " +
                   $"до сплати {GetTotal(),8:F2} грн  [{status}]";
        }
    }
}
```

**Файли `WarrantyRepair.cs`, `PaidRepair.cs`, `Diagnostics.cs` та `CostDescendingComparer.cs`** — три нащадки й клас-порівнювач, по одному класу у файлі. Шапка в усіх чотирьох файлах однакова, тому нижче її наведено один раз.

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;

namespace ServiceCenter
{
    // Файл WarrantyRepair.cs. Гарантійний ремонт: клієнт не платить нічого.
    public class WarrantyRepair : RepairOrder
    {
        public DateTime WarrantyUntil { get; set; }
        public bool IsWarrantyValid => ReceivedDate <= WarrantyUntil;   // чинна на момент прийому

        public override string Kind => "Гарантійний";
        public override decimal GetTotal() => 0m;

        protected override string ExtraToCsv() =>
            WarrantyUntil.ToString("yyyy-MM-dd", CultureInfo.InvariantCulture);
    }

    // Файл PaidRepair.cs. Платний ремонт: запчастини плюс робота.
    public class PaidRepair : RepairOrder
    {
        public decimal PartsCost { get; set; }
        public decimal LaborCost { get; set; }

        public override string Kind => "Платний";
        public override decimal GetTotal() => PartsCost + LaborCost;

        protected override string ExtraToCsv()
        {
            var ci = CultureInfo.InvariantCulture;
            return string.Join(';', PartsCost.ToString(ci), LaborCost.ToString(ci));
        }
    }

    // Файл Diagnostics.cs. Діагностика: фіксована плата за огляд. Kind => "Діагностика",
    // GetTotal() => FixedFee, ExtraToCsv() => FixedFee.ToString(ci).
    public class Diagnostics : RepairOrder { public decimal FixedFee { get; set; } /* ... */ }

    // Файл CostDescendingComparer.cs. Порівнювач для альтернативного порядку:
    // за сумою до сплати, від більшої до меншої.
    public class CostDescendingComparer : IComparer<RepairOrder>
    {
        public int Compare(RepairOrder? a, RepairOrder? b)
        {
            if (a is null && b is null) return 0;
            if (a is null) return 1;
            if (b is null) return -1;
            return b.GetTotal().CompareTo(a.GetTotal());   // операнди навмисно переставлено
        }
    }
}
```

**Файл `CsvRepository.cs`** — реалізація сховища.

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using System.IO;
using System.Text;

namespace ServiceCenter
{
    public class CsvRepository : IRepository<RepairOrder>
    {
        private const string Header = "Тип;Id;Власник;Марка;Модель;Прийнято;Оцінка;Виконано;Додатково";

        private readonly List<RepairOrder> items = new();
        private readonly string path;

        public CsvRepository(string fileName)
        {
            string folder = Path.Combine(Directory.GetCurrentDirectory(), "data");
            Directory.CreateDirectory(folder);            // якщо папки немає — створити
            path = Path.Combine(folder, fileName);
        }

        public void Add(RepairOrder item)
        {
            if (item is null)
                throw new ArgumentNullException(nameof(item), "Не можна додати порожнє посилання.");
            if (item.Id <= 0) item.Id = NextId();
            items.Add(item);
        }

        // Повертаємо копію списку: зовнішній код не має змоги
        // додати чи видалити запис в обхід сховища.
        public List<RepairOrder> GetAll() => new List<RepairOrder>(items);

        public RepairOrder? GetById(int id)
        {
            foreach (var order in items)
                if (order.Id == id) return order;
            return null;
        }

        public bool Remove(int id)
        {
            var found = GetById(id);
            if (found is null) return false;
            items.Remove(found);
            return true;
        }

        // Наступний вільний номер: на одиницю більший за найбільший наявний.
        private int NextId()
        {
            int max = 0;
            foreach (var order in items)
                if (order.Id > max) max = order.Id;
            return max + 1;
        }

        public void Save()
        {
            try
            {
                var lines = new List<string> { Header };
                foreach (var order in items)
                    lines.Add(order.ToCsv());
                File.WriteAllLines(path, lines, Encoding.UTF8);
                Console.WriteLine($"Збережено записів: {items.Count}. Файл: {path}");
            }
            catch (UnauthorizedAccessException)
            { Console.WriteLine("Немає прав на запис у файл даних. Зміни не збережено."); }
            catch (IOException ex)
            { Console.WriteLine($"Помилка запису: {ex.Message}"); }
        }

        public void Load()
        {
            items.Clear();
            if (!File.Exists(path))
            {
                Console.WriteLine("Файл даних не знайдено — починаємо з порожнього журналу.");
                return;
            }

            try
            {
                string[] lines = File.ReadAllLines(path, Encoding.UTF8);
                for (int i = 1; i < lines.Length; i++)          // рядок 0 — заголовок
                {
                    if (string.IsNullOrWhiteSpace(lines[i])) continue;
                    var order = Parse(lines[i], i + 1);
                    if (order is not null) items.Add(order);
                }
                Console.WriteLine($"Завантажено записів: {items.Count}.");
            }
            catch (IOException ex)
            { Console.WriteLine($"Помилка читання: {ex.Message}. Журнал порожній."); }
        }

        // Розбір одного рядка. Зіпсований рядок не валить програму:
        // метод повідомляє про нього й повертає null.
        private static RepairOrder? Parse(string line, int lineNumber)
        {
            var ci = CultureInfo.InvariantCulture;
            string[] p = line.Split(';');

            try
            {
                if (p.Length < 9) throw new FormatException("замало стовпців");

                // Перший стовпець вирішує, який саме клас-нащадок відтворити.
                RepairOrder order = p[0] switch
                {
                    "Гарантійний" => new WarrantyRepair
                        { WarrantyUntil = DateTime.ParseExact(p[8], "yyyy-MM-dd", ci) },
                    "Платний" => new PaidRepair
                        { PartsCost = decimal.Parse(p[8], ci), LaborCost = decimal.Parse(p[9], ci) },
                    "Діагностика" => new Diagnostics
                        { FixedFee = decimal.Parse(p[8], ci) },
                    _ => throw new FormatException($"невідомий тип «{p[0]}»")
                };

                order.Id = int.Parse(p[1], ci);
                order.OwnerName = p[2];
                order.Brand = p[3];
                order.Model = p[4];
                order.ReceivedDate = DateTime.ParseExact(p[5], "yyyy-MM-dd", ci);
                order.RepairCost = decimal.Parse(p[6], ci);
                order.IsDone = p[7] == "1";
                return order;
            }
            catch (Exception ex) when (ex is FormatException or IndexOutOfRangeException or ArgumentException)
            {
                Console.WriteLine($"Рядок {lineNumber} пропущено: {ex.Message}");
                return null;
            }
        }
    }
}
```

**Файл `Program.cs`** — меню; список тепер захований у сховищі.

```csharp
using System;
using System.Collections.Generic;
using System.Text;

namespace ServiceCenter
{
    internal class Program
    {
        // Тип змінної — інтерфейс. Program не знає, що дані лежать саме в CSV.
        private static readonly IRepository<RepairOrder> repo = new CsvRepository("orders.csv");

        static void Main(string[] args)
        {
            Console.OutputEncoding = Encoding.UTF8;
            repo.Load();

            bool running = true;
            while (running)
            {
                Console.WriteLine("\n=== Сервісний центр: журнал заявок ===");
                Console.WriteLine("1 — додати заявку\n2 — показати всі\n3 — знайти за номером\n" +
                    "4 — видалити заявку\n5 — упорядкувати за датою прийому\n" +
                    "6 — упорядкувати за сумою (спадання)\n0 — зберегти й вийти");
                Console.Write("Ваш вибір: ");

                switch (Console.ReadLine())
                {
                    case "1": AddOrder(); break;
                    case "2": ShowAll(repo.GetAll()); break;
                    case "3": FindById(); break;
                    case "4": RemoveById(); break;
                    case "5": ShowSortedNatural(); break;
                    case "6": ShowSortedByCost(); break;
                    case "0": repo.Save(); running = false; break;
                    default: Console.WriteLine("Немає такого пункту меню."); break;
                }
            }
        }

        // Методи AddOrder, ShowAll, FindById і RemoveById перенесено з ЛР14 майже дослівно:
        // змінився лише один рядок у кожному — замість звертання до списку orders тепер
        // викликається метод сховища repo.Add / repo.GetAll / repo.GetById / repo.Remove.
        // ShowAll у циклі виводить кожен запис (ToString()) і підсумовує GetTotal().

        // Природний порядок: Sort() без параметрів звертається до CompareTo().
        private static void ShowSortedNatural()
        {
            var list = repo.GetAll();
            list.Sort();
            Console.WriteLine("-- за датою прийому --");
            ShowAll(list);
        }

        // Альтернативний порядок: той самий Sort(), але з переданим IComparer.
        private static void ShowSortedByCost()
        {
            var list = repo.GetAll();
            list.Sort(new CostDescendingComparer());
            Console.WriteLine("-- за сумою до сплати --");
            ShowAll(list);
        }

    }
}
```

**Перший запуск** (файлу даних ще немає; сьогодні 16.09.2025). Додано три заявки, потім виконано вихід із збереженням.

**Вивід:**

```
Файл даних не знайдено — починаємо з порожнього журналу.

=== Сервісний центр: журнал заявок ===
1 — додати заявку
2 — показати всі
3 — знайти за номером
4 — видалити заявку
5 — упорядкувати за датою прийому
6 — упорядкувати за сумою (спадання)
0 — зберегти й вийти
Ваш вибір: 1
Різновид: 1 — гарантійний, 2 — платний, 3 — діагностика
Ваш вибір: 2
Вартість запчастин: 1450
Вартість роботи: 800
Власник: Мельник Ігор
Марка: Lenovo
Модель: IdeaPad 3
Дата прийому (дд.мм.рррр): 05.09.2025
Попередня оцінка: 2000
Додано заявку №1.
... (так само додано гарантійну заявку №2 і діагностику №3)
Ваш вибір: 0
Збережено записів: 3. Файл: /home/student/Lab15/data/orders.csv
```

Уміст файлу `data/orders.csv`:

```
Тип;Id;Власник;Марка;Модель;Прийнято;Оцінка;Виконано;Додатково
Платний;1;Мельник Ігор;Lenovo;IdeaPad 3;2025-09-05;2000;0;1450;800
Гарантійний;2;Ткаченко Оксана;ASUS;VivoBook 15;2025-09-01;0;1;2026-03-01
Діагностика;3;Бойко Павло;HP;Pavilion 14;2025-09-12;350;0;350
```

**Другий запуск** — програма піднімає дані з файлу й показує обидва порядки сортування.

**Вивід:**

```
Завантажено записів: 3.

Ваш вибір: 5
-- за датою прийому --
№2   Гарантійний  Ткаченко Оксана  ASUS VivoBook 15    прийнято 01.09.2025 (15 дн.) до сплати     0,00 грн  [виконано]
№1   Платний      Мельник Ігор     Lenovo IdeaPad 3    прийнято 05.09.2025 (11 дн.) до сплати  2250,00 грн  [у роботі]
№3   Діагностика  Бойко Павло      HP   Pavilion 14    прийнято 12.09.2025 ( 4 дн.) до сплати   350,00 грн  [у роботі]
Разом заявок: 3, до сплати: 2600,00 грн
Ваш вибір: 6
-- за сумою до сплати --
№1   Платний      Мельник Ігор     Lenovo IdeaPad 3    прийнято 05.09.2025 (11 дн.) до сплати  2250,00 грн  [у роботі]
№3   Діагностика  Бойко Павло      HP   Pavilion 14    прийнято 12.09.2025 ( 4 дн.) до сплати   350,00 грн  [у роботі]
№2   Гарантійний  Ткаченко Оксана  ASUS VivoBook 15    прийнято 01.09.2025 (15 дн.) до сплати     0,00 грн  [виконано]
```

**Перевірка стійкості.** У файл навмисно вписано зіпсований рядок `Платний;4;Сидір;Acer;Aspire;2025-13-40;abc;0;1;2` і рядок з неіснуючим типом `Ремонт;5;...`.

**Вивід:**

```
Рядок 5 пропущено: The DateTime represented by the string '2025-13-40' is not supported...
Рядок 6 пропущено: невідомий тип «Ремонт»
Завантажено записів: 3.
```

Решта записів прочиталася, програма не впала.

## Хід роботи

1. Відкрийте папку свого проєкту з ЛР14 і переконайтеся, що він збирається командою `dotnet build` без помилок. Створіть гілку або просто зробіть коміт поточного стану, щоб мати куди відкотитися.
2. Додайте модифікатор `abstract` до оголошення базового класу й перетворіть `virtual`-метод на `abstract`: приберіть тіло, поставте крапку з комою. Зберіть проєкт. Компілятор покаже всі місця, де залишився `new БазовийКлас(...)` і де нащадок не має `override`, — виправте їх.
3. Додайте в базовий клас абстрактну властивість `Kind` (назва різновиду рядком) і реалізуйте її в кожному нащадкові. Використайте її в `ToString()` замість жорстко вписаних назв.
4. Оголосіть у базовому класі реалізацію `IComparable<ВашКлас>`: додайте інтерфейс у список після двокрапки й напишіть `CompareTo`. Оберіть змістовний природний порядок (за датою, за номером, за назвою) і поясніть вибір у звіті. Перевірте роботу `Sort()` без параметрів.
5. Створіть окремий клас-порівнювач, що реалізує `IComparer<ВашКлас>` і задає **інший** порядок — за числовим полем, за спаданням. Додайте в меню два окремі пункти сортування.
6. Створіть файли `IHasId.cs` та `IRepository.cs` (один тип — один файл): оголосіть інтерфейс `IHasId` і узагальнений `IRepository<T>` з обмеженням `where T : class, IHasId` та шістьма членами (`Add`, `GetAll`, `GetById`, `Remove`, `Save`, `Load`). Додайте `IHasId` до списку інтерфейсів базового класу.
7. Реалізуйте клас `CsvRepository`, який тримає `List<ВашКлас>` у приватному полі, будує шлях через `Path.Combine` до папки `data` і вміє зберігати та завантажувати записи в UTF-8. Числа й дати перетворюйте з `CultureInfo.InvariantCulture`. Кожну файлову операцію обгорніть у `try/catch`, а зіпсований рядок пропускайте з повідомленням про його номер.
8. Перепишіть `Program`: приберіть звідти список, оголосіть поле типу `IRepository<ВашКлас>`, викличте `Load()` на початку й `Save()` перед виходом. Переконайтеся, що жоден метод меню більше не звертається до `List` напряму.
9. Перевірте роботу застосунку на трьох сценаріях: файлу немає; файл коректний; у файл вручну вписано зіпсований рядок і рядок з невідомим типом запису. Зафіксуйте вивід кожного сценарію для звіту.
10. Створіть `.gitignore` (`dotnet new gitignore`) і зробіть коміт із повідомленням `Лабораторна 15: абстрактний клас, IComparable, збереження у CSV`. Файл із даними додайте до репозиторію, папки `bin` і `obj` — ні.

## Завдання за вашою темою

Доопрацюйте свій наскрізний проєкт (тема — за номером у списку групи) так, щоб він відповідав усім наведеним нижче вимогам. Приклад виконання зроблено на демонстраційній темі викладача, у вашій темі змінюються назви класів, полів і зміст обчислень — структура лишається тією самою.

1. **Базовий клас вашої сутності оголошено `abstract`.** У звіті одним абзацом поясніть, чому створити «запис узагалі» у вашій предметній області безглуздо.
2. **Щонайменше один метод базового класу оголошено `abstract`** і перевизначено в усіх нащадках. Це має бути метод, значення якого справді залежить від різновиду запису (сума, тривалість, підсумковий бал, обсяг, вартість зберігання).
3. **Додано абстрактну властивість-ознаку різновиду** (рядок або окремий метод), яка використовується у виводі й у файлі даних.
4. **Реалізовано `IComparable<T>`** з осмисленим природним порядком. Для тем із датою природним порядком беріть дату; для тем із рейтингом або оцінкою — відповідне число; для довідникових тем — назву за алфавітом. Обов'язково опрацюйте випадок `other is null`.
5. **Реалізовано окремий клас-порівнювач `IComparer<T>`** для альтернативного порядку (за іншим полем і в протилежному напрямку).
6. **Оголошено власні інтерфейси `IHasId` та `IRepository<T>`** рівно з тими шістьма членами, що в прикладі. Інтерфейс має лежати в окремому файлі.
7. **Написано клас-реалізацію `CsvRepository`**, яка зберігає всі записи у файл `data/*.csv` і читає їх під час запуску. Формат рядка має містити ознаку різновиду, щоб під час читання можна було відтворити правильний клас-нащадок.
8. **`Program` працює лише через змінну типу інтерфейсу.** Рядок `IRepository<ВашКлас> repo = new CsvRepository("...");` має бути єдиним місцем у програмі, де згадано конкретний клас сховища.
9. **Меню доповнено двома пунктами сортування** — за природним порядком і за порівнювачем; застосунок не падає за відсутності файлу, за порожнього файлу, за зіпсованого рядка й за невідомого типу запису.

Мінімальний обсяг даних для демонстрації — **вісім записів**, серед яких є всі різновиди з вашої ієрархії.

## Додаткове завдання (на вищу оцінку)

Додайте до проєкту **другу реалізацію того самого інтерфейсу** — клас `MemoryRepository`, який тримає записи лише в пам'яті та нічого не пише на диск (методи `Save` і `Load` виводять повідомлення й нічого більше не роблять).

Доповніть застосунок ключем командного рядка: якщо програму запущено як `dotnet run -- --memory`, використовується `MemoryRepository`, інакше — `CsvRepository`. Аргументи командного рядка приходять у параметр `args` методу `Main`:

```csharp
bool useMemory = args.Length > 0 && args[0] == "--memory";
IRepository<RepairOrder> repo = useMemory ? new MemoryRepository()
                                          : new CsvRepository("orders.csv");
// ... решта коду не змінюється жодним символом
```

У звіті поясніть, скільки рядків коду довелося змінити поза класом сховища, і сформулюйте, який саме виграш дало те, що `Program` залежав від інтерфейсу, а не від класу. Додатково реалізуйте в `CsvRepository` створення резервної копії: перед записом файл, якщо він існує, копіюється в `orders_backup.csv` методом `File.Copy` з параметром перезапису.

## Контрольні питання

1. Що таке абстрактний клас і чим він відрізняється від звичайного? Чи може абстрактний клас мати конструктор, і якщо так, то хто його викликає?
2. Чим абстрактний метод відрізняється від віртуального? Наведіть із власного проєкту приклад методу, для якого доречний саме `abstract`, і приклад, для якого доречний `virtual`.
3. Що станеться під час компіляції, якщо нащадок не перевизначить абстрактний метод? А якщо не перевизначить віртуальний? Що робить `List.Sort()` без параметрів, якщо елементи не реалізують `IComparable<T>`, і коли ви це помітите?
4. Що таке інтерфейс? Чому його члени не мають модифікаторів доступу й тіл?
5. Чому в C# клас може мати лише один базовий клас, але скільки завгодно інтерфейсів? Яку задачу це вирішує?
6. Коли слід обирати абстрактний клас, а коли інтерфейс? Дайте відповідь у термінах «є різновидом» і «уміє».
7. Який контракт методу `CompareTo`: що означають від'ємне значення, нуль і додатне? Як переписати `CompareTo`, щоб отримати зворотний порядок?
8. Чим `IComparable<T>` відрізняється від `IComparer<T>`? Навіщо потрібен другий, якщо є перший?
9. Навіщо `Program` оголошує змінну типу `IRepository<T>`, а не типу `CsvRepository`? Що саме стало простішим завдяки цьому в додатковому завданні?

## Зміст звіту

1. Титульна сторінка: назва закладу, дисципліна, номер і тема роботи, група, прізвище та ім'я студента, номер і назва теми проєкту, прізвище викладача.
2. Мета роботи.
3. Назва теми проєкту й короткий опис головної сутності та її різновидів.
4. Схема ієрархії класів після цієї роботи з позначенням абстрактних членів і реалізованих інтерфейсів (ASCII-схема або креслення від руки).
5. Обґрунтування: чому базовий клас зроблено абстрактним і чому саме обраний метод став абстрактним.
6. Опис природного порядку сортування (який `CompareTo`) та альтернативного (який `IComparer`) із поясненням вибору.
7. Лістинги файлів: контрактів, базового класу, одного з нащадків, класу-порівнювача, сховища, зміненої частини `Program`.
8. Уміст згенерованого CSV-файлу (перші 8–10 рядків) і вивід програми для трьох сценаріїв: перший запуск без файлу, повторний запуск із завантаженням, запуск із зіпсованим рядком у файлі.
9. Таблиця тестування: дія — очікуваний результат — фактичний результат.
10. Відповіді на 3 контрольні питання, номери яких вказує викладач, і висновок на 3–5 речень про те, що змінилося в проєкті після появи сховища.
11. Посилання на репозиторій Git і скріншот або текстовий вивід `git log --oneline` з комітом `Лабораторна 15: абстрактний клас, IComparable, збереження у CSV`.

## Критерії оцінювання

| Бали | Критерій |
|---|---|
| 6 | Виконано всі десять вимог розділу «Завдання за вашою темою». Базовий клас абстрактний, абстрактний метод перевизначено в усіх нащадках, реалізовано `IComparable<T>` і окремий `IComparer<T>`, оголошено власні `IHasId` та `IRepository<T>`, `Program` залежить лише від інтерфейсу. Дані коректно зберігаються й завантажуються, зіпсовані рядки пропускаються без падіння. Виконано додаткове завдання. Звіт повний, студент вільно пояснює будь-який фрагмент коду й різницю між `abstract` та `virtual`. Коміт у Git зроблено із зазначеним повідомленням. |
| 5 | Усі основні вимоги виконано, застосунок зберігає й читає дані, сортування працює в обох порядках. Дрібні недоліки: не опрацьовано якийсь граничний випадок (порожній файл або `other is null`), або `Program` подекуди звертається до конкретного класу сховища. Додаткове завдання не виконано. Звіт повний. |
| 4 | Абстрактний клас і абстрактний метод реалізовано правильно, `IComparable<T>` працює. Сховище зроблено, але без інтерфейсу `IRepository<T>` або без класу-порівнювача. Числа й дати пишуться в поточній культурі, через що файл читається нестабільно. Обробку помилок реалізовано частково. Звіт містить усі розділи, але пояснення поверхові. |
| 3 | Базовий клас зроблено абстрактним, але збереження у файл не працює або втрачає різновид запису (усі записи після завантаження стають одного типу). `CompareTo` реалізовано з помилкою в порядку або без перевірки на `null`. Прогалини студент пояснити не може. |
| 2 | Виконано лише позначення класу як `abstract` і формальне додавання інтерфейсу; `Sort()` не працює або падає, файл не створюється. Звіт неповний: бракує виводу програми або вмісту CSV-файлу. |
| 0 | Роботу не виконано, проєкт не збирається, здано чужий код або студент не може пояснити жодного фрагмента програми. Коміт у Git відсутній. |
