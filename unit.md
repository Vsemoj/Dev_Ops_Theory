# Создание юнита 

[для выполнения работы использовалась эта статья](https://habr.com/ru/companies/otus/articles/1040138/)

##  служба должна запускаться от stud_root \
[Service] \
User=stud_root \

## рабочая директория сервера /home/stud_root/retsertq \
[Service] \
WorkindDirectory=/home/stud_root/retsertq \

## питон сервер должен стартовать на переднем плане(без фоновых оберток) \
[Service] \
ExecStart=pythonn3 -m http.server 8080 --bind 127.0.0.1 \
## Весь вывод должен попадать в системный журнал \
по умолчанию падают сюда

## Служба должна быть настроена на запуск при обычной многопользовательской загрузке системы \
не знаю\
тут имелось ввиду что сервис будет запускаться как только система запущена \
нужно написать следующее \
[install] \
WantedBy=multi-user.target \

which puthon3 или command -v python3 --  узнать расположение исполняемого файла \
fg -- вернуться в свёрнутый процесс 
job -- посмотреть нормер процесса
job %[номер процесса] -- вернуться к определенному номеру процесса
journalctl -u название сервиса -- посмотреть логи сервиса
ss -nltp -- узнать какие тсп порты сейчас слушают
ps -fp <PID> -- узнать полную информацию по процесссу с конкретным индетификатором процесса ,а если нужно узнать конкретного пользователя то после флага с портом следует добавить -o user\
systemctl daemon-reload -- перечитать содержимое сисстем перечитать новые юниты.
systemctl status <Имя сервиса> -- узнать статус сервиса 
grep 'значение' -- фильтр по значению 
ls каталог --  вывести содержимое каталога
systemctl is-enable имя даемона -- позволяет узнать статус автозагрузки конкретной службы (демона)



[Service] \
User=stud_root \
WorkindDirectory=/home/stud_root/retsertq \
ExecStart=pythonn3 -m http.server 8080 --bind 127.0.0.1 \

[Service] \
User=stud_root \
WorkingDirectory=/home/stud_root/retsertq \
ExecStart=usr/bin/python3 -m http.server 8080 --bind 127.0.0.1 \

[Install]  \
WantedBy=multi-user.target  \

дополнительно меня попросили добавить перезапуск при падении ,ну да иначе наличие службы вообще теряет смысл \

[Service]
Restart=on-failure 
Если упал с ошибкой перезапустить.

[Service] \
User=stud_root \
WorkingDirectory=/home/stud_root/retsertq \
ExecStart=usr/bin/python3 -m http.server 8080 --bind 127.0.0.1 \
Restart=on-failure \

[Install]  \
WantedBy=multi-user.target  \

далее нужно созранить  в эту директорию /etc/systemd/system/health-server.service
использую такую команду vim /etc/systemd/system/health-service.setvice

Что такое сервис?(узнать)


финальная версия\
Исправлена ошибка в ExecStart было usr/bin/python3(относительный путь) стало /usr/bin/python3(от корня системы)

[Service] \
User=stud_root \
WorkingDirectory=/home/stud_root/retsertq \
ExecStart=/usr/bin/python3 -m http.server 8080 --bind 127.0.0.1 \
Restart=on-failure \

[Install]  \
WantedBy=multi-user.target  \


теперь необходимо найти какой процесс заимает 8080 порт\
в голову пришла только команда ss -nltp\
этого оказалось недостаточно пусть даже я и узнал что на порту сидит python3 \
будет что то вроде ps? не помню какую программу применять.\
Да я оказался прав нужно использовать ps  а нужные мне флаги -fp значат -f полная информация а -p только по конкретному pid - индетификатору процесса\
итого команда ss -nltp показала pid 65161 то ест ья посмотрел сокеты или же порты\

а команда ps -fp 65161  выдала полную информацию по конкретному нужному процессу\

мледом я должен убить процесс командой kill 65151\
потом перечитать тексты сервисов systemctl daemon-reload \
далее запустить службу health-service.service \
Не помню правильной команды для этого что то обращающееся к systemctl \
Я был прав нужная мне команда systemctl enable --now health-service.service\
команда добавляет сервис мой в автозапуск и запускает его\

Всё заработало/
нужно дополнительно убедиться что в журнале  появилась запись о последнем запуске моего сервиса.\

то есть сейчас я пишу journalctl -u health-server

Нашел ошибку неправильно назвал службуНужно было не service а server\
необходимо остановить службу
переименовать 
перечитать юниты
и запустить снова
systemctl stop health-service
Не знаю пока как переименовать
systemctl daemon-reload
systemctl enable --now health-server.service
подумал о символьной сылке которая там была ранее и мною ранее была создана
оказыввается её надо удалять . хорощо что вовремя соорентировалсяи обратил внимание.
удалить её1 нужно командой systemctl disable --now health-service.service 
удалить нужно **ДО** того как переименую
так проще
хотел переименовать средствами mc подразумевая что такие средства есть ,но не вышло. \

оказывается есть команда mv старое имя новоеимя \

то есть я использую следующую команду

mv /etc/systemd/system/health-service.service /etc/systemd/system/health-server.service

поменялось!
Далее захотелось проверить и я использовал ls /etc/systemd/system/
но информации было слишщком много и я вспомнил команду grep 
получилось ls /etc/systemd/system/ | grep ;health-'
journalctl -u health-server одну строку с запуском ну и конечно там было указано что запущен сервис из под systemd\

ПОБЕДА!!!

Пока нет ещё нужно явно проверить статус автозапуска службы . Убедится что она не упадет.

для этого используется предположительно команда systemctl is-enable health-server 
Да так и оказлось.

# ПОБЕДА!

Само собой он пережил перезагрузку и я проверил его  помощью systemctl status health-server

УРАААААА

P.S . Потом ещё нужно было явно показать что пользователем от которого запущен процесс является stud_roo.
помогла команда ps -p 1090 -o user

