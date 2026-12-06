
# Лабораторная работа №5.Объектно-ориентированное программирование (ООП) в приложении с оконным интерфейсом

## Цель работы
изучить основы объектно-ориентированного программирования в Python (классы,инкапсуляция, наследование, полиморфизм) и получить практические навыки разработки настольного приложения с графическим интерфейсом на библиотеке Tkinter для моделирования и контроля
мехатронного объекта.

## Краткие теоретические сведения
1.1. Классы и объекты
Класс описывает шаблон объекта: набор данных (атрибутов) и операций над ними (методов). Объект (экземпляр) создаётся вызовом класса. Метод __init__ вызывается при создании объекта и задаёт начальное состояние; первый параметр методов (self) — ссылка на текущий объект.Специальные методы __str__ и __repr__ задают строковое представление объекта (для print() и отладки).

1.2. Инкапсуляция
Инкапсуляция — сокрытие внутреннего состояния объекта и доступ к нему через контролируемый интерфейс. Атрибуты с префиксом _ считаются защищёнными (договорённость), с префиксом __ — приватными (имя искажается интерпретатором). Для проверки значений при присваивании используют свойства (@property):

1.3. Наследование и полиморфизм
Наследование позволяет создать класс-потомок, расширяющий или изменяющий поведение базового класса. Обращение к базовому классу выполняется через super().Полиморфизм — возможность работать с объектами разных классов через единый интерфейс: код вызывает метод energy_rate(), а конкретная реализация выбирается по типу объекта. Базовый класс,
задающий только интерфейс, можно оформить через модуль abc (ABC, @abstractmethod).

1.4. Оконный интерфейс на Tkinter
Tkinter входит в стандартную библиотеку Python. Приложение строится из окна (tk.Tk), виджетов и обработчиков событий. Выполнение программы определяется событиями (нажатие кнопки, перемещение ползунка, таймер), а не последовательным кодом главный цикл mainloop() ожидает события и вызывает обработчики.

Размещение виджетов: pack(), grid(row, column). Связанные переменные StringVar, DoubleVar,IntVar автоматически обновляют виджеты при изменении значения (var.set(...)). Периодические действия (имитация времени) организуются методом after(мс, функция); цикл while с time.sleep()
в обработчике недопустим — он «замораживает» окно. Диалоги ошибок и предупреждений — messagebox.showerror(), messagebox.showwarning(). Привязка событий: widget.bind("<Button-1>", handler).

Принцип проектирования: логика предметной области (классы модели) не должна зависеть от виджетов. Окно приложения — отдельный класс-наследник tk.Tk, который хранит ссылку на объект модели, передаёт ему команды и отображает его состояние. Это позволяет тестировать модель без интерфейса.

## Задание вариант 4
Разработать приложение «Конвейерная линия»**:
Классы модели: `Item` (масса, тип), `Conveyor` (скорость, очередь деталей), `SortingConveyor` (потомок, отбраковка по массе).

Окно приложения: кнопки «Добавить деталь», «Старт/Стоп», счётчики принятых и отбракованных деталей, анимация движения деталей на `Canvas`.

## Диаграмма классов

```mermaid
classDiagram
    class Item {
        -float _mass
        +str item_type
        +float position
        +bool rejected
        +mass() float
        +__str__() str
    }

    class Conveyor {
        +float length
        +float max_speed
        -float _speed
        +list items
        +int accepted_count
        +speed() float
        +add_item(item)
        +process_item(item)
        +step(dt)
        +reset()
        +__str__() str
    }

    class SortingConveyor {
        +float min_mass
        +float max_mass
        +int rejected_count
        +float sensor_pos
        +process_item(item)
        +step(dt)
        +reset()
    }

    class ConveyorApp {
        +SortingConveyor conveyor
        +bool running
        +Canvas canvas
        -_build_widgets()
        -_on_add_item()
        -_on_toggle()
        -_tick()
        -_redraw()
    }

    Conveyor o-- Item : очередь деталей
    Conveyor <|-- SortingConveyor : наследование
    ConveyorApp --> SortingConveyor : управление
```

