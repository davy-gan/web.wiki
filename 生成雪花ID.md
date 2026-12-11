````java
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Component;

import java.net.InetAddress;

@Slf4j
@Component
public class AutoWorkerIdSnowflake {

    // 起始时间：2020-01-01（毫秒）
    private static final long START_TIMESTAMP = 1577808000000L;

    // workerId 10bit(0~1023) + 序列 13bit(8192/ms)，合计 23bit 与旧版(7+16)一致：
    // 时间戳左移位数不变，生成的 ID 仍为 19 位正整数，node_event/task/link_record 等表的列与索引无需任何变更
    private static final long WORKER_ID_BITS = 10;  // 槽位扩到 1024，降低 K8s 多 Pod hostname 哈希撞槽导致主键冲突的概率
    private static final long SEQUENCE_BITS = 13;   // 每毫秒支持 8192 个序号，现网峰值远低于此；溢出时自动等待下一毫秒

    private static final long MAX_WORKER_ID = ~(-1L << WORKER_ID_BITS);

    private static final long WORKER_ID_SHIFT = SEQUENCE_BITS;
    private static final long TIMESTAMP_SHIFT = WORKER_ID_BITS + SEQUENCE_BITS;

    private final long workerId;

    private long lastTimestamp = -1L;
    private long sequence = 0L;

    public AutoWorkerIdSnowflake() {
        this.workerId = calcWorkerId();
        System.out.println("Auto WorkerId = " + this.workerId);
    }

    /**
     * 自动 workerId（0~1023）
     */
    private long calcWorkerId() {
        try {
            String hostname = InetAddress.getLocalHost().getHostName();
            long hash = hostname.hashCode();
            long wid = Math.abs(hash % (MAX_WORKER_ID + 1));
            return wid;
        } catch (Exception e) {
            // 冗余：失败时随机
            return System.currentTimeMillis() % (MAX_WORKER_ID + 1);
        }
    }

    /**
     * 核心方法：获取 long 类型 ID
     */
    public synchronized long nextId() {
        long curr = System.currentTimeMillis();

        if (curr < lastTimestamp) {
            throw new RuntimeException("Clock moved backwards!");
        }

        if (curr == lastTimestamp) {
            sequence = (sequence + 1) & ((1L << SEQUENCE_BITS) - 1);
            if (sequence == 0) {
                curr = waitNextMillis(curr);
            }
        } else {
            sequence = 0;
        }

        lastTimestamp = curr;

        long timestampPart = (curr - START_TIMESTAMP) << TIMESTAMP_SHIFT;
        long workerIdPart = workerId << WORKER_ID_SHIFT;
        long sequencePart = sequence;
        log.info("手动生成的ID为:{}", timestampPart | workerIdPart | sequencePart);
        return timestampPart | workerIdPart | sequencePart;
    }

    private long waitNextMillis(long lastTimestamp) {
        long curr = System.currentTimeMillis();
        while (curr <= lastTimestamp) {
            curr = System.currentTimeMillis();
        }
        return curr;
    }
}
````