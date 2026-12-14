---
sidebar_label: Таблиця й збереження у файл
sidebar_position: 1
---

# Виведення даних у таблицю. Збереження у файл

*Розділ 6. Графічний інтерфейс користувача (Windows Forms) · 2 години лекції*

`ListBox` показує по одному рядку тексту на запис. Запис про книгу має назву,
автора, рік і ціну, і склеювати їх в один рядок незручно, а вирівняти стовпці
майже неможливо. Для набору записів краще підходить таблиця.

Крім того, записи треба зберігати у файл, щоб вони не зникали після закриття
програми, і вміти завантажити їх назад.

## Елемент `DataGridView`

`DataGridView` - таблиця зі стовпцями, рядками й заголовками. Для користувача
вона схожа на аркуш Excel.

```text
┌──────────────────────────┬──────────────┬──────┬────────┐
│ Назва                    │ Автор        │  Рік │   Ціна │
├──────────────────────────┼──────────────┼──────┼────────┤
│ Кобзар                   │ Шевченко     │ 1840 │ 250,00 │
│▶Тіні забутих предків     │ Коцюбинський │ 1911 │ 180,50 │
│ Intermezzo               │ Коцюбинський │ 1908 │  95,00 │
└──────────────────────────┴──────────────┴──────┴────────┘
```

### Налаштування

Якщо користувач лише переглядає дані в таблиці, а редагує через окреме вікно
(тема 28), знадобляться такі властивості:

| Властивість | Значення | Навіщо |
|---|---|---|
| `ReadOnly` | `true` | не редагувати прямо в клітинках |
| `AllowUserToAddRows` | `false` | прибрати порожній рядок унизу |
| `AllowUserToDeleteRows` | `false` | видаляти лише кнопкою з підтвердженням |
| `SelectionMode` | `FullRowSelect` | клацання виділяє весь рядок |
| `MultiSelect` | `false` | вибраним може бути лише один рядок |
| `AutoSizeColumnsMode` | `Fill` | стовпці заповнюють усю ширину |
| `Dock` | `Fill` | таблиця займає вільне місце форми |

### Стовпці

Стовпці можна задати в конструкторі (**Edit Columns…**) або в коді:

```csharp
private void SetupGrid()
{
    gridBooks.Columns.Add("Title", "Назва");
    gridBooks.Columns.Add("Author", "Автор");
    gridBooks.Columns.Add("Year", "Рік");
    gridBooks.Columns.Add("Price", "Ціна");

    gridBooks.Columns["Year"].DefaultCellStyle.Alignment =
        DataGridViewContentAlignment.MiddleRight;
    gridBooks.Columns["Price"].DefaultCellStyle.Alignment =
        DataGridViewContentAlignment.MiddleRight;
    gridBooks.Columns["Price"].DefaultCellStyle.Format = "N2";
    gridBooks.Columns["Title"].FillWeight = 200;     // удвічі ширший за інші
}
```

Числа вирівнюють праворуч, щоб розряди стояли один під одним, а текст ліворуч.
Формат `N2` дає два знаки після коми й пробіли між тисячами.

## Заповнення зі списку

Дані зберігаються у списку (тема 21), а таблиця їх лише показує. Після кожної
зміни таблицю заповнюють заново:

```csharp
using Book = (string Title, string Author, int Year, decimal Price);

public partial class MainForm : Form
{
    private List<Book> books = new List<Book>();

    private void RefreshGrid()
    {
        gridBooks.Rows.Clear();

        foreach (Book b in books)
        {
            gridBooks.Rows.Add(b.Title, b.Author, b.Year, b.Price);
        }

        statusLabel.Text = $"Записів: {books.Count}";
    }
}
```

Аргументи `Rows.Add` передають у тому ж порядку, що й стовпці.

:::note[Чому не редагувати таблицю напряму]
Якщо зберігати дані в самій таблиці, то для збереження у файл, статистики чи
пошуку доведеться читати їх назад із клітинок і перетворювати рядки на числа.
Простіше домовитися, що дані живуть у списку, а таблиця лише показує їх.
:::

## Вибраний рядок

```csharp
private int SelectedIndex()
{
    if (gridBooks.CurrentRow == null) return -1;
    return gridBooks.CurrentRow.Index;
}
```

Поки таблиця не відсортована й не відфільтрована, номер рядка в таблиці
збігається з номером запису в списку.

### Додавання, редагування, вилучення

```csharp
private void buttonAdd_Click(object sender, EventArgs e)
{
    using EditForm form = new EditForm();
    if (form.ShowDialog() == DialogResult.OK)
    {
        books.Add(form.Result);
        RefreshGrid();
    }
}

private void buttonDelete_Click(object sender, EventArgs e)
{
    int i = SelectedIndex();
    if (i < 0) return;

    if (MessageBox.Show($"Видалити «{books[i].Title}»?", "Підтвердження",
            MessageBoxButtons.YesNo, MessageBoxIcon.Question) == DialogResult.Yes)
    {
        books.RemoveAt(i);
        RefreshGrid();
    }
}
```

Редагують так само, як у темі 28: відкривають `EditForm` з даними `books[i]`,
а після `OK` замінюють `books[i]`.

## Сортування й фільтрування

