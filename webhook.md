CrowdTruth webhook. Command can be called from command line:

```
  php artisan ctWebhook:call
```

Command can also be called as a scheduled task:
```
  php artisan scheduled:run
```

**NOTE**: *php artisan scheduled:run* must be added to crontab to run all scheduled tasks. See https://github.com/Indatus/dispatcher/tree/1.4#Cron for more info.