
Ключевое слово **select** в Go используется для ожидания нескольких операций канала одновременно. Оператор **select** похож на `switch`, который работает с несколькими выражениями `case`. В операторе **select** операторы `case` применяются к операциям отправки/получения данных канала. **Select** выбирает определенный оператор `case` для выполнения операции.

Синтаксис оператора `select` такой же, как у оператора `switch`, за исключением оператора `case`. Здесь оператор `case` определяет операцию канала.

```
select{
 
    case операция_1:
        // обработка операции_1
    case операция_2:
        // обработка операции_2
..........................................
    case операция_N:
        // обработка операции_N
}
```

Рассмотрим небольшой пример:

```
package main 
import "fmt"
 
// вычисляем квадрат числа
func square(num_ch chan int){ 
 
    value := <-num_ch   // получаем данные из main
    num_ch<- value*value   // отправляем в main квадрат числа
}
 
// вычисляем куб числа
func cube(num_ch chan int){ 
 
    value := <-num_ch              // получаем данные из main
    num_ch<- value*value*value   // отправляем в main куб числа 
}
 
func main(){
 
    // создаем два канала
    sqr_ch := make(chan int) 
    cube_ch := make(chan int) 
 
    // запускаем две горутины для взаимодействия через каналы
    go square(sqr_ch)
    go cube(cube_ch) 
 
    // отправляем данные в каналы
    sqr_ch <- 3
    cube_ch <- 5
 
    // обработка данных
    select{
 
        case sqr_val := <-sqr_ch:
            fmt.Println("Square:", sqr_val)     // 9 
 
        case cube_val := <-cube_ch:
            fmt.Println("Cube:", cube_val)    // 125
    }
}
```

Здесь у нас есть две горутины, square и cube. Мы вызываем обе, передавая в канал из основной горутины два числа. Оператор `select` имеет два блока `case`. В первом случае мы получаем значение из канала sqr_ch, которое отправляется горутиной square. Во втором случае мы получаем значение из канала cube_ch, которое отправляется горутиной cube. Та горутина, которая первой отправит данные, будет обрабатываться в соответствующем блоке case. Например, если первой завершила выполнение горутина square, то выполняется блок `case sqr_val`.

Если в операторе **select** нет операторов `case`, которые могут выполнить операцию, то это приведет к взаимоблокировке. Чтобы избежать блокировки, конструкция **select** может иметь оператор `default` для обработки операций, которые не охвачены блоками case:

```
package main 
 
import (
"fmt"
"time"
)
 
func double(num_ch chan int){ 
 
    value := <-num_ch
    num_ch<- value + value 
}
 
// вычисляем квадрат числа
func square(num_ch chan int){ 
 
    value := <-num_ch 
    time.Sleep(1*time.Second)
    num_ch<- value*value
}
 
// вычисляем куб числа
func cube(num_ch chan int){ 
 
    value := <-num_ch
    time.Sleep(1*time.Second) 
    num_ch<- value*value*value 
}
 
func main(){
 
    sqr_ch := make(chan int) 
    cube_ch := make(chan int) 
    double_ch := make(chan int) 
 
    go square(sqr_ch)
    go cube(cube_ch) 
    go double(double_ch) 
 
    sqr_ch <- 3
    cube_ch <- 5
    double_ch <- 7
 
    // обработка данных
    select{
 
        case sqr_val := <-sqr_ch:
            fmt.Println("Square:", sqr_val) 
 
        case cube_val := <-cube_ch:
            fmt.Println("Cube:", cube_val)
 
        default:
            fmt.Println("Undefined operation") 
    }
}
```

В данном случае добавлен запуск еще одной горутины - double, которая увеличает полученное число в два раза. Чтобы гарантировать, что эта горутина будет выполнена первой, для остальных горутин установлена задержка в 1 секунду. Однако для обработки получения данных из горутины double в конструкции select нет соответствующего блока case, поэтому этот случай будет обрабатываться блоком `default`

##### [Обработка всех операций]

Как мы увидели, одномоментно выполняется только один блок case за раз. Мы можем выполнить несколько случаев, повторно проверяя, готов ли случай к выполнению:

```
package main 
import "fmt"
 
func double(num_ch chan int){ 
 
    value := <-num_ch
    num_ch<- value + value 
}
 
// вычисляем квадрат числа
func square(num_ch chan int){ 
 
    value := <-num_ch 
    num_ch<- value*value
}
 
// вычисляем куб числа
func cube(num_ch chan int){ 
 
    value := <-num_ch
    num_ch<- value*value*value 
}
 
func main(){
 
    sqr_ch := make(chan int) 
    cube_ch := make(chan int) 
    double_ch := make(chan int) 
 
    go square(sqr_ch)
    go cube(cube_ch) 
    go double(double_ch) 
 
    sqr_ch <- 3
    cube_ch <- 5
    double_ch <- 7
 
    // обработка данных
    for i := 1; i<= 3; i++{
        select{
 
            case sqr_val := <-sqr_ch:
                fmt.Println("Square:", sqr_val) 
 
            case cube_val := <-cube_ch:
                fmt.Println("Cube:", cube_val)
 
            case double_val := <-double_ch:
                fmt.Println("Double:", double_val)
        }
    }
}
```

Здесь мы выполняем оператор **select** в цикле 3 раза, так как у нас есть три случая в операторе select и три горутины, от которых мы ждем данных. Консольный вывод:

```
Double: 14
Cube: 125
Square: 9
```