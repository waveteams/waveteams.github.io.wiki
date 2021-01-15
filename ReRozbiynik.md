```html
<script src="http://waveteams.github.io/rerozbiynik/rerozbiynik.js"></script>
```

### Код выше небоходимо вставить после `</body>` для корректного функционирования ReRozbiynik

```html
<button onclick="captcha('grant', 'deny')"></button>
```

### Это код кнопки, которая вызывает капчу. 

### Замените `grant` на адрес страницы, которая должна будет открыта если вы разгадали капчу.

### Замените `deny` на адрес страницы, которая должна будет открыта если вы не разгадали капчу. 


### Символ `@` означает, что перенаправления не будет, а будет показано уведомление.

### Пример кода:
```html
<script src="http://waveteams.github.io/rerozbiynik/rerozbiynik.js"></script>
<button onclick="captcha('solved.html', '@')"></button>
```

### При разгадке капчи пользователь будет перекинут на `solved.html`, а если не разгадает - получит об этом уведомление