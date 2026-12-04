# Lab 1 - Git
Цель работы: ознакомиться с системой контроля версий git.
Требования: 
1.Создать репозиторий
2.Сделать коммит
3.Добавить удалённый репозиторий
4.Запушить локальные коммиты в удалённый репозиторий


# Ход работы:
1.	Создание локального репозитория
В домашней директории был создан каталог tp-labs/laba1. Команда git init инициализировала локальный репозиторий и создала служебную папку .git. Основная ветка получила имя main.
<img width="756" height="159" alt="image" src="https://github.com/user-attachments/assets/88c53331-d674-4d5f-b086-740152e4d155" />


 

2.	Создание файла и подготовка изменений
Был создан файл README.md с заголовком «Lab 1 - Git». Команда git status показала, что файл находится в разделе Untracked files, то есть ещё не отслеживается Git.
 <img width="992" height="316" alt="image" src="https://github.com/user-attachments/assets/99870b26-8240-4393-9ac1-ac0fd4b7478e" />

Затем файл был добавлен в индекс командой git add README.md. После этого git status показал файл в разделе Changes to be committed, то есть подготовленным к следующему коммиту. При добавлении файла появилось предупреждение о преобразовании окончаний строк LF/CRLF; оно не является ошибкой и не препятствует выполнению работы.
<img width="992" height="334" alt="image" src="https://github.com/user-attachments/assets/ecc04259-fdf4-49da-8e60-d32891b43e9e" />



 
3.	Сохранение изменений в истории
Первый коммит был создан с сообщением Initial commit. После этого команда git status показала nothing to commit, working tree clean, то есть незафиксированных изменений не осталось.

<img width="879" height="298" alt="image" src="https://github.com/user-attachments/assets/3cdc496b-a225-4415-98f8-0440555cb711" />

 
Команда git log --oneline вывела историю в кратком виде. Идентификатор первого коммита — 8fe2cfb. 
<img width="912" height="119" alt="image" src="https://github.com/user-attachments/assets/ae913fb2-ee65-4c0a-b2d1-87184fd4f7da" />


4.	Настройка SSH-подключения
Для подключения к GitHub использовался существующий SSH-ключ. Публичный ключ id_rsa.pub был добавлен в настройки GitHub; приватный ключ не передавался. 


5.	Привязка удалённого репозитория
На GitHub был создан публичный репозиторий tp-laba1. Команда git remote add origin сохранила его SSH-адрес под именем origin, а git remote -v подтвердила настройку адресов для получения и отправки изменений.
<img width="992" height="145" alt="image" src="https://github.com/user-attachments/assets/9ab8b091-0b30-4712-a3a3-0c4dcf0cf538" />


6.	Отправка изменений на GitHub
Локальная ветка main была отправлена в удалённый репозиторий. Параметр -u установил отслеживание ветки origin/main. После обновления страницы GitHub отображаются файл README.md и коммит Initial commit с хешем 8fe2cfb. Таким образом подтверждена публикация изменений.
<img width="992" height="547" alt="image" src="https://github.com/user-attachments/assets/cde8c6fc-dbee-490b-bdf1-8134f909d7bf" />

 


Вывод
В ходе лабораторной работы создан локальный репозиторий Git, добавлен в индекс и зафиксирован файл README.md, настроена SSH-аутентификация и связь с удалённым репозиторием. Первый коммит успешно опубликован на GitHub.

