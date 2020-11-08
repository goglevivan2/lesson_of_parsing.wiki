# Введение в библиотеку BeautifulSoup
Скачивание и установка данной библиотеки происходит посредством выполнения команды `pip install bs4`.
Для работы данной библиотеки будем использовать парсер lxml. Установка данного парсера происходит посредством выполнения команды `pip install lxml`.
## Парсинг
Объявляем объект класса и передаём туда ответ сервера:
`soup = BeautifulSoup(response,'lxml')` 

далее поиск нужной информации происходит по тегам
![Анализ html-страницы](https://github.com/goglevivan2/lesson_of_parsing/blob/main/image/parsing1.png)
`block = soup.find('div',id='tool_padding')` find() - поиск первого совпадения find_all() - поиск всех совпадений

# Работа с User-Agent
Многие сайты не принимают юзер агент python-requests.
Следовательно необходимо подменять юзер агент
## Классический способ
`header = {'user-agent':'ddytfytdredxrg'}`
`response = requests.get(link,headers=header).text`
Таким образом юзер-агент будет ddytfytdredxrg
## Работа с библиотекой fake_useragent
Установка: `pip install fake_useragent`
Вначале объявим класс фэйк-юзер-агента
`user = fake_useragent.UserAgent().random`
random - получаем случайный юзер-агент
далее всё аналогично классическому способу
`header = {'user-agent':user}`
`response = requests.get(link,headers=header).text`
Каждый раз мы будем получать разный юзер-агент.




