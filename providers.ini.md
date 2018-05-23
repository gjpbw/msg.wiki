# Настройка провайдеров.
Например: 
 

### `[telegram]`
`token=123456789:kurtvhuisegklsdfghdfhirtfgm`  
`proxy = '192.168.1.1:5000'`  
`timeout = 5`  
`server = https://api.telegram.org`

_timeout задается в секундах, используется в провайдерах которые работают через cURL, по умолчанию = 3_    
_server по умолчанию =  https://api.telegram.org_  

### `[telegramError]`
`provider = telegram`  
`token=123456789:rthgvujtyopijhpyoetdfhmgp67`  
_позволяет слать сообщения от разных ботов_  

### `[API]` - бета версия, тестирование не завершено
`server=https://api.test.ru`  
`user=test`  
`password=123`  

### `[XPDO]` - бета версия, тестирование не завершено
`xpdoName=crm`  
`class=task`  
`;method=insert  //default`  
`;method=update`  
`;method=delete`  

### `[XPDO_log]` - бета версия, тестирование не завершено
`class=log`  


***

### Email - в настройке не нуждается, используются системные настройки MODX
### Slack - в настройке не нуждается, просто не требуется.