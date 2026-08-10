# 20 Practice Questions — Full Code Solutions

---

# MODULE 1 (Threads, Interfaces, File I/O)

## M1-Q1: Printer queue — join()
```java
class PrinterA extends Thread {
    public void run() {
        System.out.println("Printer A: Printing document...");
        try { Thread.sleep(1000); } catch (InterruptedException e) {}
        System.out.println("Printer A: Done.");
    }
}
class PrinterB extends Thread {
    PrinterA a;
    PrinterB(PrinterA a) { this.a = a; }
    public void run() {
        try { a.join(); } catch (InterruptedException e) {}
        System.out.println("Printer B: Starting now that A is done.");
    }
}
public class PrinterQueueDemo {
    public static void main(String[] args) {
        PrinterA a = new PrinterA();
        PrinterB b = new PrinterB(a);
        a.start(); b.start();
    }
}
```

## M1-Q2: Train ticket booking — synchronized
```java
class TicketCounter {
    int seats = 100;
    synchronized void bookSeat(String counter, int n) {
        if (seats >= n) {
            seats -= n;
            System.out.println(counter + " booked " + n + " seats. Remaining: " + seats);
        } else {
            System.out.println(counter + " failed. Only " + seats + " left.");
        }
    }
}
class BookingThread extends Thread {
    TicketCounter tc; String name; int n;
    BookingThread(TicketCounter tc, String name, int n) { this.tc = tc; this.name = name; this.n = n; }
    public void run() { tc.bookSeat(name, n); }
}
public class TrainBookingDemo {
    public static void main(String[] args) {
        TicketCounter tc = new TicketCounter();
        new BookingThread(tc, "CounterA", 60).start();
        new BookingThread(tc, "CounterB", 50).start();
    }
}
```

## M1-Q3: Shape interface — Circle, Rectangle, Triangle
```java
interface Shape {
    double area();
    double perimeter();
}
class Circle implements Shape {
    double r;
    Circle(double r) { this.r = r; }
    public double area() { return Math.PI * r * r; }
    public double perimeter() { return 2 * Math.PI * r; }
}
class Rectangle implements Shape {
    double l, w;
    Rectangle(double l, double w) { this.l = l; this.w = w; }
    public double area() { return l * w; }
    public double perimeter() { return 2 * (l + w); }
}
class Triangle implements Shape {
    double a, b, c, base, height;
    Triangle(double a, double b, double c, double base, double height) {
        this.a = a; this.b = b; this.c = c; this.base = base; this.height = height;
    }
    public double area() { return 0.5 * base * height; }
    public double perimeter() { return a + b + c; }
}
public class ShapeDemo {
    public static void main(String[] args) {
        Shape[] shapes = { new Circle(5), new Rectangle(4, 6), new Triangle(3, 4, 5, 4, 3) };
        for (Shape s : shapes)
            System.out.println(s.getClass().getSimpleName() + " -> Area: " + s.area() + ", Perimeter: " + s.perimeter());
    }
}
```

## M1-Q4: Shared locker — synchronized block
```java
class Locker {
    void access(String member) {
        synchronized (this) {
            System.out.println(member + " is accessing the locker...");
            try { Thread.sleep(800); } catch (InterruptedException e) {}
            System.out.println(member + " is done.");
        }
    }
}
class FamilyMember extends Thread {
    Locker locker; String name;
    FamilyMember(Locker locker, String name) { this.locker = locker; this.name = name; }
    public void run() { locker.access(name); }
}
public class LockerDemo {
    public static void main(String[] args) {
        Locker locker = new Locker();
        new FamilyMember(locker, "Father").start();
        new FamilyMember(locker, "Son").start();
    }
}
```

## M1-Q5: Producer-Consumer (buffer size 1) — wait/notify
```java
class Buffer {
    private int data;
    private boolean available = false;

    synchronized void produce(int value) throws InterruptedException {
        while (available) wait();
        data = value;
        available = true;
        System.out.println("Produced: " + value);
        notify();
    }
    synchronized int consume() throws InterruptedException {
        while (!available) wait();
        available = false;
        notify();
        System.out.println("Consumed: " + data);
        return data;
    }
}
public class ProducerConsumerDemo {
    public static void main(String[] args) {
        Buffer buffer = new Buffer();
        Thread producer = new Thread(() -> {
            for (int i = 1; i <= 5; i++) {
                try { buffer.produce(i); Thread.sleep(200); } catch (InterruptedException e) {}
            }
        });
        Thread consumer = new Thread(() -> {
            for (int i = 1; i <= 5; i++) {
                try { buffer.consume(); Thread.sleep(400); } catch (InterruptedException e) {}
            }
        });
        producer.start(); consumer.start();
    }
}
```

