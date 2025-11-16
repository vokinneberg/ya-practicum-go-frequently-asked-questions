---
theme: default
background: /background.jpg
class: text-center
drawings:
  persist: false
transition: slide-left
mdc: true
title: Популярные вопросы про Go
info: |
  <h2>Популярные вопросы про Go</h2>
  <h5 class="font-light">Евгений Гребенников</h5>
---

<div class="text-center text-4xl">
  Популярные вопросы про Go
</div>

<div class="text-center text-2xl">
  Евгений Гребенников
</div>

<div class="abs-br m-6 flex gap-2 items-center">
  <div class="text-center text-xl flex items-center gap-1">
    {{ new Date().toLocaleDateString('ru-RU', { year: 'numeric', month: 'long', day: 'numeric' }) }}
  </div>
  <a href="https://github.com/vokinneberg/ya-practicum-go-distruibuted-systems-workshop" target="_blank" alt="GitHub" title="Open in GitHub"
    class="text-xl slidev-icon-btn opacity-50 !border-none !hover:text-white">
    <carbon-logo-github />
  </a>
</div>

---
layout: two-cols
hideInToc: true
---

## 🤗 Добро пожаловать на вебинар!

Пока мы ожидаем остальных, пожалуйста:

- ✍️ Переименуйтесь в Zoom в формате Имя и Фамилия
- 📹 Если есть возможность, включите Web-камеру

::right::

## План вебинара

<Toc minDepth="1" maxDepth="2" class="text-left" mode="all" />

---
layout: two-cols-header
---

## Неявная реализация интерфейсов


```go
...

// Интерфейс задаёт поведение
type Notifier interface {
  Notify(msg string)
}

// Значение-реализация (value receiver): подходит и для значения, и для указателя
type Email struct{ Address string }
func (e Email) Notify(msg string) {
  fmt.Printf("Email to %s: %s\n", e.Address, msg)
}

// Указательная реализация (pointer receiver): подходит только для *SMS
type SMS struct{ Number string }
func (s *SMS) Notify(msg string) {
  fmt.Printf("SMS to %s: %s\n", s.Number, msg)
}

// Компиляционные проверки: типы неявно удовлетворяют интерфейсу
var _ Notifier = Email{}
var _ Notifier = (*SMS)(nil)

func SendAlert(n Notifier) {
  n.Notify("Service is down!")
}

func main() {
  // Никаких "implements" не требуется — достаточно методов.
  SendAlert(Email{Address: "dev@acme.com"})    // значение
  SendAlert(&SMS{Number: "+123456789"})        // указатель
}

...
```


---

## Nil и интерфейсы

`nil` - это универсальное значение по-умолчанию для типов pointer, slice, map, channel, function, и interface.

```go
  var p *int
  var s []int
  var m map[string]int
  var c chan int
  var f func()
  var i interface{}

  fmt.Println(p == nil, s == nil, m == nil, c == nil, f == nil, i == nil)
  // Output: true true true true true true
```

<v-click>

  Но под капотом interface в Go это пара (type, value):

- Динамический тип (на какой конкретно тип интерфейс ссылается)
- Динамическое значение (актуальные данные)

```go
  var i interface{} = (*int)(nil)
  fmt.Println(i == nil) // false
```

</v-click>

---

## Сравнение структур

Структуры можно сравнивать напрямую (`==`, `!=`), если все их поля сравнимы

```go
type A struct {
  X int
  Y string
}

a := A{1, "hi"}
b := A{1, "hi"}

fmt.Println(a == b) // true
```

и нельзя, если хотя бы одно поле несравнимо: map, slice, function.

```go
type B struct {
    M map[string]int
}

var x, y B
// fmt.Println(x == y) // compile error: comparing uncomparable type
```

Как сравнивать “несравнимые” структуры?

- Ручное сравнение полей
- Использовать `reflect.DeepEqual` (медленно, не для hot path)
- Использовать `cmp.Equal` (google/go-cmp) — лучший выбор для тестов


---

## Сравнение слайсов

Срезы нельзя сравнивать через `==`, кроме проверки на `nil`:

```go
var s1, s2 []int
fmt.Println(s1 == nil) // true
fmt.Println(s1 == s2)  // compile error (сравнение двух срезов)

```

