# Understanding Recursion in Java

Let's understand recursion from the basics. These concepts are connected, so we'll learn them in order:

* Understanding recursion
* Infinite recursion
* Memory management and call stack
* Base condition
* Recursion tree
* Summary of recursion

---

## 1. Understanding Recursion

### What is recursion?
**Recursion** is a programming technique in which a function calls itself to solve a problem. Instead of solving the entire problem at once, we break it into smaller versions of the same problem and solve them one by one.

For example, imagine we want to print numbers from `1` to `5`. We can use a loop, but we can also use recursion:

```java
class Main {
    static void print(int n) {
        if (n == 0) {
            return;
        }
        print(n - 1);
        System.out.println(n);
    }

    public static void main(String[] args) {
        print(5);
    }
}
```

**Output:**
```text
1
2
3
4
5
```

### How does it work?
When we call `print(5)`, the function calls itself with a smaller value each time:
* `print(5)` calls `print(4)`
* `print(4)` calls `print(3)`
* `print(3)` calls `print(2)`
* `print(2)` calls `print(1)`
* `print(1)` calls `print(0)`

When `n` becomes `0`, the function stops making recursive calls. After that, the pending function calls start executing their `System.out.println(n)` statements. This is the basic idea of recursion.

---

## 2. Infinite Recursion Concept

### What is infinite recursion?
**Infinite recursion** occurs when a function keeps calling itself without reaching a stopping condition.

Consider this example:

```java
class Main {
    static void print(int n) {
        System.out.println(n);
        print(n + 1);
    }

    public static void main(String[] args) {
        print(1);
    }
}
```

**Execution flow:**
* `print(1)` calls `print(2)`
* `print(2)` calls `print(3)`
* `print(3)` calls `print(4)`

It continues calling itself because there is no condition to stop the recursive calls. Eventually, Java runs out of available call-stack space and throws a **`StackOverflowError`**.

> **Important:** Every recursive function needs a proper stopping condition.

---

## 3. Memory Management and Stack

This is one of the most important concepts in recursion. Whenever a function is called, Java creates a **stack frame** to keep track of that function's execution.

A stack frame contains information such as:
* Method parameters
* Local variables
* Information required to return to the calling method

These stack frames are managed using the **call stack**, which follows the **LIFO (Last In, First Out)** principle.

### Example
```java
static void fun(int n) {
    if (n == 0) {
        return;
    }
    System.out.println(n);
    fun(n - 1);
}

// Calling: fun(3);
```

### Call Stack Flow
The calls happen in this order:
`fun(3)` \(\rightarrow\) `fun(2)` \(\rightarrow\) `fun(1)` \(\rightarrow\) `fun(0)`

Each new function call gets its own stack frame. When `fun(0)` returns, its stack frame is removed. Then `fun(1)` finishes and is removed, followed by `fun(2)` and `fun(3)`. This process is called **stack unwinding**.

### Remember the Two Phases
1. **Calling phase:** Functions keep calling themselves, and stack frames are added.
2. **Returning phase:** Functions finish one by one, and stack frames are removed.

---

## 4. The Base Condition

### What is a base condition?
A **base condition** is the condition that stops recursion. It tells the function when it should stop calling itself and return control to the previous function call.

### Example
```java
static void print(int n) {
    if (n == 0) { // Base condition
        return;
    }
    System.out.println(n);
    print(n - 1);
}
```

### Execution Trace (`print(3)`)

| Function Call | Condition (`n == 0`) | Action |
| :--- | :--- | :--- |
| `print(3)` | No | Print `3`, call `print(2)` |
| `print(2)` | No | Print `2`, call `print(1)` |
| `print(1)` | No | Print `1`, call `print(0)` |
| `print(0)` | **Yes** | **Return** |

Without the base condition, recursion may continue indefinitely.

### Two Important Things in Recursion
1. **Base condition** – tells when to stop.
2. **Recursive call** – makes the problem smaller so that eventually the base condition is reached.

---

## 5. Recursion Tree

A **recursion tree** is a visual representation of how recursive function calls happen.

### Example
```java
static void fun(int n) {
    if (n == 0) {
        return;
    }
    System.out.println(n);
    fun(n - 1);
}
```

Calling `fun(3)` creates this call structure:

```text
fun(3)
  └── fun(2)
        └── fun(1)
              └── fun(0)  <-- Base condition reached
```

Each function call creates another call with a smaller value of `n`. After reaching `fun(0)`, the calls return in reverse order.

### Understanding the Output Order

* **Print BEFORE recursive call:**
  ```java
  System.out.println(n);
  fun(n - 1);
  ```
  **Output:** `3 2 1` *(Numbers are printed while going deeper into the stack).*

* **Print AFTER recursive call:**
  ```java
  fun(n - 1);
  System.out.println(n);
  ```
  **Output:** `1 2 3` *(Numbers are printed while returning/unwinding from the calls).*

> This is a very important concept for solving recursion problems.

---

## 6. Summary of Recursion

| Concept | Meaning |
| :--- | :--- |
| **Recursion** | A function calling itself |
| **Base condition** | Condition that stops recursion |
| **Recursive call** | Function calling itself with a smaller problem |
| **Call stack** | Memory structure that tracks active function calls |
| **Stack frame** | Information stored for an individual function call |
| **Stack unwinding** | Returning from recursive calls and removing stack frames |
| **Infinite recursion** | Recursion that never reaches its stopping condition |
| **Recursion tree** | Visual representation of recursive calls |

---

## Quiz: Test Your Understanding

**1. What happens when a recursive function reaches its base condition?**
- [ ] It calls itself again
- [x] It returns from the function
- [ ] It creates another stack frame

> **Explanation:** The base condition stops further recursive calls and allows the function to return.

**2. Which principle does the call stack follow?**
- [ ] FIFO
- [x] LIFO
- [ ] Random order

> **Explanation:** LIFO means Last In, First Out. The most recently created stack frame returns first.

**3. What happens if recursion never reaches its base condition?**
- [ ] The program automatically stops safely
- [ ] The function returns immediately
- [x] The call stack can overflow

> **Explanation:** Recursive calls keep adding stack frames until the available stack space is exhausted.

---

