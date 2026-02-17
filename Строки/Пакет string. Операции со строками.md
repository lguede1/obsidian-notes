В стандартной библиотеке языка Go есть встроенный пакет strings, который предоставляет несколько функций для работы со строками в кодировке UTF-8:

- **ToUpper()**: преобразует каждый символ строки в верхний регистр

- **ToLower()**: используется для преобразования каждого символа строки в нижний регистр.

- **HasPrefix()**: проверяет, начинается ли строка с указанной строки или нет

- **HasSuffix**: проверяет, заканчивается ли строка указанной строкой.

- **Contains()**: проверяет, содержит ли строка определенную подстроку

- **ContainsAny()**: проверяет, имеется какой-либо символ строки в другой строке

- **Count()**: сообщает, сколько раз определенная подстрока встречается в строке

- **Join()**: объединяет все элементы массива в одну строку.

- **Replace()**: заменяет в строку одну подстроки на другую

- **ReplaceAll**: заменяет все вхождения старой подстроки на новую

- **Split()**: возвращает массив подстрок из строки, разделенных заданным разделителем

- **Trim** / **TrimLeft** / **TrimRight**: удаляет определенные символы в начале и (или) в конце строки

- **TrimFunc** / **TrimLeftFunc** / **TrimRightFunc**: удаляет символы, которые соответствуют определенному условию, в начале и (или) в конце строки

- **TrimSpace**: удаляет все начальные и конечные пробелы.

- **TrimPrefix**: удаляет подстроку из начала строки.

- **TrimSuffix**: удаляет подстроку из конца строки.

- **Index()**: возвращает индекс первого вхождения подстроки в строке.

- **LastIndex()**: ищет последнее вхождение подстроки в строку

- **IndexAny()**: возвращает первый индекс любого из найденных символов подстроки в строке.

- **LastIndexAny()**: возвращает последнее вхождение символа в строке.

Рассмотрим эти функции.

##### [Преобразование строки в верхний и нижний регистр]

Функция **ToUpper()** преобразует каждый символ строки в верхний регистр, а функция **ToLower()** используется для преобразования каждого символа строки в нижний регистр. С обеими функциями преобразование выполняется для каждого символа, независимо от того, является ли он строчным или заглавным. Если какой-либо символ находится в верхнем регистре и применяется функция `ToUpper()`, он остается в верхнем регистре и наоборот.

```
package main
import (
    "fmt"
    "strings"
)
 
func main() {

    str := "Hello World"
 
    fmt.Println(strings.ToUpper(str))     // HELLO WORLD
 
    fmt.Println(strings.ToLower(str))       // hello world
}
```

##### [Поиск префикса/суффикса строки]

Функция **HasPrefix()** проверяет, начинается ли строка с указанной строки или нет. Аналогично, функция **HasSuffix** проверяет, заканчивается ли строка указанной строкой. При вызове этих функций передаются два аргумента. Первый — это строка, в которой мы проверяем префикс/суффикс, а второй — строка, которую мы ищем:

```
package main
import (
    "fmt"
    "strings"
)
 
func main() {

    str := "Hello World"
 
    fmt.Println("Has prefix He: ", strings.HasPrefix(str, "He"))  // true
    fmt.Println("Has prefix His: ", strings.HasPrefix(str, "His"))  // false
 
    fmt.Println("Has suffix old: ", strings.HasSuffix(str, "ld"))  // true
    fmt.Println("Has suffix new: ", strings.HasSuffix(str, "dl"))  // false
}
```

##### [Поиск текста]

Функция **Contains()** проверяет, содержит ли строка определенную подстроку. Кроме того, функции **ContainsAny()** проверяет, имеется какой-либо символ строки в другой строке: если имеется, возвращает `true`, иначе возвращает `false`:

```
package main
import (
    "fmt"
    "strings"
)
 
func main() {

    str := "Hello World"
 
    fmt.Println("Contains World:", strings.Contains(str, "World"))  // true
    fmt.Println("Contains  Work:", strings.Contains(str, "Work"))  // false
 
    fmt.Println("Contains any char of Work:", strings.ContainsAny(str, "Work"))  // true
    fmt.Println("Contains any char of www:", strings.ContainsAny(str, "www"))  // false
}
```

##### [Количество вхождений в строке]

Функция **Count()** сообщает, сколько раз определенная подстрока встречается в строке. Функция возвращает 0, если указанная подстрока отсутствует в строке.