## M1-Q6: Vehicle interface — Car, Bike, Truck
```java
interface Vehicle {
    void start();
    void stop();
}
class Car implements Vehicle {
    public void start() { System.out.println("Car: Turning ignition key, engine starts."); }
    public void stop() { System.out.println("Car: Applying brakes, engine stops."); }
}
class Bike implements Vehicle {
    public void start() { System.out.println("Bike: Kick-starting the engine."); }
    public void stop() { System.out.println("Bike: Pulling the brake lever."); }
}
class Truck implements Vehicle {
    public void start() { System.out.println("Truck: Starting the diesel engine."); }
    public void stop() { System.out.println("Truck: Engaging air brakes."); }
}
public class VehicleDemo {
    public static void main(String[] args) {
        Vehicle[] vehicles = { new Car(), new Bike(), new Truck() };
        for (Vehicle v : vehicles) { v.start(); v.stop(); }
    }
}
```

## M1-Q7: Kitchen — Chef1 cooks, Chef2 waits (join + sleep)
```java
class Chef1 extends Thread {
    public void run() {
        System.out.println("Chef1: Cooking the dish...");
        try { Thread.sleep(1500); } catch (InterruptedException e) {}
        System.out.println("Chef1: Dish is cooked.");
    }
}
class Chef2 extends Thread {
    Chef1 chef1;
    Chef2(Chef1 chef1) { this.chef1 = chef1; }
    public void run() {
        try { chef1.join(); } catch (InterruptedException e) {}
        System.out.println("Chef2: Plating the dish now.");
    }
}
public class KitchenDemo {
    public static void main(String[] args) {
        Chef1 c1 = new Chef1();
        Chef2 c2 = new Chef2(c1);
        c1.start(); c2.start();
    }
}
```

## M1-Q8: Student marks to file — try/catch/finally
```java
import java.io.*;
import java.util.Scanner;

public class StudentMarksFileDemo {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        BufferedWriter bw = null;
        try {
            bw = new BufferedWriter(new FileWriter("marks.txt"));
            System.out.print("How many students? ");
            int n = Integer.parseInt(sc.nextLine());
            for (int i = 0; i < n; i++) {
                System.out.print("Enter name and marks: ");
                String line = sc.nextLine();
                bw.write(line);
                bw.newLine();
            }
            System.out.println("Marks written to marks.txt successfully.");
        } catch (IOException e) {
            System.out.println("File error: " + e.getMessage());
        } catch (NumberFormatException e) {
            System.out.println("Invalid number entered: " + e.getMessage());
        } finally {
            try { if (bw != null) bw.close(); } catch (IOException e) {}
            sc.close();
        }
    }
}
```

## M1-Q9: ATM deposit + withdraw from two threads — synchronized
```java
class ATMAccount {
    private int balance = 5000;
    synchronized void withdraw(int amount) {
        if (balance >= amount) {
            balance -= amount;
            System.out.println("Withdrew " + amount + ". Balance: " + balance);
        } else {
            System.out.println("Withdraw failed. Balance: " + balance);
        }
    }
    synchronized void deposit(int amount) {
        balance += amount;
        System.out.println("Deposited " + amount + ". Balance: " + balance);
    }
}
public class ATMDemo {
    public static void main(String[] args) {
        ATMAccount acc = new ATMAccount();
        Thread t1 = new Thread(() -> acc.withdraw(3000));
        Thread t2 = new Thread(() -> acc.deposit(2000));
        t1.start(); t2.start();
    }
}
```

## M1-Q10: Thread life cycle + priorities
```java
class PriorityThread extends Thread {
    PriorityThread(String name) { super(name); }
    public void run() {
        System.out.println(getName() + " (priority " + getPriority() + ") is running.");
    }
}
public class ThreadPriorityDemo {
    public static void main(String[] args) {
        PriorityThread t1 = new PriorityThread("Low");
        PriorityThread t2 = new PriorityThread("Medium");
        PriorityThread t3 = new PriorityThread("High");

        t1.setPriority(Thread.MIN_PRIORITY);   // 1
        t2.setPriority(Thread.NORM_PRIORITY);  // 5
        t3.setPriority(Thread.MAX_PRIORITY);   // 10

        t1.start(); t2.start(); t3.start();
    }
}
```
**Life cycle**: New → Runnable → Running → (Waiting/Blocked/Timed Waiting) → Terminated. `setPriority()` only hints the scheduler; JVM does not guarantee exact execution order.

