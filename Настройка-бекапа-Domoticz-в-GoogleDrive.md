### Настройка бекапа Domoticz в GoogleDrive

Исходники [GDrive](https://github.com/prasmussen/gdrive)

Проверялось на **Raspberry PI3** и **NanoPi Neo2**

Выбираем из списка дистрибутив gdrive для своей системы. Копируем его урл. Для Raspberry это **gdrive-linux-rpi** с урлом https://docs.google.com/uc?id=0B3X9GlR6EmbnVXNLanp4ZFRRbzg

устанавливаем, даем права на исполнение (возможно понадобиться права su, запускаем как sudo):

`sudo wget -O drive https://docs.google.com/uc?id=0B3X9GlR6EmbnVXNLanp4ZFRRbzg`

`sudo mv drive /usr/sbin/drive`

`sudo chmod +x /usr/sbin/drive`

запускаем с любым аргументом для запуска процесса авторизации:

`drive list`  
>Authentication needed  
Go to the following url in your browser:  
https://accounts.google.com/o/oauth2/auth?access_type=offline&client_id=367116221053-7n0vf5akeru7on6o2fjinrecpdoe99eg.apps.googleusercontent.com&redirect_uri=urn%3Aie...........    
>
>Enter verification code:  

копируем ссылку и открываем в браузере, если уже зарегистрированы в Google, если нет регистрируем Google accont, даем разрешения:


![](http://cs5-2.4pda.to/10511792.png)

получим билет, копируем его и вставляем обратно в консоль:

![](http://cs5-2.4pda.to/10511793.png)

создаем архив всей папки Domoticz

`sudo tar -czvf backup_domoticz.tar.gz ~/domoticz`  

и закидываем в GDrive

`drive upload backup_domoticz.tar.gz`

можно создать скрипт, например gdrive_backup_domoticz.sh

`nano gdrive_backup_domoticz.sh`

>#! /bin/sh  
>  
>tar -czvf backup_domoticz.tar.gz /home/pi/domoticz  
>drive upload backup_domoticz.tar.gz  

и расписание:

`crontab -e`  

`0 4 * * * /home/pi/gdrive_backup_domoticz.sh`


### Изменение пользователя Google на другой

удаляем  
`sudo cd /home/$user/.gdrive/ && rm *`

снова запускаем с любым аргументом для запуска процесса авторизации:

`drive list`  
>Authentication needed  
Go to the following url in your browser:  
https://accounts.google.com/o/oauth2/auth?access_type=offline&client_id=367116221053-7n0vf5akeru7on6o2fjinrecpdoe99eg.apps.googleusercontent.com&redirect_uri=urn%3Aie...........    
>
>Enter verification code:

повторяем все что выше описано
