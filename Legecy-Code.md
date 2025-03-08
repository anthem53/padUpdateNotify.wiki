# Singleton Thread Mode.
```
def schedule_event_notify():
    log.info("이벤트 크롤링 스케줄이 시작되었습니다.")
    #schedule.every().day.at("18:30").do(notify_event_job)
    schedule.every(1).minutes.do(notify_event_job)
    while True:
        schedule.run_pending()
        time.sleep(1)

def getTaskJobThread():
    return threading.Thread(target=schedule_event_notify)

```