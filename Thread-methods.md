**Java Thread Synchronization Notes**

### 1. `join()`
- **Purpose**: Makes the current thread wait until another thread completes.
- **Use Case**: Ensuring one thread finishes before continuing execution.
- **Example:**
  ```java
  Thread t = new Thread(() -> {
      System.out.println("Thread started...");
      try { Thread.sleep(2000); } catch (InterruptedException e) {}
      System.out.println("Thread finished.");
  });
  t.start();
  t.join(); // Main thread waits for t to finish
  System.out.println("Main thread continues.");
  ```

### 2. `wait()`
- **Purpose**: Causes a thread to release the lock and enter a waiting state.
- **Must be used inside a synchronized block.**
- **Example:**
  ```java
  synchronized (obj) {
      obj.wait(); // Releases lock and waits
  }
  ```

### 3. `notify()`
- **Purpose**: Wakes up a single thread waiting on the object's `wait()`.
- **Example:**
  ```java
  synchronized (obj) {
      obj.notify(); // Wakes up one waiting thread
  }
  ```

### 4. `notifyAll()`
- **Purpose**: Wakes up all threads waiting on the object's `wait()`.
- **Example:**
  ```java
  synchronized (obj) {
      obj.notifyAll(); // Wakes up all waiting threads
  }
  ```

### 5. `interrupt()`
- **Purpose**: Signals a thread to stop execution, but it does not forcefully terminate it.
- **Use Case**: Stopping a thread gracefully when it is sleeping, waiting, or in a long-running loop.
- **Example:**
  ```java
  class Worker extends Thread {
      public void run() {
          while (!Thread.currentThread().isInterrupted()) {
              try {
                  System.out.println("Working...");
                  Thread.sleep(1000);
              } catch (InterruptedException e) {
                  System.out.println("Interrupted! Stopping thread.");
                  break;
              }
          }
      }
  }
  
  public class InterruptExample {
      public static void main(String[] args) throws InterruptedException {
          Worker worker = new Worker();
          worker.start();
          Thread.sleep(3000);
          worker.interrupt(); // Request the thread to stop
      }
  }
  ```

### 6. `ReentrantLock`
- **Purpose**: Alternative to `synchronized`, provides more flexibility like **tryLock()**, **lockInterruptibly()**.
- **Example:**
  ```java
  ReentrantLock lock = new ReentrantLock();
  lock.lock();
  try {
      // Critical section
  } finally {
      lock.unlock();
  }
  ```

### 7. `Condition`
- **Purpose**: Used with `ReentrantLock` for more advanced wait/notify mechanisms.
- **Example:**
  ```java
  ReentrantLock lock = new ReentrantLock();
  Condition condition = lock.newCondition();
  
  lock.lock();
  try {
      condition.await(); // Waits until signaled
      condition.signal(); // Wakes up one waiting thread
      condition.signalAll(); // Wakes up all waiting threads
  } finally {
      lock.unlock();
  }
  ```

###Thread.Yield():

it hints the schedular to allow other thread to get chance. it does not hold any locks.