```
package main
import (
    "fmt"
    "strings"
)
 
func main() {

    str := "Hello World. Good bye World"
 
    fmt.Println("Count of `World`:", strings.Count(str, "World"))  // 2
    fmt.Println("Count of `bye`:", strings.Count(str, "bye"))  // 1
    fmt.Println("Count of `world`:", strings.Count(str, "world"))  // 2
    fmt.Println("Count of `Work`:", strings.Count(str, "Work"))  // 0
}
```

##### [Преобразование массива в строку]

Функция **Join()** объединяет все элементы массива (строковый тип) с указанным разделителем и создает одну строку. Массив/срез передается в качестве первого параметра, а разделитель в виде строки - через второй параметр:

```
package main
import (
    "fmt"
    "strings"
)
 
func main() {

    slice := [] string {"Привет", "прекрасный", "мир"} 
 
    str := strings.Join(slice, " ") // разделитель - пробел
    fmt.Println(str)  // Привет прекрасный мир
}
```

##### [Замена подстроки]

Для замены подстроки в строке пакет `strings` предоставляет функцию **Replace()**, которая возвращает копию строки путем замены заданной подстроки на другую подстроку. Функция **Replace()** принимает четыре значения: основную строку, в которой производится замена, подстроку, которую нужно заменить, новую строку, на которую нужно заменить, и количество вхождений старой подстроки для замены. Если целое число равно нулю или старая подстрока не существует в строке, то замена не выполняется. Если целое число больше количества вхождений, то заменяются все вхождения старой подстроки на новую:

```
package main
import (
    "fmt"
    "strings"
)
 
func main() {

    str := "Hello World, Good bye World"
    // заменяем 1 вхождение "World" на "work"
    new_str := strings.Replace(str, "World", "work", 1)
    fmt.Println(new_str)  // Hello work, Good bye World
}
```

Еще одна функция - **ReplaceAll()** работает так же, как и функция `Replace()`, только **ReplaceAll** заменяет все вхождения старой подстроки на новую:

```
package main
import (
    "fmt"
    "strings"
)
 
func main() {
 
    str := "Hello World, Good bye World"
    // заменяем 1 вхождение "World" на "work"
    new_str := strings.ReplaceAll(str, "World", "work")
    fmt.Println(new_str)  // Hello work, Good bye work
}
```

##### [Преобразование строки в массив]

Функция **Split()** возвращает массив подстрок из строки, разделенных заданным разделителем. Если разделитель в строке отсутствует, то она просто преобразует строку в массив:

```
package main
import (
    "fmt"
    "strings"
)
 
func main() {
 
    str := "+7-987-654-32-10"
    // разбиваем строку и используем в качестве разделителя дефис -
    array := strings.Split(str, "-")
    fmt.Println(array)  // [+7 987 654 32 10]
}
```

Также есть еще одна функция под названием Fields, которая разбивает строку по пробелам или символам новой строки и возвращает массив:

```
package main
import (
    "fmt"
    "strings"
)
 
func main() {
 
    str := "Hello World\nGood bye World\n"
    // разбиваем строку по пробелам или переводам строки \n
    array := strings.Fields(str)
    fmt.Println("Array:", array)  //Array: [Hello World Good bye World]
    fmt.Println("Array length:", len(array))  // Array length: 5
}
```

##### [Удаление символов]

Ряд функцию удаляют символы в начале или в конце строки:

- **Trim**
	`func Trim(s, cutset string) string`
	
    Trim возвращает строку s, из которой удаляет начальные и конечные символы, содержащиеся в cutset.

- **TrimLeft**
	`func Trim(s, cutset string) string`
	
    Возвращает строку s, из которой удаляет начальные символы, содержащиеся в cutset.

- **TrimRight**
	`func TrimRight(s, cutset string) string`
	
    Возвращает строку s, из которой удаляет конечные символы, содержащиеся в cutset.

- **TrimFunc**

	`func TrimFunc(s string, f func(rune) bool) string`
    
    Возвращает строку s, из которой удаляет начальные и конечные символы, которые соответствуют условию f(c).

- **TrimLeftFunc**

	`func TrimLeftFunc(s string, f func(rune) bool) string`
	
    Возвращает строку s, из которой удаляет начальные символы, которые соответствуют условию f(c).

- **TrimRightFunc**

    `func TrimRightFunc(s string, f func(rune) bool) string`
    
    Возвращает строку s, из которой удаляет конечные символы, которые соответствуют условию f(c).

