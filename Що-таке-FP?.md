-То що ж це Functional Programming?

-Functional Programming (FP) - це парадигма програмувваня яка дозволяє конструювання програм використовуючи лише чисті функції (pure functions), тобто функції які не мають побічних ефектів (side effects).

-І що таке ці side effects?

-Будь що окрім значень.
Будь які дії окрім повернення результату (?) -- А як Я маю його вирахувати?
Функція має side effects якщо вона робить щось окрім повернення результату, наприклад:
* модифікація змінної
* модифікація об'єкта чи структури данних
* I/O операції

-А як тоді писати програми за допомогую FP? Усі ці side effects часина роботи програм, що пишуть щоденно.

-Поглянємо на наступний код:
```scala
class Cafe {
  def buyCoffee(cc: CreditCard): Coffee = {
    val cup = new Coffee()
    cc.charge(cup.price)
    cup
  } 
}
```

А ось і наш side-effect:
```scala
cc.charge(cup.price)
```
нам треба зв'язатись з якоюсь платіжною системою, спробувати зняти кошти, зберегти транзакцію, хоча у сигнатурі говоримо, що повернемо каву (Coffee). Наша CreditCard має забагато знань, як от взаємодія з платіжною системою, знятта коштів, тощо.
І через ці ефекти функцію складно протестувати - ми ж не будемо використовувати для тестів реальні кошти, отже треба будет мокати всі подальші дії з платіжною системою.

Спробуємо передати в метод об'єкт Payments, якому ми надамо кредитку з якої та яку суму треба зняти:
```scala
class Cafe {
  def buyCoffee(cc: CreditCard, p: Payments): Coffee = {
    val cup = new Coffee()
    p.charge(cc, cup.price)
    cup
  } 
}
```
Side-effect все ще на місці і ми все ще маємо надостню testability. Звісно Payments може бути інтерфейсом і ми зможемо написати мок для тесту. Але ж цим самим ми якби говоримо, що Payments ***повивен*** бути інтефейсом, а використання mock-framework`у може бути надлишковим (наприклад, якщо більш ніде не використовується).

-Так все ж по канону - програмуйте на рівні інтерфейсів, хіба ні?

-Але ж звичайного класу може бути досить. А так ми напишемо інтерфейс, потім його імплементацію, а потмі ще й мок.

-А як щодо повторного викорстання? Якщо Я захочу 13 чашок кави - це будет 13 викликів до платіжної системи і 13 знять коштів?

-Так схоже на те.

-І що з цим робити?

-Давай поглянемо, що нам пропонує функціональних підхід.

Для початку приберемо side-effect:
```scala
class Cafe {
  def buyCoffee(cc: CreditCard): (Coffee, Charge) = {
    val cup = new Coffee()
    (cup, Charge(cc, cup.price)
  } 
}
```
Замість Coffee, тепер ми повертаємо пару (Coffee, Charge) і цим ми відділили створення платежу від його обробки. Тобто ми повертаємо каву (Coffee) та створений платіж (Charge), який ми обробимо де інде. Об'єкт Charge який ми створили, просто зберігає кредитну карту та суму і має фукцію `combine` для об'єднання платежів з однієї карти:
 ```scala
case class Charge(cc: CreditCard, amount: Double) {
  def combine(other: Charge): Charge =
    if (cc == other.cc) Charge(cc, amount + other.amount)
    else throw new Exception("Can't combine charges to different cards")
  } 
}
```

І давай ще поглянемо як буде виглядати покупки декількох чашок кави:
```scala
class Cafe {
  def buyCoffees(cc: CreditCard, n: Int): (List[Coffee], Charge) = {
    val purchases: List[(Coffee, Charge)] = List.fill(n)(buyCoffee(cc))
    val (coffees, charges) = purchases.unzip(coffees, charges.reduce((c1,c2) => c1.combine(c2)))
  } 

  def buyCoffee(cc: CreditCard): (Coffee, Charge) = {
    val cup = new Coffee()
    (cup, Charge(cc, cup.price)
  } 
}
```
Так... тепер наше рішення виглядає краще - створяення платежа відділено від його обровки, `buyCoffee` використвуємо повторно, testability набагато краще, адже моки та інтерфейси тепер не є обов'язковими.

-Круто, але як щодо реальних програм, ми ж не можемо писати все використовуючи лише pure function, хто буде виконувати inpure роботу? 