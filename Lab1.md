<p align="center"><b>МОНУ НТУУ КПІ ім. Ігоря Сікорського ФПМ СПіСКС</b></p>
<p align="center">
<b>Звіт з лабораторної роботи 1</b><br/>
"Обробка списків з використанням базових функцій"<br/>
дисципліни "Вступ до функціонального програмування"
</p>
<p align="right"><b>Студент(-ка)</b>: Кукса Кирило Віталійович КВ-21</p>
<p align="right"><b>Рік</b>: 2025</p>
## Загальне завдання
<!--
лістинг пунктів загального завдання можна навести або в одному блоці коду
із коментарями, що позначають початок виконання окремих пунктів, або ж
розділити весь лістинг на окремі блоки коду і додати для них підзаголовки
(напр. ### Пункт 1).
-->

```lisp

### Пункт 1
(defvar list1 nil)
(setq list1 (cons 'a (cons 'i (cons 1 (cons (list 1 2 3) (list nil))))))

CL-USER> list1
(A I 1 (1 2 3) NIL)

### Пункт 2
CL-USER> (car list1)
A
 
### Пункт 3
CL-USER> (cdr list1)
(I 1 (1 2 3) NIL)

### Пункт 4
CL-USER> (nth 2 list1)
1

### Пункт 5
CL-USER> (car (last list1))
NIL


### Пункт 6
CL-USER> (atom (nth 0 list1))
T
CL-USER> (atom (nth 3 list1))
NIL
CL-USER> (atom (last list1))
NIL

CL-USER> (listp (nth 0 list1))
NIL
CL-USER> (listp (nth 3 list1))
T
CL-USER> (listp (car (last list1)))
T

### Пункт 7
CL-USER> (eq (nth 0 list1) (nth 0 list1))
T
CL-USER> (equal (nth 3 list1) (list 1 2 3))
T
CL-USER> (equalp (nth 4 list1) nil)
T

### Пункт 8
CL-USER> (append list1 (nth 3 list1))
(A I 1 (1 2 3) NIL 1 2 3)
```
#### Варіант <8>
<p align="center">
<img src="lab-1-variant.png">
</p>

```lisp
CL-USER> (defvar list2 nil)
LIST2
CL-USER> (setq list2 (list 'e 'f (list 6 'd)))
(E F (6 D))
CL-USER> (setq list2 (cons (list 4  (last (car (last list2))) 5) list2))
((4 (D) 5) E F (6 D))
```