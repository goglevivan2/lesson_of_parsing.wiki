# Авторизация 
Для авторизации передаём параметры авторизации в словаре
`data ={
    'req_username':	"username",
    'req_password':'password'
}`
Далее, не забывая подделать юзер-агента, формируем запрос.
`response =session.post(link,data=data,headers=header).text`

# Сессии
Для работы с веб сервисами можно кроме запросов использовать сессии. Сессии сохраняют данные предыдущих запросов.
Объявление сессии:`session = requests.Session()`. И далее работаем как с запросом.

# Куки
Можно сохранять куки файлы сессии 
`cookies_dict = [
    {'domain': key.domain,'name':key.name,'path':key.path,'value':key.value}
    for key in session.cookies
]`

и читать их
`session2 = requests.Session()
for cookies in cookies_dict:</p>
    session2.cookies.set(**cookies)
profile_response2 = session2.get(profile_info,headers= header).text
`
Также куки можно сохранять в файл и работать с сайтом без авторизации