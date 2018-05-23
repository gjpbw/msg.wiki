Msg - дополнение для MODX Revolution
Позволяет легко доносить информацию о событиях
Например в коде php пишем `Msg::newOrder('Новый заказ');` и в соответствии с настройками это сообщение отправляется разным получателям, например, в Telegram, email, Slack... 

Все настройки в файлах:
* [events.ini ](events.ini ) - настройка событий
* [providers.ini](providers.ini) - настройка провайдеров
* [sendTo.ini ](sendTo.ini ) - настройка получателей

Путь к этим файлам: <MODX_CORE_PATH>/elements/etc/msg/