## Проверка состояния `celery`

### Статус воркеров

```
/www/www.sewing-world.ru$ celery -A sewingworld status
```

### Список выполняемых задач

```
/www/www.sewing-world.ru$ celery -A sewingworld inspect active
```

### События в реальном времени

```
/www/www.sewing-world.ru$ celery -A sewingworld events
```

### Длина и содержимое очереди

```
$ redis-cli -n 0 llen {queue}
$ redis-cli -n 0 lrange {queue} 0 -1
```