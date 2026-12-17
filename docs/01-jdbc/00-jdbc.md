# JDBC 原生的能力


## 嵌套事务
在 JDBC 中,如果同一个 Connection 已经开启了一个事务,再通过 Connection#setSavepoint() 创建保存点,实现的是嵌套事务的部分回滚能力,而不是真正意义上的独立事务.
```text
Connection conn = dataSource.getConnection();
try {
    conn.setAutoCommit(false);
    // 外层事务开始
    statement.executeUpdate("INSERT INTO account ...");
    // 创建保存点,相当于嵌套事务的起点🎯🎯🎯🎯
    Savepoint savepoint = conn.setSavepoint();
    try {
        statement.executeUpdate("UPDATE account ...");
        // 模拟业务异常
        throw new RuntimeException("业务异常");
    } catch (Exception e) {
        // 回滚到保存点🎯🎯🎯
        conn.rollback(savepoint);
    }

    // 外层事务继续执行
    statement.executeUpdate("UPDATE account ...");

    // 提交整个事务🎯🎯🎯
    conn.commit();
} catch (Exception e) {
    conn.rollback();
} finally {
    conn.close();
}
```

## 独立事务

如果需要真正的独立事务,通常需要使用另一个 Connection
```text
// 外层事务
Connection conn1 = dataSource.getConnection();
conn1.setAutoCommit(false);

try {
    statement1.executeUpdate("UPDATE account ...");

    // 独立事务：使用另一个 Connection
    Connection conn2 = dataSource.getConnection();
    conn2.setAutoCommit(false);

    try {
        statement2.executeUpdate("INSERT INTO operation_log ...");
        conn2.commit();
    } catch (Exception e) {
        conn2.rollback();
    } finally {
        conn2.close();
    }
    conn1.commit();
} catch (Exception e) {
    conn1.rollback();
} finally {
    conn1.close();
}
```

## 嵌套事务和独立事务的区别

三种事务的区别
```text
机制	        Connection	    能否独立提交	    能否独立回滚
普通事务	    同一个	        是	            是
嵌套事务    	同一个	        否	            可以回滚到保存点
独立事务	    不同	            是	            是
```


## spring-jdbc设计
```text
JDBC 原生的能力决定了spring如何设计框架.



以MySQL举例

1. 同一 Connection 同一时刻,MySQL 只允许存在一个活跃物理事务
        不存在数据库层面父子事务、多层独立事务,所有操作都归属这一个事务.
2. 原生支持 Savepoint 保存点机制
        在同一个大事务内部,可以标记多个点位,实现局部回滚：
            设置保存点：标记事务可以回滚到哪一步
            回滚到保存点：只撤销该点位之后的所有 SQL 修改,点位之前的数据保留不变
            全程不会结束整个大事务,依旧可以继续执行业务,最后统一整体 commit/rollback
3. 行为边界
        可以回滚局部、不支持局部单独提交
        事务内任意位置调用commit,直接终结整个事务,所有保存点全部失效
        
备注:
事务在提交前,事务内SQL都是串行执行,并写入事务缓冲区.
```

```text
💥💥💥 正是由于jdbc的Savepoint保存点只能串行使用,Spring决定了通过ThreadLocal来实现事务机制.

如果使用 Spring 的事务管理机制,PROPAGATION_NESTED 和 PROPAGATION_REQUIRES_NEW 就分别对应这两种思路：
PROPAGATION_NESTED：通过 JDBC Savepoint 实现嵌套事务.
PROPAGATION_REQUIRES_NEW：挂起外层事务,使用独立的事务资源(通常是另一个 Connection)开启新事务.
```