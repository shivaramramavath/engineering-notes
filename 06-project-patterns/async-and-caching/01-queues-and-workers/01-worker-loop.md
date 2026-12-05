# Worker Loop

```pseudo
FUNCTION workerLoop(queue, handler, shutdownSignal)
    WHILE NOT shutdownSignal.isTriggered()
        job = CALL queue.claimNext(leaseDuration = SECONDS(30))
        IF job IS NULL
            SLEEP(200ms)
            CONTINUE
        END IF
        TRY
            CALL handler.process(job)
            CALL queue.ack(job.id, job.leaseToken)
        CATCH err
            CALL queue.nackWithBackoff(job.id, job.leaseToken, err)
        END TRY
    END WHILE
END FUNCTION
```
