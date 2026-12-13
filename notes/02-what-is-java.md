# 02 — What is Java? Why is it used? Advantages

*No code in this video — concepts first, so the code later makes sense.*

## What is Java?

- Java is a **programming language** — a way to tell a computer what to do.
- It was released in **1995 by Sun Microsystems** (the team was led by James Gosling).
- It was originally made for small electronic devices (like TV set-top boxes),
  where the same program had to run on many different machines.
- That problem gave Java its famous idea: **"Write Once, Run Anywhere."**

## How does "Write Once, Run Anywhere" work? (the why)

Normal programs are compiled for one specific machine. Change the machine,
and the program may not run.

Java does it in two steps:

```
Your code (.java)  →  Bytecode (.class)  →  JVM runs it on any machine
        compile              same everywhere       Windows / Mac / Linux
```

- The compiler turns your code into **bytecode** — not machine code.
- The **JVM (Java Virtual Machine)** on each computer reads that bytecode
  and runs it. Same bytecode, any machine that has a JVM.
- *(Next video goes deeper: what the JVM actually is.)*

## Why is Java used so much?

- **Banks & finance** — reliability and security matter most; Java is trusted there.
- **Big companies' backend systems** — large, long-running server software
  (e.g. with frameworks like Spring Boot).
- **Android apps** — Java was Android's original language and is still supported
  (Kotlin is now Google's preferred choice, but Java code and jobs remain huge).
- **Big data & enterprise tools** — much of that ecosystem is built on the JVM.

## Advantages of Java

1. **Platform independent** — write once, run anywhere (bytecode + JVM).
2. **Object-oriented** — code is organised into classes and objects, like the real world.
3. **Robust & memory-safe** — automatic **garbage collection** frees unused memory;
   no manual pointers to mess up.
4. **Secure** — bytecode is checked before running; the JVM controls what code can do.
5. **Multithreaded** — built-in support for doing many tasks at the same time.
6. **Huge community & libraries** — almost every problem already has a library and answers online.
7. **Strongly typed** — many mistakes are caught at compile time, before the program runs.

## Honest limits (so you understand, not just memorise)

- **Verbose** — simple things can take more lines than in Python.
- **Heavier** — the JVM uses more memory and starts slower than a native program.
- That's the trade-off: Java pays a little speed/memory to gain portability and safety.

## One-line summary

> Java = a 1995 language built so one program runs on any machine —
> that's why banks, big companies and Android trusted it, and why learning it
> still opens doors.

## Check yourself

- Why was Java created? What problem was it solving?
- What is bytecode, and why not compile straight to machine code?
- Name two places Java is used, and one honest limitation.

## Learn from the documentation 📚

Try to learn from the documentation — it's a good practice that separates
real developers from tutorial-only learners:

- Start here: https://Dev.Java/learn (Oracle's official Java learning portal)
- Language trail: https://docs.oracle.com/javase/tutorial/java/index.html

After this video, open dev.java/learn and read how Oracle itself introduces
Java. Note one thing you find there that this video didn't cover.
