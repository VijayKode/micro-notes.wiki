# Nested Classes in Java

## 1. Overview

Nested classes in Java are divided into two categories:

- **Static** → **Static Nested Class**
- **Non-Static** → **Inner Class**

## 2. Non-Static Nested Classes (Inner Classes)

- Inner classes **have access** to other members of the enclosing class, even if they are declared `private`.
- As with instance methods and variables, an inner class is **associated with an instance** of its enclosing class.
- Because an inner class is associated with an instance, it **cannot define static members** (From Java 16 onwards, static final constants are allowed).
- Objects of an inner class **must be created within an instance** of the outer class.

### 2.1 Example

```java
class OuterClass {
    private int outerField = 10;
    
    class InnerClass {
        void display() {
            System.out.println("Outer Field: " + outerField);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        OuterClass outer = new OuterClass();
        OuterClass.InnerClass inner = outer.new InnerClass();
        inner.display();
    }
}
```

### 2.2 Accessing Enclosing Class Variables

If an inner class has a variable with the same name as one in the enclosing class, it **shadows** the enclosing class variable. To access the outer class variable explicitly:

```java
EnclosingClass.this.variableName;
```

### 2.3 Variable Scope

- Before Java 8, variables in enclosing methods had to be explicitly `final` if accessed within an inner class.
- From Java 8 onwards, **effectively final** variables can be used (i.e., variables that are not modified after initialization).

  **Why This Rule Exists?**
  - Inner classes and lambda expressions capture variables.
  - If a variable changes after being captured, it can lead to unexpected behavior.
  - Java enforces the effectively final rule to avoid such issues.

### 2.4 Allowed Modifiers for Inner Classes

- `private`, `public`, `protected`, `default`

---

## 3. Static Nested Classes

- **They do not require an instance** of the outer class.
- They **can access all static members** of the enclosing class.
- Unlike inner classes, they **can have static methods**.

### 3.1 Example

```java
class OuterClass {
    static int staticVar = 20;

    static class StaticNestedClass {
        void display() {
            System.out.println("Static Variable: " + staticVar);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        OuterClass.StaticNestedClass nested = new OuterClass.StaticNestedClass();
        nested.display();
    }
}
```

### 3.2 Allowed Modifiers for Static Nested Classes

- `private`, `public`, `protected`, `default`

---

## 4. Local Inner Classes

- Defined **within a method**.
- Cannot have **static** members.
- Cannot have custom constructors.
- Can **only use final or effectively final local variables** from the enclosing method.

### 4.1 Example

```java
class OuterClass {
    void myMethod() {
        class LocalInner {
            void display() {
                System.out.println("Inside Local Inner Class");
            }
        }
        LocalInner local = new LocalInner();
        local.display();
    }
}
```

### 4.2 Allowed Modifiers for Local Inner Classes

- `public`, `default`

---

## 5. Anonymous Inner Classes

Anonymous inner classes are **defined inline** and used for:

1. **Subclassing a class**
2. **Implementing an interface**
3. **They don't have constructors because they don't have class name**
4. **They cant have static members, because they don't have class name**

### 5.1 Example as a Subclass

```java
abstract class Person {
    abstract void greet();
}

public class Main {
    public static void main(String[] args) {
        Person p = new Person() {
            void greet() {
                System.out.println("Hello from Anonymous Class");
            }
        };
        p.greet();
    }
}
```

### 5.2 Example as an Interface Implementation

```java
interface Animal {
    void makeSound();
}

public class Main {
    public static void main(String[] args) {
        Animal dog = new Animal() {
            public void makeSound() {
                System.out.println("Bark!");
            }
        };
        dog.makeSound();
    }
}
```

---

## 6. Summary Table

| Nested Class Type       | Instance Required? | Access Enclosing Members?  | Can Have Static Members?                                    | Modifiers Allowed                           |
| ----------------------- | ------------------ | -------------------------- | ----------------------------------------------------------- | ------------------------------------------- |
| **Inner Class**         | ✅ Yes              | ✅ Yes                      | ❌ No (But from Java 16 static final constants are allowed.) | `private`, `public`, `protected`, `default` |
| **Static Nested Class** | ❌ No               | ❌ No (Only static members) | ✅ Yes                                                       | `private`, `public`, `protected`, `default` |
| **Local Inner Class**   | ✅ Yes              | ✅ Yes                      | ❌ No                                                        | `public`, `default`                         |
| **Anonymous Class**     | ✅ Yes              | ✅ Yes                      | ❌ No                                                        | None (Declared inline)                      |

---

## 7. Key Takeaways

✔ Inner classes **require** an instance of the enclosing class.\
✔ Static nested classes **do not** require an instance and can have static methods.\
✔ Local inner classes **exist within methods** and can only access final/effectively final variables.\
✔ Anonymous classes **are used for quick, one-time implementations**.

---

