# StudentSerializationDemo

A simple Java demonstration showcasing **Object Serialization and Deserialization**. This project illustrates how to convert a Java object into a byte stream (saved to a file) and restore it back into an active Java object.

---

## 🚀 Features

*   **Serialization:** Converts a `Student` object and saves its state into a file named `student.dat`.
*   **Deserialization:** Reads the `student.dat` file and reconstructs the original `Student` object.
*   **Encapsulation:** Implements a standard `Student` POJO with `Serializable` compliance.

---

## 🛠️ How It Works

Java provides a mechanism called **Object Serialization** where an object can be represented as a sequence of bytes. 

1.  To make an object serializable, its class must implement the `java.io.Serializable` marker interface.
2.  `ObjectOutputStream` is used to write the object (`writeObject()`).
3.  `ObjectInputStream` is used to read the object (`readObject()`).

---

## 💻 Code Snippets

### 1. The Serializable Class
```java
import java.io.Serializable;

public class Student implements Serializable {
    private static final long serialVersionUID = 1L; // Best practice for verification
    
    private int id;
    private String name;
    private double gpa;

    public Student(int id, String name, double gpa) {
        this.id = id;
        this.name = name;
        this.gpa = gpa;
    }

    @Override
    public String toString() {
        return "Student{id=" + id + ", name='" + name + "', gpa=" + gpa + "}";
    }
}