Сортують і фільтрують список, а потім показують результат у таблиці.

### Сортування

```csharp
private void buttonSortByYear_Click(object sender, EventArgs e)
{
    books.Sort((a, b) => a.Year.CompareTo(b.Year));
    RefreshGrid();
}
```

`Sort` приймає правило порівняння двох записів. Від'ємне число означає, що `a`
має йти раніше, додатне, що `b` раніше, нуль, що записи рівні. `CompareTo`
повертає саме таке число. Як працюють алгоритми сортування всередині, розберемо
в темах 32–33.

### Фільтрування

Фільтр не повинен видаляти записи зі списку, лише ховати їх. Тоді треба пам'ятати,
якому запису відповідає кожен рядок таблиці:

```csharp
private List<int> shown = new List<int>();     // індекси показаних записів

private void RefreshGrid()
{
    gridBooks.Rows.Clear();
    shown.Clear();
    string filter = textBoxFilter.Text.Trim();

    for (int i = 0; i < books.Count; i++)
    {
        if (filter == "" ||
            books[i].Author.Contains(filter, StringComparison.OrdinalIgnoreCase))
        {
            gridBooks.Rows.Add(books[i].Title, books[i].Author, books[i].Year, books[i].Price);
            shown.Add(i);
        }
    }

    statusLabel.Text = $"Показано {shown.Count} з {books.Count}";
}

private int SelectedIndex()
{
    if (gridBooks.CurrentRow == null) return -1;
    return shown[gridBooks.CurrentRow.Index];   // номер у books, а не в таблиці
}
```

Якщо підписати `RefreshGrid` на `TextChanged` поля фільтра, таблиця
оновлюватиметься під час набору.

## Збереження у файл CSV

Формат той самий, що в темі 19: роздільник `;`, перший рядок містить заголовок.

```csharp
static class Storage
{
    public static void Save(string path, List<Book> books)
    {
        List<string> lines = new List<string> { "Назва;Автор;Рік;Ціна" };

        foreach (Book b in books)
        {
            lines.Add($"{b.Title};{b.Author};{b.Year};{b.Price}");
        }

        File.WriteAllLines(path, lines);
    }

    public static List<Book> Load(string path, List<string> errors)
    {
        List<Book> result = new List<Book>();
        string[] lines = File.ReadAllLines(path);

        for (int i = 1; i < lines.Length; i++)
        {
            string[] p = lines[i].Split(';');

            if (p.Length == 4 &&
                int.TryParse(p[2], out int year) &&
                decimal.TryParse(p[3], out decimal price))
            {
                result.Add((p[0], p[1], year, price));
            }
            else
            {
                errors.Add($"Рядок {i + 1}: {lines[i]}");
            }
        }

        return result;
    }
}
```

Статичний клас `Storage` нічого не знає про форму, тому його можна викликати
і з консольної версії програми.

## Обробка помилок файлу

Файлу може не бути, він може бути зайнятий іншою програмою або зіпсований.
Закривати через це застосунок не можна.

```csharp
private void menuOpen_Click(object sender, EventArgs e)
{
    using OpenFileDialog dialog = new OpenFileDialog { Filter = "CSV (*.csv)|*.csv" };
    if (dialog.ShowDialog() != DialogResult.OK) return;

    try
    {
        List<string> errors = new List<string>();
        books = Storage.Load(dialog.FileName, errors);
        RefreshGrid();

        if (errors.Count > 0)
        {
            MessageBox.Show(
                $"Пропущено рядків: {errors.Count}\n" + string.Join("\n", errors.Take(5)),
                "Деякі рядки не прочитано", MessageBoxButtons.OK, MessageBoxIcon.Warning);
        }
    }
    catch (IOException ex)
    {
        MessageBox.Show($"Не вдалося відкрити файл:\n{ex.Message}", "Помилка",
            MessageBoxButtons.OK, MessageBoxIcon.Error);
    }
    catch (UnauthorizedAccessException)
    {
        MessageBox.Show("Немає доступу до файлу.", "Помилка",
            MessageBoxButtons.OK, MessageBoxIcon.Error);
    }
}
```

`errors.Take(5)` показує лише перші п'ять хибних рядків, щоб вікно не розтяглося
на весь екран.

:::tip[Автозавантаження й автозбереження]
У `Load` форми можна завантажувати дані з файлу за замовчуванням, якщо він існує,
а у `FormClosing` пропонувати зберегти зміни. Для цього заведіть поле `bool changed`:
воно стає `true` після кожного додавання, редагування й вилучення і `false` після
збереження.
:::

## Висновок

- `DataGridView` показує записи в таблиці зі стовпцями й заголовками; для перегляду
  вмикають `ReadOnly` і `FullRowSelect`.
- Числа вирівнюють праворуч і форматують (`N2`).
- Дані зберігаються у списку, а таблиця їх показує; після змін її заповнюють заново.
- Сортують і фільтрують список. При фільтрі пам'ятають, якому індексу у списку
  відповідає кожен рядок таблиці.
- Збереження й завантаження CSV виносять в окремий клас, незалежний від форми.
- Помилки читання й запису обробляють через `try` / `catch` і повідомляють про них
  користувачеві; хибні рядки пропускають і перелічують.