---

# MODULE 2 (JavaFX)

## M2-Q1: Student registration form — GridPane
```java
import javafx.application.Application;
import javafx.geometry.Insets;
import javafx.scene.Scene;
import javafx.scene.control.*;
import javafx.scene.layout.GridPane;
import javafx.stage.Stage;

public class RegistrationForm extends Application {
    public void start(Stage stage) {
        GridPane grid = new GridPane();
        grid.setHgap(10); grid.setVgap(10); grid.setPadding(new Insets(20));

        TextField nameField = new TextField();
        TextField ageField = new TextField();
        TextField emailField = new TextField();
        Button submitBtn = new Button("Submit");
        Label msg = new Label();

        grid.add(new Label("Name:"), 0, 0);  grid.add(nameField, 1, 0);
        grid.add(new Label("Age:"), 0, 1);   grid.add(ageField, 1, 1);
        grid.add(new Label("Email:"), 0, 2); grid.add(emailField, 1, 2);
        grid.add(submitBtn, 1, 3);
        grid.add(msg, 1, 4);

        submitBtn.setOnAction(e ->
            msg.setText("Registered: " + nameField.getText() + ", " + ageField.getText() + ", " + emailField.getText()));

        stage.setScene(new Scene(grid, 350, 250));
        stage.setTitle("Student Registration");
        stage.show();
    }
    public static void main(String[] args) { launch(args); }
}
```

## M2-Q2: Simple browser — WebView
```java
import javafx.application.Application;
import javafx.scene.Scene;
import javafx.scene.control.*;
import javafx.scene.layout.BorderPane;
import javafx.scene.layout.HBox;
import javafx.scene.web.WebEngine;
import javafx.scene.web.WebView;
import javafx.stage.Stage;

public class SimpleBrowser extends Application {
    public void start(Stage stage) {
        TextField urlField = new TextField();
        Button goBtn = new Button("Go");
        WebView webView = new WebView();
        WebEngine engine = webView.getEngine();

        goBtn.setOnAction(e -> engine.load(urlField.getText()));

        HBox top = new HBox(10, urlField, goBtn);
        BorderPane root = new BorderPane();
        root.setTop(top);
        root.setCenter(webView);

        stage.setScene(new Scene(root, 800, 600));
        stage.setTitle("Simple Browser");
        stage.show();
    }
    public static void main(String[] args) { launch(args); }
}
```

## M2-Q3: Login form — Enter to login, Escape to clear (KeyCode)
```java
import javafx.application.Application;
import javafx.geometry.Insets;
import javafx.scene.Scene;
import javafx.scene.control.*;
import javafx.scene.input.KeyCode;
import javafx.scene.layout.GridPane;
import javafx.stage.Stage;

public class LoginKeyDemo extends Application {
    public void start(Stage stage) {
        TextField userField = new TextField();
        PasswordField passField = new PasswordField();
        Label msg = new Label();

        GridPane grid = new GridPane();
        grid.setHgap(10); grid.setVgap(10); grid.setPadding(new Insets(20));
        grid.add(new Label("Username:"), 0, 0); grid.add(userField, 1, 0);
        grid.add(new Label("Password:"), 0, 1); grid.add(passField, 1, 1);
        grid.add(msg, 1, 2);

        Scene scene = new Scene(grid, 300, 200);
        scene.setOnKeyPressed(e -> {
            if (e.getCode() == KeyCode.ENTER) {
                if (userField.getText().equals("admin") && passField.getText().equals("1234"))
                    msg.setText("Login Successful!");
                else msg.setText("Invalid Credentials");
            } else if (e.getCode() == KeyCode.ESCAPE) {
                userField.clear();
                passField.clear();
                userField.requestFocus();
            }
        });

        stage.setScene(scene);
        stage.setTitle("Login (Enter/Escape)");
        stage.show();
    }
    public static void main(String[] args) { launch(args); }
}
```