Причина: slice — это структура. Сравнивать срезы поэлементно Go не позволяет автоматически.

Как сравнивать содержимое slice?

- Вручную поэлементно
- Использовать `cmp.Equal` (google/go-cmp) — лучший выбор для тестов
- Использовать `slices.Equal` (Go 1.21+) — лучший вариант


---

## Мини-челлендж

Что выведет этот код?

```go
var w io.Writer
fmt.Println(w == nil)
```

<v-click>

`w` не инициализированный интерфейс, так что оба `type` и `data` равны `nil`. Это делает весь интерфейс равным `nil`.

Что можно сделать чтобы код стал выводить `false`?

</v-click>

<v-click>

```go
var buf *bytes.Buffer = nil
var w io.Writer = buf
fmt.Println(w == nil)
```

</v-click>


---

## Fan-in (много источников → один потребитель)

Компонент агрегирует данные из нескольких входов.

```go
func FanIn(ch1, ch2 <-chan int) <-chan int {
    out := make(chan int)
    go func() {
        for {
            select {
            case v := <-ch1:
                out <- v
            case v := <-ch2:
                out <- v
            }
        }
    }()
    return out
}
```

Идея: один модуль принимает данные из нескольких источников.

---

## Fan-out (один источник → много потребителей)

Компонент распределяет данные нескольким воркерам.

```go
func FanOut(in <-chan int, workers int) []<-chan int {
  outs := make([]<-chan int, 0, workers)
  for i := 0; i < workers; i++ {
    ch := make(chan int)
    outs = append(outs, ch)
    go func(c chan<- int) {
      for v := range in {
        c <- v
      }
    }(ch)
  }
  return outs
}
```

Идея: один источник отправляет данные множеству зависимых модулей.

---

## Worker Pool

Идея: Фиксированное число горутин-воркеров обрабатывает задачи из канала.

```go
func worker(id int, jobs <-chan int, results chan<- int) {
  for job := range jobs {
    fmt.Printf("worker %d processing %d\n", id, job)
    time.Sleep(200 * time.Millisecond)
    results <- job * 2
  }
}

func main() {
  numWorkers := 4
  numJobs := 10

  jobs := make(chan int, numJobs)
  results := make(chan int, numJobs)

  // запуск воркеров
  for w := 1; w <= numWorkers; w++ {
    go worker(w, jobs, results)
  }

  // продюсер
  for j := 1; j <= numJobs; j++ {
    jobs <- j
  }
  close(jobs)

  // сбор результатов
  for r := 1; r <= numJobs; r++ {
    <-results
  }
}
```

- Каналы обеспечивают синхронизацию без блокировок.
- Закрытие `jobs` — сигнал воркерам завершить работу.
- Количество воркеров задаёт степень параллелизма.


---
layout: two-cols-header
---

 ## Утечки горутин в Go

Горутина продолжает работать или висеть в ожидании, даже когда она больше не нужна.

**В итоге:** рост памяти, зависания, исчерпание ресурсов.

::left::

**Основные причины**  

- Блокировка на канале без потребителя.  
- Зависание в `select{}` без `default`.  
- Неправильная работа с контекстом (`context.Context`).  
- Забытые таймеры/тикеры.

**Как проявляется**  

- Постоянный рост `Goroutines` в `runtime.NumGoroutine()`.  
- Профилирование показывает «висящие» стеки.  
- Повышенная задержка/нагрузка.

::right::

**Как предотвращать**  

- Всегда закрывать каналы, когда продюсер заканчивает работу.  
- Использовать `context.Context` для отмены.  
- Имейте выход из горутины на все пути.  
- Добавляйте таймауты: `context.WithTimeout`, `select` с `time.After`.

**Инструменты диагностики**  

- `pprof` (`go tool pprof`, `/debug/pprof/goroutine`).  
- `runtime/trace`.  
- `go vet` + linters (например, `staticcheck`).

Горутины дешевы, но не бесплатны. Любая горутина должна иметь чёткий жизненный цикл.

---
layout: two-cols-header
---

## Context и отмена

::left::

**Зачем нужен `context.Context`:**

- Управление временем выполнения: отмена операций, таймауты, дедлайны.
- Передача сквозных параметров (request-scoped values).
- Стандарт для отмены долгих операций в goroutine-ах, сетевых вызовах, БД и внешних сервисах.

