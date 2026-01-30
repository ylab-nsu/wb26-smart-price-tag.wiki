Используемые компонетны:
* шлюз (gateway) - принимает данные через веб-интерфейс по WiFi и транслирует их по сети LoRa Mesh;
* дисплейный модуль - получает сообщения по LoRa Mesh и отображает информацию на E-Ink дисплее.

### Форммат сообщений
Сообщения передаются в формате JSON с тремя полями:
`
{
  "name": "название товара",
  "weight": "вес в кг", 
  "price": "цена за кг"
}
`
Пример: {"name": "apples", "weight": "1.5", "price": "120"}

### Код дисплейного модуля
1. Структура пакетов LoRa
Каждое сообщение содержит префикс из 3 байтов:
* первый байт (ADDH)- адрес высокого уровня (0xFF для broadcast)
* второй байт (ADDL)- адрес низкого уровня (0xFF для broadcast)
* третий байт (CHAN)- номер канала (0x17 = 23)
Пример полного пакета: b'\xff\xff\x17{"name": "apples", "weight": "1.5", "price": "120"}'

2. модуль LoRa настраивается на примем всех сообщений в сети:
`
config = Configuration('433T20D')
config.ADDL = BROADCAST_ADDRESS
config.ADDH = BROADCAST_ADDRESS
config.OPTION.fixedTransmission = FixedTransmission.FIXED_TRANSMISSION
` 
* в режиме FIXED_TRANSMISSION модуль добавляет к каждому сообщению префикс (ADDH, ADDL, CHAN), что и позволяет идентифицировать начало данных;
* TRANSPARENT_TRANSMISSION не добавляет префикс, что затрудняет парсинг при фрагментации сообщений.