## M2-Q4: Unit converter (km to miles) — ComboBox
```java
import javafx.application.Application;
import javafx.geometry.Insets;
import javafx.scene.Scene;
import javafx.scene.control.*;
import javafx.scene.layout.GridPane;
import javafx.stage.Stage;

public class UnitConverter extends Application {
    public void start(Stage stage) {
        TextField input = new TextField();
        ComboBox<String> unitBox = new ComboBox<>();
        unitBox.getItems().addAll("KM to Miles", "Miles to KM");
        unitBox.setValue("KM to Miles");
        Button convertBtn = new Button("Convert");
        Label result = new Label();

        convertBtn.setOnAction(e -> {
            double val = Double.parseDouble(input.getText());
            double res = unitBox.getValue().equals("KM to Miles") ? val * 0.621371 : val / 0.621371;
            result.setText("Result: " + res);
        });

        GridPane grid = new GridPane();
        grid.setHgap(10); grid.setVgap(10); grid.setPadding(new Insets(20));
        grid.add(new Label("Value:"), 0, 0); grid.add(input, 1, 0);
        grid.add(unitBox, 1, 1);
        grid.add(convertBtn, 1, 2);
        grid.add(result, 1, 3);

        stage.setScene(new Scene(grid, 300, 220));
        stage.setTitle("Unit Converter");
        stage.show();
    }
    public static void main(String[] args) { launch(args); }
}
```

## M2-Q5: Window split into 5 regions — BorderPane
```java
import javafx.application.Application;
import javafx.scene.Scene;
import javafx.scene.control.Label;
import javafx.scene.layout.BorderPane;
import javafx.stage.Stage;

public class FiveRegionsDemo extends Application {
    public void start(Stage stage) {
        BorderPane root = new BorderPane();
        root.setTop(new Label("Header"));
        root.setBottom(new Label("Footer / Status Bar"));
        root.setLeft(new Label("Menu"));
        root.setRight(new Label("Status"));
        root.setCenter(new Label("Main Content Area"));

        stage.setScene(new Scene(root, 400, 300));
        stage.setTitle("Five Regions - BorderPane");
        stage.show();
    }
    public static void main(String[] args) { launch(args); }
}
```

## M2-Q6: Temperature converter (Celsius <-> Fahrenheit)
```java
import javafx.application.Application;
import javafx.geometry.Insets;
import javafx.scene.Scene;
import javafx.scene.control.*;
import javafx.scene.layout.GridPane;
import javafx.stage.Stage;

public class TempConverter extends Application {
    public void start(Stage stage) {
        TextField celsius = new TextField();
        TextField fahrenheit = new TextField();
        Button toF = new Button("C to F");
        Button toC = new Button("F to C");

        toF.setOnAction(e -> {
            double c = Double.parseDouble(celsius.getText());
            fahrenheit.setText(String.valueOf((c * 9 / 5) + 32));
        });
        toC.setOnAction(e -> {
            double f = Double.parseDouble(fahrenheit.getText());
            celsius.setText(String.valueOf((f - 32) * 5 / 9));
        });

        GridPane grid = new GridPane();
        grid.setHgap(10); grid.setVgap(10); grid.setPadding(new Insets(20));
        grid.add(new Label("Celsius:"), 0, 0); grid.add(celsius, 1, 0); grid.add(toF, 2, 0);
        grid.add(new Label("Fahrenheit:"), 0, 1); grid.add(fahrenheit, 1, 1); grid.add(toC, 2, 1);

        stage.setScene(new Scene(grid, 400, 150));
        stage.setTitle("Temperature Converter");
        stage.show();
    }
    public static void main(String[] args) { launch(args); }
}
```

## M2-Q7: To-do list — ObservableList + ListView
```java
import javafx.application.Application;
import javafx.collections.FXCollections;
import javafx.collections.ObservableList;
import javafx.geometry.Insets;
import javafx.scene.Scene;
import javafx.scene.control.*;
import javafx.scene.layout.HBox;
import javafx.scene.layout.VBox;
import javafx.stage.Stage;

public class ToDoListDemo extends Application {
    public void start(Stage stage) {
        ObservableList<String> items = FXCollections.observableArrayList();
        ListView<String> listView = new ListView<>(items);
        TextField input = new TextField();
        Button addBtn = new Button("Add");

        addBtn.setOnAction(e -> {
            if (!input.getText().isEmpty()) {
                items.add(input.getText());   // ListView auto-updates
                input.clear();
            }
        });

        HBox top = new HBox(10, input, addBtn);
        top.setPadding(new Insets(10));
        VBox root = new VBox(10, top, listView);

        stage.setScene(new Scene(root, 300, 350));
        stage.setTitle("To-Do List");
        stage.show();
    }
    public static void main(String[] args) { launch(args); }
}
```

