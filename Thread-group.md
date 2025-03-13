# ThreadGroup in Java

## 1. What is ThreadGroup in Java?
ThreadGroup in Java is a mechanism to group multiple threads into a single unit for **better management and control**. It allows managing multiple threads as a unit instead of handling them individually.

## 2. Why use ThreadGroup?
- Helps in **organizing related threads**.
- Allows setting a **priority** for a group of threads.
- Provides a way to **interrupt multiple threads** at once.
- Can enforce a **security policy** on a set of threads.

## 3. Creating a ThreadGroup
A `ThreadGroup` can be created using the constructor:

```java
ThreadGroup group = new ThreadGroup("MyThreadGroup");
```

Creating a thread within a `ThreadGroup`:

```java
Thread t1 = new Thread(group, () -> {
    System.out.println("Thread running in group: " + Thread.currentThread().getThreadGroup().getName());
});
```

## 4. ThreadGroup Methods

| Method | Description |
|--------|------------|
| `activeCount()` | Returns the number of active threads in the group. |
| `activeGroupCount()` | Returns the number of active thread groups. |
| `enumerate(Thread[] list)` | Copies active threads into the provided array. |
| `getMaxPriority()` | Returns the maximum priority of the group. |
| `setMaxPriority(int priority)` | Sets the maximum priority of the group. |
| `interrupt()` | Interrupts all threads in the group. |

## 5. Example Usage

```java
class MyTask implements Runnable {
    public void run() {
        System.out.println(Thread.currentThread().getName() + " is running");
    }
}

public class ThreadGroupExample {
    public static void main(String[] args) {
        ThreadGroup tg = new ThreadGroup("MyGroup");
        
        Thread t1 = new Thread(tg, new MyTask(), "Thread-1");
        Thread t2 = new Thread(tg, new MyTask(), "Thread-2");
        
        t1.start();
        t2.start();
        
        System.out.println("Active Threads: " + tg.activeCount());
        tg.interrupt(); // Interrupt all threads in the group
    }
}
```

## 6. ThreadGroup Hierarchy
A `ThreadGroup` can have **subgroups**, forming a hierarchy.

```java
ThreadGroup parentGroup = new ThreadGroup("ParentGroup");
ThreadGroup childGroup = new ThreadGroup(parentGroup, "ChildGroup");
```

## 7. Key Points
- `ThreadGroup` is useful for managing related threads as a unit.
- It does **not provide thread isolation** like `ThreadPoolExecutor`.
- Threads in a group **inherit priority** from the group.
- Groups **cannot be destroyed explicitly** (they get garbage collected when empty).

## 8. When to Use ThreadGroup?
- When managing a **fixed set of threads** with similar behavior.
- When you need to **interrupt multiple threads at once**.
- When you want to **log or monitor multiple threads** easily.

**⚠️ Note:** `ThreadGroup` is **not widely used in modern Java**. For better control and flexibility, `ExecutorService` from `java.util.concurrent` is recommended.
