Цель - получение прав доступа пользователя root

Решение:
1.Ищем IP жертвы
```bash
  sudo netdiscover -r 10.0.2.0/24
```
Вывод: 10.0.2.5

2.Сканируем порты жертвы:
```
  nmap -sC -sV -A -oN double_trouble_nmap 10.0.2.5
```
Вывод:
<img width="1443" height="367" alt="image" src="https://github.com/user-attachments/assets/85caa318-dad2-4797-8c1e-30dd3fa1d618" />

