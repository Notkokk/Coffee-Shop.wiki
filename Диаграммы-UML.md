# Диаграмма вариантов использования (UseCase Diagram)
>  **Диаграмма вариантов использования (UseCase)** – это графическое изображение возможных взаимодействий пользователя с системой. Диаграмма вариантов использования показывает различные варианты использования и различные типы пользователей, которые есть в системе, и часто будет сопровождаться другими диаграмм.

 ДВИ для системы автоматизации работы кассира:

![image](https://sun9-west.userapi.com/sun9-72/s/v1/ig2/J6g9ZDMr_98O5UjEaQ0_qqLDFSXwr2Bdq4bX6sEgVPp4BElZiBOWmHFhMnRC0inmvnhcz2LhWYcwxN1gmKcZn8-U.jpg?size=639x292&quality=96&type=album)

***
# Диаграммы классов (Class Diagram)
> **Диаграмма классов (Class Diagram)** - диаграмма, предназначенная для представления модели
статической структуры программной системы в терминологии классов объектно-ориентированного программирования.
 *  ## ER-диаграмма потоков:
![](https://sun9-west.userapi.com/sun9-9/s/v1/ig2/0Ui4xr4R3_ENaIKVY-hdEfqiTnp0ln1mBPiH6hzw316cR2nudrJtWRaswi4r-0j9ljvgUML6O9sUn-BcmJVcYiun.jpg?size=961x296&quality=96&type=album)

 *  ## ER-диаграмма ролей:
![](https://sun9-west.userapi.com/sun9-65/s/v1/ig2/zn5u9NglhYoArerpNK5g8rZ_JLX2NN8uvagsspXCz6fwt5G5cTnskXeqU-HIxyPn5_JFO49Ft9lfQ7MD8WSoIYlp.jpg?size=408x210&quality=96&type=album)

 *  ## ER-диаграмма модулей:
![](https://sun9-west.userapi.com/sun9-70/s/v1/ig2/cfkAOuHBSc7GX1LeJJRXHRb1_Rfq5uB4fsvPaIfl94lReAsrcHnHrmWfh6OZjq9cw5tR8Xtz64rig8Q9VCZ-MvDR.jpg?size=496x210&quality=96&type=album)

***

# Диаграмма последовательности (Sequence Diagram)
>  **Диаграмма последовательности (Sequence Diagram)** — диаграмма, предназначенная для представления взаимодействия между элементами модели программной системы в терминологии линий жизни и сообщений между ними.

 Диаграмма последовательности для системы автоматизации работы кассира:
![](https://sun9-west.userapi.com/sun9-12/s/v1/ig2/WVx_PlYfmLWuAYoXErGZrE3KBAfdqIeIiR8zdtC2Qhjnvgg18P-WiPiDIJ2L5vfVjn0Qa56R7Qlx3ZIz2cvrB8gn.jpg?size=909x297&quality=96&type=album)

***

# UML-диаграммы для ВКР каждого участника команды:
Бабина Анастасия
Яковлева Екатерина
Мачинскайте Агне
Веселов Илья
Коньков Антон
Вальков Михаил
Тараканов Влад
Ятмаскин Игорь






@startuml
skinparam monochrome true
actor "Кассир" as user
participant "ПО" as PO
database "База данных" as BD
user -> PO: Занесение информации о заказе клиента
activate PO
PO-> BD: Запрос на формирование информации о заказе
activate BD
BD-> PO: Успешное сохранение данных
PO-> user : Отображение полученной информации о сформированном заказе
deactivate BD
deactivate PO
@enduml