**Правила использования `context.Context`:**

- Всегда вызывай `cancel()` — предотвращает утечки ресурсов.
- Передавай `context.Context` первым аргументом в функции.
- Не храни контекст в структуре — передавай явно.
- Никаких "опциональных" значений внутри контекста — только request-scoped данные.

::right::

### Пример: ручная отмена

```go
ctx, cancel := context.WithCancel(context.Background())

go func() {
    select {
    case <-ctx.Done():
        fmt.Println("Операция отменена")
        return
    }
}()

time.Sleep(time.Second)
cancel() // отменяем
```

### Пример: отмена по таймауту

```go
ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
defer cancel()

ch := make(chan int)

go func() {
    time.Sleep(3 * time.Second)
    ch <- 42
}()

select {
case v := <-ch:
    fmt.Println("Результат:", v)
case <-ctx.Done():
    fmt.Println("Таймаут:", ctx.Err())
}
```

---

## Зачем нужен Escape Analysis?

- Go решает, поместить ли объект в stack или heap
- Heap → больше работы GC → падение производительности
- `go build -gcflags "-m"` показывает причины escape

Код-пример (типичный «убегатель»):

```go
func makePtr() *int {
    x := 42
    return &x // escapes to heap
}
```

Оптимизировать можно, если возвращать значение, а не указатель:

```go
func makePtr() int {
    x := 42
    return x // no escapes
}
```

---

## Как избежать лишних аллокаций?

 Плохой вариант

```go
func joinBad(items []string) string {
    result := ""
    for _, v := range items {
        result += v  // много промежуточных аллокаций
    }
    return result
}
```

Хороший вариант:

```go
func joinGood(items []string) string {
    var b strings.Builder
    for _, v := range items {
        b.WriteString(v)
    }
    return b.String()
}
```

---

## Обработка ошибок

**Современный подход к обработке ошибок:**

- Использовать `errors.Is`, `errors.As`, `errors.Join`
- Не сравнивать напрямую строковые значения ошибок
- Оборачивать ошибки добавляя контекст: `fmt.Errorf("read failed: %w", err)`

**Пример:**

```go
if err := readFile(); err != nil {
    if errors.Is(err, os.ErrNotExist) {
        log.Println("file not found")
    }
}
```

---

## Оборачивание ошибок и контекст

Плохой пример:

```go
return fmt.Errorf("cannot read file: %v", err) // контекст есть, но ошибка не оборачивается
```

Хороший пример:

```go
return fmt.Errorf("cannot read file: %w", err)
```

---

## Использование `errors.Join`

Полезно при возврате нескольких ошибок одновременно.

**Пример:**

```go
err := errors.Join(err1, err2, err3)
if errors.Is(err, err2) {
    fmt.Println("second error present")
}
```

---
layout: center
title: 🤔 Вопросы?
---

## 🤔 Вопросы?


---
layout: center
title: 📚 Источники
---

## 📚 Источники

- [Effective Go (официальный стиль и идиомы)](https://go.dev/doc/effective_go) - База для любого опытного разработчика: стиль, идиомы, архитектурные решения
- [Go Code Review Comments (Google)](https://go.dev/wiki/CodeReviewComments) - Концентрат практик от команды Go. Лаконично, практично, строго
- [Uber Go Style Guide](https://github.com/uber-go/guide) - Самый цельный индустриальный гайд: стиль, ошибки, производительность, архитектура
- [Go Memory Model](https://go.dev/ref/mem) - Фундамент для работы с concurrency. Именно здесь описано, что *можно* и *нельзя* делать
- [GopherCon: The Scheduler (объяснение Go runtime)](https://www.youtube.com/watch?v=YHRO5WQGh0k) - Лучший материал по планировщику Go, M:N, ворк-стиллингу и производительности
- [High Performance Go (Dave Cheney)](https://dave.cheney.net/high-performance-go) - Утилиты анализа производительности в Go
- [Official Profiling Guide (pprof)](https://go.dev/blog/pprof) - Профилирование CPU/Heap/Block/Mutex — must-have для production Go
- [100 Go Mistakes and How to Avoid Them](https://100go.co/) - Лучшая “справочная” книга для Senior: реальные баги, антипаттерны, оптимизация, ошибки concurrency

<PoweredBySlidev mt-10 />
