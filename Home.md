Welcome to the coding-road wiki!
import io.micrometer.core.annotation.Timed;
import io.micrometer.core.instrument.Counter;
import io.micrometer.core.instrument.MeterRegistry;
import io.micrometer.core.instrument.Timer;
import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Pointcut;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;

@Aspect
@Component
public class PurchasePaymentMonitorAspect {

    private final MeterRegistry meterRegistry;
    private final Counter purchasePaymentRequestsCounter;
    private final Counter purchasePaymentErrorsCounter;
    private final Timer purchasePaymentDurationTimer;

    @Autowired
    public PurchasePaymentMonitorAspect(MeterRegistry meterRegistry) {
        this.meterRegistry = meterRegistry;
        this.purchasePaymentRequestsCounter = Counter.builder("purchase_payment_requests_total")
                .description("Total number of purchase payment requests")
                .register(meterRegistry);

        this.purchasePaymentErrorsCounter = Counter.builder("purchase_payment_errors_total")
                .description("Total number of purchase payment errors")
                .register(meterRegistry);

        this.purchasePaymentDurationTimer = Timer.builder("purchase_payment_duration_seconds")
                .description("Duration of purchase payment requests")
                .register(meterRegistry);
    }

    @Pointcut("execution(* com.example.service.PurchasePaymentService.processPurchasePayment(..))")
    public void processPurchasePayment() {}

    @Around("processPurchasePayment() && @annotation(timed)")
    public Object monitorPurchasePayment(ProceedingJoinPoint joinPoint, Timed timed) throws Throwable {
        try {
            purchasePaymentRequestsCounter.increment();
            Timer.Sample timerSample = Timer.start(meterRegistry);
            Object result = joinPoint.proceed();
            timerSample.stop(purchasePaymentDurationTimer);
            return result;
        } catch (Exception e) {
            purchasePaymentErrorsCounter.increment();
            throw e;
        }
    }
}