## Макет окна и используемые виджеты
Общий вид главного окна приложения при запуске показан на рисунке ниже:
<img width="621" height="494" alt="image" src="https://github.com/user-attachments/assets/86941a99-9dfa-434a-a60c-7c72c491c6e3" />



**Виджеты:**
* `tk.Canvas` — анимация ленты, весов и движения деталей.
* `ttk.LabelFrame` — рамки для группировки элементов управления.
* `ttk.Label` — подписи полей и строка статистики.
* `ttk.Entry` — ввод массы детали.
* `ttk.Combobox` — выбор типа детали из списка.
* `ttk.Scale` — ползунок регулировки скорости ленты.
* `ttk.Button` — кнопки управления запуском, добавлением и сбросом.

## Листинг программы

```
import random
import tkinter as tk
from tkinter import ttk, messagebox


class Item:
    """Модель детали на конвейере."""

    def __init__(self, mass, item_type="Стандарт"):
        self.mass = mass  # использование сеттера для валидации
        self.item_type = item_type
        self.position = 0.0  # координата X вдоль конвейера (от 0.0 до length)
        self.rejected = False  # флаг отбраковки

    @property
    def mass(self):
        return self._mass

    @mass.setter
    def mass(self, value):
        if value <= 0:
            raise ValueError("Масса детали должна быть положительным числом!")
        self._mass = float(value)

    def __str__(self):
        status = "БРАК" if self.rejected else "НОРМА"
        return f"Деталь [{self.item_type}, {self.mass:.2f} кг, x={self.position:.1f} м, {status}]"


class Conveyor:
    """Базовый класс конвейерной линии."""

    def __init__(self, length=10.0, max_speed=2.0):
        self.length = length
        self.max_speed = max_speed
        self._speed = 1.0
        self.items = []  # очередь деталей на ленте
        self.accepted_count = 0

    @property
    def speed(self):
        return self._speed

    @speed.setter
    def speed(self, value):
        if not 0.0 <= value <= self.max_speed:
            raise ValueError(f"Скорость должна быть в диапазоне 0...{self.max_speed} м/с")
        self._speed = float(value)

    def add_item(self, item):
        """Добавление новой детали в начало ленты."""
        self.items.append(item)

    def process_item(self, item):
        """Обработка детали на ленте (переопределяется в потомках)."""
        pass

    def step(self, dt=0.05):
        """Шаг моделирования движения ленты."""
        remaining_items = []
        for item in self.items:
            item.position += self._speed * dt
            self.process_item(item)

            # Если деталь доехала до конца конвейера
            if item.position >= self.length:
                self.accepted_count += 1
            else:
                remaining_items.append(item)
        self.items = remaining_items

    def reset(self):
        """Сброс состояния конвейера."""
        self.items.clear()
        self.accepted_count = 0

    def __str__(self):
        return f"Конвейер (v={self._speed:.1f} м/с, деталей на ленте: {len(self.items)})"


class SortingConveyor(Conveyor):
    """Сортирующий конвейер с отбраковкой деталей по массе."""

    def __init__(self, length=10.0, max_speed=2.0, min_mass=1.0, max_mass=5.0):
        super().__init__(length, max_speed)
        self.min_mass = min_mass
        self.max_mass = max_mass
        self.rejected_count = 0
        self.sensor_pos = length * 0.5  # датчик контроля стоит посередине ленты

    def process_item(self, item):
        """Полиморфный метод: проверка массы при прохождении датчика."""
        if not item.rejected and item.position >= self.sensor_pos:
            if not (self.min_mass <= item.mass <= self.max_mass):
                item.rejected = True

    def step(self, dt=0.05):
        """Переопределённый шаг: отбракованные детали сбрасываются после датчика."""
        super().step(dt)
        active_items = []
        for item in self.items:
            if item.rejected and item.position >= self.sensor_pos + 0.5:
                self.rejected_count += 1
            else:
                active_items.append(item)
        self.items = active_items

    def reset(self):
        super().reset()
        self.rejected_count = 0


class ConveyorApp(tk.Tk):
    """Графический интерфейс управления конвейерной линией."""

    WIDTH = 600
    HEIGHT = 250
    DT = 0.05

    def __init__(self, conveyor):
        super().__init__()
        self.title("Управление сортирующим конвейером (Вариант 4)")
        self.resizable(False, False)
        self.conveyor = conveyor
        self.running = False

        # Переменные интерфейса
        self.mass_var = tk.StringVar(value="2.5")
        self.type_var = tk.StringVar(value="Корпус")
        self.speed_var = tk.DoubleVar(value=self.conveyor.speed)
        self.stats_var = tk.StringVar()

        self._build_widgets()
        self._redraw()
        self.after(int(self.DT * 1000), self._tick)

    def _build_widgets(self):
        # Холст для анимации
        self.canvas = tk.Canvas(self, width=self.WIDTH, height=self.HEIGHT, bg="#f4f4f9")
        self.canvas.grid(row=0, column=0, columnspan=2, padx=10, pady=10)

        # Панель добавления деталей
        add_frame = ttk.LabelFrame(self, text="Параметры новой детали")
        add_frame.grid(row=1, column=0, sticky="nsew", padx=10, pady=5)

        ttk.Label(add_frame, text="Масса (кг):").grid(row=0, column=0, padx=5, pady=5, sticky="w")
        ttk.Entry(add_frame, textvariable=self.mass_var, width=10).grid(row=0, column=1, padx=5, pady=5)

        ttk.Label(add_frame, text="Тип детали:").grid(row=1, column=0, padx=5, pady=5, sticky="w")
        ttk.Combobox(
            add_frame,
            textvariable=self.type_var,
            values=["Корпус", "Вал", "Шестерня", "Плата"],
            state="readonly",
            width=12
        ).grid(row=1, column=1, padx=5, pady=5)

        ttk.Button(add_frame, text="Добавить деталь", command=self._on_add_item).grid(
            row=2, column=0, columnspan=2, pady=5, sticky="ew", padx=5
        )
        ttk.Button(add_frame, text="Случайная деталь", command=self._on_add_random).grid(
            row=3, column=0, columnspan=2, pady=2, sticky="ew", padx=5
        )

        # Панель управления конвейером
        ctrl_frame = ttk.LabelFrame(self, text="Управление линией")
        ctrl_frame.grid(row=1, column=1, sticky="nsew", padx=10, pady=5)

        ttk.Label(ctrl_frame, text="Скорость ленты (м/с):").pack(anchor="w", padx=5, pady=(5, 0))
        ttk.Scale(
            ctrl_frame,
            from_=0.2,
            to=self.conveyor.max_speed,
            variable=self.speed_var,
            command=self._on_speed_change
        ).pack(fill="x", padx=5, pady=5)

        self.btn_toggle = ttk.Button(ctrl_frame, text="Старт", command=self._on_toggle)
        self.btn_toggle.pack(fill="x", padx=5, pady=3)

        ttk.Button(ctrl_frame, text="Сброс счётчиков", command=self._on_reset).pack(fill="x", padx=5, pady=3)

        # Строка статистики
        ttk.Label(self, textvariable=self.stats_var, font=("Arial", 10, "bold")).grid(
            row=2, column=0, columnspan=2, pady=8
        )

    # Обработчики событий 
    def _on_add_item(self):
        try:
            mass = float(self.mass_var.get().replace(",", "."))
            item = Item(mass=mass, item_type=self.type_var.get())
            self.conveyor.add_item(item)
            self._redraw()
        except ValueError as err:
            messagebox.showerror("Ошибка ввода", f"Некорректная масса детали:\n{err}")

    def _on_add_random(self):
        mass = round(random.uniform(0.3, 6.5), 2)
        item_type = random.choice(["Корпус", "Вал", "Шестерня", "Плата"])
        self.mass_var.set(str(mass))
        self.type_var.set(item_type)
        self._on_add_item()

    def _on_speed_change(self, val):
        try:
            self.conveyor.speed = float(val)
        except ValueError as err:
            messagebox.showerror("Ошибка скорости", str(err))

    def _on_toggle(self):
        self.running = not self.running
        self.btn_toggle.config(text="Пауза" if self.running else "Старт")

    def _on_reset(self):
        self.running = False
        self.btn_toggle.config(text="Старт")
        self.conveyor.reset()
        self._redraw()

    def _tick(self):
        if self.running:
            self.conveyor.step(self.DT)
            self._redraw()
        self.after(int(self.DT * 1000), self._tick)

    # Отрисовка 
    def _redraw(self):
        cv = self.canvas
        cv.delete("all")

        margin = 40
        belt_y = 130
        belt_w = self.WIDTH - 2 * margin

        # Лента конвейера
        cv.create_rectangle(margin, belt_y, self.WIDTH - margin, belt_y + 20, fill="#555", outline="black")
        cv.create_oval(margin - 10, belt_y, margin + 10, belt_y + 20, fill="#333")
        cv.create_oval(self.WIDTH - margin - 10, belt_y, self.WIDTH - margin + 10, belt_y + 20, fill="#333")

        # Датчик взвешивания (посередине)
        sensor_x = margin + (self.conveyor.sensor_pos / self.conveyor.length) * belt_w
        cv.create_line(sensor_x, 40, sensor_x, belt_y, fill="red", dash=(4, 2), width=2)
        cv.create_rectangle(sensor_x - 35, 20, sensor_x + 35, 45, fill="#ffcccc", outline="red")
        cv.create_text(
            sensor_x, 32,
            text=f"Весы {self.conveyor.min_mass}-{self.conveyor.max_mass} кг",
            font=("Arial", 8)
        )

        # Бункеры
        cv.create_text(self.WIDTH - margin, belt_y + 45, text="Принято ➔", fill="green", font=("Arial", 9, "bold"))
        cv.create_text(sensor_x + 25, belt_y + 65, text="⬇ Сброс брака", fill="red", font=("Arial", 9, "bold"))

        # Отрисовка деталей
        for item in self.conveyor.items:
            x = margin + (item.position / self.conveyor.length) * belt_w
            y = belt_y - 25 if not item.rejected else belt_y + 25
            color = "#ff6b6b" if item.rejected else "#4ecdc4"

            cv.create_rectangle(x - 18, y, x + 18, y + 25, fill=color, outline="black")
            cv.create_text(x, y + 12, text=f"{item.mass:.1f}", font=("Arial", 8, "bold"))

        # Обновление статистики
        self.stats_var.set(
            f"На ленте: {len(self.conveyor.items)}  |  "
            f"Принято (норма): {self.conveyor.accepted_count}  |  "
            f"Отбраковано: {self.conveyor.rejected_count}"
        )


def main():
    # Создаём сортирующий конвейер (норма массы от 1.0 до 5.0 кг)
    conveyor = SortingConveyor(length=10.0, max_speed=3.0, min_mass=1.0, max_mass=5.0)
    app = ConveyorApp(conveyor)
    app.mainloop()


if __name__ == "__main__":
    main()

```

## Результаты работы

### Штатный режим 
Детали с массой от `1.0` до `5.0` кг (бирюзовые) проходят весы и попадают в бункер принятых. Детали вне диапазона (красные) отбраковываются после датчика.

<img width="623" height="495" alt="image" src="https://github.com/user-attachments/assets/8c728526-4f87-4f56-928d-ae60449b23d6" />


### Граничный сценарий 
При попытке ввести отрицательное значение массы или текст срабатывает проверка в сеттере `Item.mass`, перехватывается исключение `ValueError` и выводится диалоговое окно.

<img width="371" height="150" alt="image" src="https://github.com/user-attachments/assets/d7c2d619-b549-4382-990c-bb5b2c844f63" />

## Выводы
В ходе работы изучены принципы ООП в Python:
* **Инкапсуляция** реализована через свойства `@property` с проверкой допустимых значений массы и скорости.
* **Наследование и полиморфизм** применены при создании класса `SortingConveyor` от `Conveyor` с переопределением методов обработки и шага движения через `super()`.
* Логика модели отделена от интерфейса `Tkinter`, а периодическое обновление кадров реализовано без блокировки окна через таймер `after()`.