- **TrimSpace**

    `func TrimSpace(s string) string`
    
    Возвращает строку s с удалением всех начальных и конечных пробелов.

- **TrimPrefix**

    `func TrimPrefix(s, prefix string) string`
    
    Возвращает строку s, из начала которой удаляет подстроку prefix.

- **TrimSuffix**

    `func TrimSuffix(s, suffix string) string`
	
    Возвращает s, из конца которой удаляет подстроку суффикса.


Примеры использования:

```
package main
import (
    "fmt"
    "strings"
)
 
func main() {
 
 
    // обрезка слева и справа
    fmt.Println(strings.Trim("01.2300", "0"))   // 1.23
    // обрезка слева
    fmt.Println(strings.TrimLeft("01.2300", "0")) // 1.2300
    // обрезка справа
    fmt.Println(strings.TrimRight("01.2300", "0"))  // 01.23 
 
 
    str := "+7-987-654-32-10!"
    // обрезка слева и справа по условию - оставляем только числа
    fmt.Println(strings.TrimFunc(str, func(c rune) bool { return c < '0' || c > '9' }))       // 7-987-654-32-10  
    // обрезка слева по условию
    fmt.Println(strings.TrimLeftFunc(str, func(c rune) bool { return c < '0' || c > '9'}))        // 7-987-654-32-10!
    // обрезка справа по условию
    fmt.Println(strings.TrimRightFunc(str, func(c rune) bool { return c < '0' || c > '9'}))       // +7-987-654-32-10
 
    // обрезка префикса
    fmt.Println(strings.TrimPrefix("+7 987 654 32 10;",  "+7")) // 987 654 32 10;
    // обрезка суффикса
    fmt.Println(strings.TrimSuffix("+7 987 654 32 10;",  ";"))  // +7 987 654 32 10
    // обрезка начальных и конечных пробелов
    fmt.Println(strings.TrimSpace(" 7 987 654 32 10 "))   // 7 987 654 32 10
}
```

##### [Индекс подстроки]

Функция **Index()** используется для получения индекса первого вхождения подстроки в строке. Функция возвращает -1, если указанная подстрока отсутствует в строке:

```
package main
import (
    "fmt"
    "strings"
)
 
func main() {

    str := "Hello World"
 
    fmt.Println("Index of He:", strings.Index(str, "He"))  // 0
    fmt.Println("Index of lo:", strings.Index(str, "lo"))  // 3
    fmt.Println("Index of he:", strings.Index(str, "he"))  // -1
}

Другая функция - LastIndex() ищет последнее вхождение подстроки в строку:

package main
import (
    "fmt"
    "strings"
)
 
func main() {

    str := "Hello World. Good bye World"
 
    fmt.Println("LastIndex of `World`:", strings.LastIndex(str, "World"))  // 22
    fmt.Println("LastIndex of `lo`:", strings.LastIndex(str, "l"))  // 25
    fmt.Println("LastIndex of `work`:", strings.LastIndex(str, "work"))  // -1
}
```


##### [Поиск индекса любого символа в строке]

Еще одна функция - **IndexAny()** возвращает первый индекс любого из найденных символов подстроки в строке. Эта функция возвращает -1, если в строке нет ни одного из символов подстроки:

```
package main
import (
    "fmt"
    "strings"
)
 
func main() {

    str := "Hello World"
 
    fmt.Println("Index of `lo`:", strings.IndexAny(str, "lo"))  // 2 - индекс первого символа "l"
    fmt.Println("Index of `he`:", strings.IndexAny(str, "he"))  // 1 - индекс символа "e"
    fmt.Println("Index of `ba`:", strings.IndexAny(str, "ba"))  // -1
}
```

Функция **LastIndexAny()** работает так же, как `IndexAny()`, только возвращает последнее вхождение символа, если он имеется в строке. Если символ отсутствует, то возвращается -1:

```
package main
import (
    "fmt"
    "strings"
)
 
func main() {

    str := "Hello World"
 
    fmt.Println("Last Index of `lo`:", strings.LastIndexAny(str, "lo"))  // 9 - индекс последней буквы "l"
    fmt.Println("Last Index of `he`:", strings.LastIndexAny(str, "he"))  // 1 - индекс символа "e"
    fmt.Println("Last Index of `ba`:", strings.LastIndexAny(str, "ba"))  // -1
}
```