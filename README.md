# Домашнее задание к занятию "GiLlab" - Сергеев Александр


### Инструкция по выполнению домашнего задания

   1. Сделайте `fork` данного репозитория к себе в Github и переименуйте его по названию или номеру занятия, например, https://github.com/имя-вашего-репозитория/git-hw или  https://github.com/имя-вашего-репозитория/7-1-ansible-hw).
   2. Выполните клонирование данного репозитория к себе на ПК с помощью команды `git clone`.
   3. Выполните домашнее задание и заполните у себя локально этот файл README.md:
      - впишите вверху название занятия и вашу фамилию и имя
      - в каждом задании добавьте решение в требуемом виде (текст/код/скриншоты/ссылка)
      - для корректного добавления скриншотов воспользуйтесь [инструкцией "Как вставить скриншот в шаблон с решением](https://github.com/netology-code/sys-pattern-homework/blob/main/screen-instruction.md)
      - при оформлении используйте возможности языка разметки md (коротко об этом можно посмотреть в [инструкции  по MarkDown](https://github.com/netology-code/sys-pattern-homework/blob/main/md-instruction.md))
   4. После завершения работы над домашним заданием сделайте коммит (`git commit -m "comment"`) и отправьте его на Github (`git push origin`);
   5. Для проверки домашнего задания преподавателем в личном кабинете прикрепите и отправьте ссылку на решение в виде md-файла в вашем Github.
   6. Любые вопросы по выполнению заданий спрашивайте в чате учебной группы и/или в разделе “Вопросы по заданию” в личном кабинете.
   
Желаем успехов в выполнении домашнего задания!
   
### Дополнительные материалы, которые могут быть полезны для выполнения задания

1. [Руководство по оформлению Markdown файлов](https://gist.github.com/Jekins/2bf2d0638163f1294637#Code)

---

### Задание 1

В дополнительном материале к заданию указано, что для инсталляции GitLab требуется как минимум 6GB памяти. При отсутствии у меня таких локальных ресурсов выбрал Yandex Cloud для выполнения домашнего задания.
Все задания ДЗ выполнял на одной облачной ВМ.

В консоли Yandex Cloud создал ВМ с параметрами:
Ubuntu 24.04, Зона доступности ru-central1-d, 15Gb HDD, Intel Ice Lake, 2vCPU, Гарантированная доля vCPU 20%, RAM 6Gb, Прерываемая, Публичный IP-адрес, Группы безопасности Default, Login sergeev, Доступ ssh-ключ
(опытным путем установил, что RAM 4Gb и 10Gb HDD не достаточно).


1. Подключился ssh к ВМ и установил доп. пакеты из указанных в файле Vagrantfile (за исключением sonarqube), проверил готовность служб GitLab:
```
sudo apt-get install -y curl openssh-server ca-certificates tzdata perl
curl -fsSL https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.deb.sh | sudo bash
sudo EXTERNAL_URL="http://158.160.251.133/" apt install -y gitlab-ce
sudo gitlab-rake gitlab:check
sudo gitlab-ctl status
```
![Cкриншот 1](screenshot/screen01.png)

Скопировал временный пароль администратора GitLab из файла /etc/gitlab/initial_root_password. В браузере на локальной ОС открыл сайт GitLab http://158.160.251.133/ и вошел как пользователь root:

![Cкриншот 2](screenshot/screen02.png)

2. Создал в веб-интерфейсе GitLab новый проект и пустой репозиторий в нём с параметрами:
имя=sergeev_project, URL=http://158.160.251.133/ не менял, пользователь=root, Public, без README.md:

![Cкриншот 3](screenshot/screen03.png)

3. В консоли ВМ выполнил регистрацию раннера для своего проекта:
```
sudo docker run -ti --rm --name gitlab-runner \
  --network host \
  -v /srv/gitlab-runner/config:/etc/gitlab-runner \
  -v /var/run/docker.sock:/var/run/docker.sock \
  gitlab/gitlab-runner:latest register
```

Ввел входные параметры:
URL GitLab=http://158.160.251.133/,
токен регистрации=GR13489416vbhNu2NeoJWmsKxg86y,
имя=по умолчанию,
тег=sergeev_tag,
note=for testing,
executor=docker,
docker image=golang:1.17 (потому что sudo docker images показывает версию 1.17)

В консоли ВМ для установки конфигурации раннера для docker-in-docker посмотрел файл конфигурации (в каталоге, отображенном в ВМ: /srv/gitlab-runner/config/config.toml).
Корректировал файл в части параметра volumes (на указанный в дополнительных материалах https://github.com/netology-code/sdvps-materials/blob/main/gitlab/GITLAB.md).

В консоли ВМ выполнил запуск раннера и проверил успешность старта.
В веб-интерфейсе GitLab обновил страницу Runners и увидел инфо о раннере.
```
sudo docker run -d --name gitlab-runner --restart always \
  --network host \
  -v /srv/gitlab-runner/config:/etc/gitlab-runner \
  -v /var/run/docker.sock:/var/run/docker.sock \
  gitlab/gitlab-runner:latest
sudo docker ps -a
```
 
Cкриншоты с настройками раннера в проекте:

![Cкриншот 4](screenshot/screen04.png)

![Cкриншот 5](screenshot/screen05.png)


---

### Задание 2

1. Репозиторий в GitLab сделал через репозиторий локальной ОС.
В локальной ОС клонировал себе репозиторий https://github.com/netology-code/sdvps-materials.git.
Добавил в локальный репозиторий внешний URL, изменив имя ветки на sergeev_origin.
Запушил локальный репозиторий в GitLab. В веб-интерфейсе GitLab проверил его появление в своем проекте:
```
mkdir ~/02042026
git clone https://github.com/netology-code/sdvps-materials.git 8-03-hwd
cd 8-03-hwd/
git remote -v
git remote add sergeev_origin http://158.160.251.133/root/sergeev_project.git
git push sergeev_origin
```
![Cкриншот 6](screenshot/screen06.png)

2. GitLab создает pipeline автоматически при каждом push в репозиторий, если в корне проекта находится файл ".gitlab-ci.yml". Этот YAML-файл описывает этапы (stages), задачи (jobs) и условия их запуска. Runner, настроенный в GitLab, подхватывает конфигурацию и выполняет сценарии (скрипты).
В локальной ОС создал создал файл .gitlab-ci.yml и описал в нём этапы выполнения раннера (на основе кода из дополнительных материалов https://github.com/netology-code/sdvps-materials/blob/main/gitlab/GITLAB.md).
В job указал тег sergeev_tag для выполнения раннера:

![Cкриншот 7](screenshot/screen07.png)

Запушил локальный репозиторий в GitLab.
В веб-интерфейсе GitLab проверил появление файла в репозитории и успешное выполнение pipeline:
```
git add .
git commit -m "add .gitlab-ci.yml"
git push sergeev_origin
```
![Cкриншот 8](screenshot/screen08.png)

![Cкриншот 9](screenshot/screen09.png)

![Cкриншот 10](screenshot/screen10.png)

![Cкриншот 11](screenshot/screen11.png)

![Cкриншот 12](screenshot/screen12.png)

![Cкриншот 13](screenshot/screen13.png)

Для проверки работы механизма изменил в локальном репозитории файл .gitlab-ci.yml (добавил задачу test_job_2) и повторно запушил файл .gitlab-ci.yml в GitLab.
Проверил в веб-интерфейсе GitLab успешность выполнения pipeline:
```
stages:
  - stage_test
  - stage_build

test_job_1:
  stage: stage_test
  image: golang:1.17
  script: 
   - go test .
  tags:
   - sergeev_tag

test_job_2:
  stage: stage_test
  script:
    - echo "Начало работы скрипта..."
    - echo "Текущая ветка - $CI_COMMIT_REF_NAME"
    - echo "Hello, GitLab CI!"
    - echo "Скрипт успешно завершен."
  tags:
    - sergeev_tag

build_job_1:
  stage: stage_build
  image: docker:latest
  script:
   - docker build .
  tags:
   - sergeev_tag
```
![Cкриншот 14](screenshot/screen14.png)

В консоли Yandex Cloud удалил ВМ.
