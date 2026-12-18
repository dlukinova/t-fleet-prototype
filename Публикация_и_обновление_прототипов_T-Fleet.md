# Публикация и обновление прототипов T-Fleet на GitHub Pages

Инструкция для команды Топлива В2В: как выложить прототипы интерфейсов T-Fleet в открытый доступ для CustDev-тестирования и как вносить в них изменения.

## 1. Зачем это нужно

Прототипы T-Fleet выкладываются на бесплатный хостинг статики **GitHub Pages**, чтобы показывать их клиентам на кастдев-интервью. Доступ ограничен **паролем** (клиентская защита) — её достаточно для теста, но не для реальных данных.

- Лендинг: `https://dlukinova.github.io/t-fleet-prototype/`
- Онбординг (пустой ЛК): `https://dlukinova.github.io/t-fleet-prototype/T-Fleet_v1_onboarding_taiga.html`
- Управление топливными расходами: `https://dlukinova.github.io/t-fleet-prototype/T-Fleet_v2_demo_taiga.html`

**Пароль:** `1004` (меняется — см. раздел 5).

## 2. Где лежат файлы

| Что | Путь |
|---|---|
| Исходные прототипы (4 файла) | `t-fleet-prototype/` |
| Деплой-копии (с гейтом) + лендинг | `t-fleet-prototype-gh/` |
| Git-репозиторий для публикации | `t-fleet-prototype-gh/` (ветка `main`) |

Исходники **не редактируются при деплое** — публикуются Taiga-версии:
- `T-Fleet_v1_onboarding_taiga.html` — онбординг
- `T-Fleet_v2_demo_taiga.html` — демо расходов

## 3. Требования (делается один раз)

- GitHub-аккаунт **`dlukinova`** (владелец репозитория).
- **Personal Access Token** с правом `repo`. Где взять:
  1. `https://github.com/settings/tokens` → **Generate new token** → **Tokens (classic)**.
  2. Note: например `nessy-deploy`; Expiration: на время работы (напр. 7 дней).
  3. Отметить scope **`repo`** → **Generate token**.
  4. Токен вида `ghp_...` показывается один раз — скопировать.
- Доступ к терминалу с установленными `git` и `curl`.
  > SSH к GitHub и CLI `gh` в корпоративной среде обычно недоступны — используется HTTPS-пуш с токеном.

## 4. Первичная публикация

1. Скопировать Taiga-версии прототипов в деплой-папку и **встроить пароль-гейт** перед `</body>` (код гейта — раздел 5).
2. Создать `index.html`-лендинг со ссылками на прототипы.
3. Инициализировать репозиторий и закоммитить:
   ```bash
   cd t-fleet-prototype-gh
   git init -b main
   git config user.name "dlukinova"
   git config user.email "d.lukinova@example.com"
   git add .
   git commit -m "T-Fleet prototypes (password-gated)"
   ```
4. Создать репозиторий на GitHub (публичный) — через UI **New repository** с именем `t-fleet-prototype` (без README) или через API.
5. Запушить:
   ```bash
   git remote add origin "https://dlukinova:<ТОКЕН>@github.com/dlukinova/t-fleet-prototype.git"
   git push -u origin main
   # сразу убрать токен из конфига:
   git remote set-url origin "https://github.com/dlukinova/t-fleet-prototype.git"
   ```
6. Включить GitHub Pages: **Repo → Settings → Pages → Source: Deploy from a branch → main → / (root)** → Save.
7. Дождаться публикации (1–3 мин) и проверить, что `https://dlukinova.github.io/t-fleet-prototype/` отвечает 200.

**После деплоя токен отозвать:** `https://github.com/settings/tokens` → Delete.

## 5. Пароль-гейт

Клиентская JS-защита, инжектится перед `</body>` каждого прототипа и лендинга. Повторяет референс `poluyanoff.github.io/seller-mps/main/`.

**Параметры:**
- Пароль: `1004`
- Ключ `localStorage`: `tfleet-proto-unlocked-at`
- Действует: 15 минут (переменная `TTL = 15*60*1000`)
- При неверном пароле: «Неверный пароль»

**Как сменить пароль:** в коде гейта (во всех трёх файлах деплой-папки) заменить значение `PASS='1004'` на новый пароль и пере-запушить.

**Код гейта (вставлять перед `</body>`):**

```html
<!-- PROTOTYPE PASSWORD GATE -->
<style id="pgate-css">
#pgate{position:fixed;inset:0;z-index:2147483647;background:#fff;display:flex;align-items:center;justify-content:center;padding:16px;box-sizing:border-box;font-family:-apple-system,'Segoe UI',Roboto,Arial,sans-serif}
#pgate .pg-card{width:320px;display:flex;flex-direction:column;gap:14px}
#pgate h1{margin:0;font-size:20px;line-height:28px;color:#101828}
#pgate input{padding:10px 12px;font-size:16px;border:1px solid #d7dde8;border-radius:8px;outline:none;box-sizing:border-box;width:100%}
#pgate input:focus{border-color:#0044ff;box-shadow:0 0 0 3px rgba(0,68,255,.15)}
#pgate input.err{border-color:#f5222d}
#pgate .pg-err{color:#f5222d;font-size:13px;min-height:18px;margin:0}
#pgate button{padding:12px;font-size:16px;border:0;border-radius:8px;background:#0044ff;color:#fff;cursor:pointer;width:100%}
#pgate button:hover{background:#0033cc}
</style>
<div id="pgate"><form class="pg-card" id="pgform">
<h1>Введите пароль</h1>
<input type="password" id="pgpass" placeholder="Пароль" autocomplete="off" autofocus>
<p class="pg-err" id="pgerr"></p>
<button type="submit">Войти</button>
</form></div>
<script>
(function(){
  var KEY='tfleet-proto-unlocked-at', PASS='1004', TTL=15*60*1000;
  function unlocked(){try{return Date.now()-Number(localStorage.getItem(KEY))<TTL}catch(e){return false}}
  var g=document.getElementById('pgate');
  if(unlocked()){if(g)g.remove();return;}
  var form=document.getElementById('pgform'),pass=document.getElementById('pgpass'),err=document.getElementById('pgerr');
  form.addEventListener('submit',function(e){
    e.preventDefault();
    if(pass.value===PASS){try{localStorage.setItem(KEY,String(Date.now()))}catch(_){}var gg=document.getElementById('pgate');if(gg)gg.remove();}
    else{err.textContent='Неверный пароль';pass.classList.add('err');pass.value='';pass.focus();}
  });
  pass.addEventListener('input',function(){err.textContent='';pass.classList.remove('err');});
})();
</script>
```

## 6. Обновление прототипов

1. Внести правки в исходник в `t-fleet-prototype/` (или сразу в деплой-копию в `t-fleet-prototype-gh/`).
2. Если правилась исходная версия — перекопировать в деплой-папку и заново встроить гейт (при замене файла гейт затирается).
3. Закоммитить и запушить:
   ```bash
   cd t-fleet-prototype-gh
   git add .
   git commit -m "Обновление прототипа"
   git push
   ```
4. Дождаться пересборки Pages (1–3 мин) и проверить в браузере.
   > Если нужно сменить пароль — меняем `PASS` в гейте во всех файлах перед пушем.

## 7. Безопасность

- Защита **клиентская** (JS + localStorage) — файлы на GitHub Pages доступны всем. Не размещать реальные данные клиентов.
- Токен GitHub даёт доступ к аккаунту — использовать только для пуша и **отзывать сразу после деплоя**.
- Логин/пароль пользователя Т-Банка в токен не входит — аутентификация на wiki/внутренних системах не затрагивается.