### check-list
Настройка репозитория и создание Pull Request, необходимо выполнить следующие действия (по порядку):
* Нажмите на зелёную кнопку **«Use this template»** на странице данного репозитория.
* Подождите пока сгенерируется новый репозиторий на основе текущего.
* Новый репозиторий должен быть **публичным**.
* Склонируйте репозиторий (например `test`):
```bash
$ git clone https://github.com/vskurikhin/test.git
```
* Создайте ветку
```bash
$ cd test
$ git checkout -b issue-1
```
* Проверьте, что следующие команды завершаются успешно:
```bash
$ cd issue-1
$ golangci-lint run .
$ go test -v -count=1 -race -timeout=1m .
$ ./test.sh # При наличии
```
Это те команды, которые запускаются в CI (см. `.github/workflows/tests.yml`).

* Зафиксируйте изменения и запушьте ветку в репозиторий:
```bash
$ git commit -am "Completed"
$ git push --set-upstream origin issue-1
...
remote: Create a pull request for 'issue-1' on GitHub by visiting:
remote:      https://github.com/vskurikhin/test/pull/new/issue-1
```
* Как видно выше, GitHub предложит вам URL для создания пулл реквеста, пройдите по нему.

* Допишите в конец URL параметр вида `&template=check_list.md` и нажмите Enter -
PR обновится в соответствии с одним из [шаблонов](https://github.com/vskurikhin/test/tree/main/.github/PULL_REQUEST_TEMPLATE).

* Нажмите кнопку «Create pull request».