## M2-Q8: Calculator with VBox/HBox (not BorderPane)
```java
import javafx.application.Application;
import javafx.geometry.Insets;
import javafx.scene.Scene;
import javafx.scene.control.*;
import javafx.scene.layout.HBox;
import javafx.scene.layout.VBox;
import javafx.stage.Stage;

public class CalculatorVBoxDemo extends Application {
    public void start(Stage stage) {
        TextField num1 = new TextField();
        TextField num2 = new TextField();
        Label result = new Label();

        Button add = new Button("+"), sub = new Button("-"), mul = new Button("*"), div = new Button("/");

        add.setOnAction(e -> calc(num1, num2, result, '+'));
        sub.setOnAction(e -> calc(num1, num2, result, '-'));
        mul.setOnAction(e -> calc(num1, num2, result, '*'));
        div.setOnAction(e -> calc(num1, num2, result, '/'));

        HBox buttons = new HBox(10, add, sub, mul, div);
        VBox root = new VBox(10, num1, num2, buttons, result);
        root.setPadding(new Insets(20));

        stage.setScene(new Scene(root, 300, 250));
        stage.setTitle("Calculator");
        stage.show();
    }
    private void calc(TextField n1, TextField n2, Label result, char op) {
        double a = Double.parseDouble(n1.getText());
        double b = Double.parseDouble(n2.getText());
        double res = switch (op) {
            case '+' -> a + b; case '-' -> a - b; case '*' -> a * b; case '/' -> a / b;
            default -> 0;
        };
        result.setText("Result: " + res);
    }
    public static void main(String[] args) { launch(args); }
}
```

## M2-Q9: Login form using FXML + Controller
**Login.fxml** (place in same source folder/package):
```xml
<?xml version="1.0" encoding="UTF-8"?>
<?import javafx.scene.control.*?>
<?import javafx.scene.layout.VBox?>

<VBox spacing="10" xmlns:fx="http://javafx.com/fxml" fx:controller="LoginController">
    <TextField fx:id="txtUser" promptText="Username"/>
    <PasswordField fx:id="txtPass" promptText="Password"/>
    <Button text="Login" onAction="#handleLogin"/>
    <Label fx:id="messageLabel"/>
</VBox>
```
**LoginController.java**:
```java
import javafx.fxml.FXML;
import javafx.scene.control.*;

public class LoginController {
    @FXML private TextField txtUser;
    @FXML private PasswordField txtPass;
    @FXML private Label messageLabel;

    @FXML
    public void handleLogin() {
        if (txtUser.getText().equals("admin") && txtPass.getText().equals("1234"))
            messageLabel.setText("Login Successful!");
        else
            messageLabel.setText("Invalid Credentials");
    }
}
```
**LoginFXMLApp.java**:
```java
import javafx.application.Application;
import javafx.fxml.FXMLLoader;
import javafx.scene.Parent;
import javafx.scene.Scene;
import javafx.stage.Stage;

public class LoginFXMLApp extends Application {
    public void start(Stage stage) throws Exception {
        Parent root = FXMLLoader.load(getClass().getResource("Login.fxml"));
        stage.setScene(new Scene(root, 300, 200));
        stage.setTitle("FXML Login");
        stage.show();
    }
    public static void main(String[] args) { launch(args); }
}
```

## M2-Q10: Label bound to TextField — textProperty().bind()
```java
import javafx.application.Application;
import javafx.geometry.Insets;
import javafx.scene.Scene;
import javafx.scene.control.*;
import javafx.scene.layout.VBox;
import javafx.stage.Stage;

public class BindingDemo extends Application {
    public void start(Stage stage) {
        TextField input = new TextField();
        input.setPromptText("Type something...");
        Label output = new Label();

        output.textProperty().bind(input.textProperty());  // auto-updates live

        VBox root = new VBox(10, input, output);
        root.setPadding(new Insets(20));

        stage.setScene(new Scene(root, 300, 150));
        stage.setTitle("Property Binding Demo");
        stage.show();
    }
    public static void main(String[] args) { launch(args); }
}
```
**Architecture (theory part of this question)**: JavaFX API → Scene Graph → Quantum Toolkit → Prism (rendering) / Glass (windowing) → WebKit/GStreamer → JDK API → JVM. See Module 2 guide's architecture table for the one-line role of each layer.
