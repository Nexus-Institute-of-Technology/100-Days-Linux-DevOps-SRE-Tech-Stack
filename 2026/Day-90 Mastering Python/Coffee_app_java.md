# NIT Academy — Nexus Coffee: Learn Java by Building One App

**Student hands-on course · Rocky Linux 9 · Java 21 · Maven · Jenkins · Tomcat 9 · Android Studio preview**

This is the **Java companion to the Python coffee-shop course**. Rather than explaining terms independently, we introduce each one when the coffee-ordering application needs it. The source project in this package can be opened in VS Code and built into a deployable **WAR**.

> **Lab safety and scope:** “Place demo order” does **not** take a payment. Orders are stored in server memory and disappear when Tomcat restarts. The 8% tax is only a classroom assumption, not a real tax or payment implementation.

## Course map

| Lesson | Why the app needs it | Java concept | Student deliverable |
|---|---|---|---|
| 1 | We need to run readable code | JDK, `javac`, JVM, syntax | `HelloCoffee.java` |
| 2 | Drink, quantity and paid status differ | Data types | `TypesDemo.java` |
| 3 | Prices and tax have names | Variables, `final`, static typing | `VariablesDemo.java` |
| 4 | We need a bill | Operators | `OperatorsDemo.java` |
| 5 | We calculate many bills | Methods | `FunctionsDemo.java` |
| 6 | Every order groups related values | Classes and objects | `OrderDemo.java` |
| 7 | One order can contain many items | Arrays and `ArrayList` | `ListsDemo.java` |
| 8 | How does Java actually run? | Bytecode, JVM, JIT | Inspect `.class` |
| 9 | Customer needs a screen and a server | HTML/CSS/JS and Servlet API | Nexus Coffee web interface |
| **STOP / CHECKPOINT A** | **Does it look right?** | **Desktop / mobile browser preview** | **Instructor approves layout** |
| **STOP / CHECKPOINT B** | **Show it in Android Studio** | **Android Emulator + WebView** | **Student screenshot** |
| 10 | Reproducible build | Maven `pom.xml`, testing, WAR | `target/nexus-coffee.war` |
| 11 | Automate builds and deployment | Git + Jenkins CI/CD | Jenkins build + Tomcat deployment |

## Architecture and where code runs

```text
Browser / Android Chrome / Android WebView
   HTML + CSS + JavaScript (responsive mobile interface)
       |
       | POST /nexus-coffee/api/orders
       v
Tomcat 9 on Rocky Linux 9 (Java Servlet)
   CoffeeServlet.java -> CoffeeShop.java -> CoffeeOrder.java
       |
       v
In-memory order list (later lessons: PostgreSQL)

GitHub -> Jenkins -> Maven compile + JUnit tests -> WAR -> Tomcat
```

**Compatibility decision:** This project targets **Tomcat 9** and uses `javax.servlet.*` (Servlet 4.0), not `jakarta.servlet.*`. That matches the existing teaching server. Java 21 is used to match the laboratory installation. This is deliberately a WAR application, not a standalone Spring Boot process.

## Prerequisites

Rocky Linux 9 VM; sudo; Java 21 JDK; Maven 3.x; Git; Tomcat 9 with a working HTTP listener (use your assigned port rather than assuming 8080). Jenkins installation on an agent with JDK + Maven. One browser on the student's PC. Android Studio on a laptop only for the Android section.

Check before changing software:

```bash
java -version
javac -version
mvn -version
ss -tulpn | grep -E ':(8080|8081|8082|8090)'
ps -ef | grep '[o]rg.apache.catalina.startup.Bootstrap'
```

On Rocky Linux, `sudo dnf install -y maven git` installs Maven and Git if missing. **Do not install a second Java over a working Java 21 installation.** If your environment has multiple JDKs, check `JAVA_HOME` and `mvn -version` to ensure Maven sees the JDK, not only the JRE.

---

## Lesson 1 — Java and syntax

**What we're building:** our first coffee-shop message. **Why:** humans write Java; the Java compiler produces JVM bytecode, and the Java runtime executes it.
Unlike Python, to run Java you should have java, javac and sdk to get started.

Create a new Project Directory in Linux:
```bash
cd /root
mkdir -p java-training
cd java-training
```

Create 
```bash
nano HelloCoffee.java
```

```java
public class HelloCoffee {
    public static void main(String[] args) {
        System.out.println("Welcome to Nexus Coffee!");
    }
}
```

```bash
javac HelloCoffee.java
java HelloCoffee
ls -l HelloCoffee.class
```

Instructor demonstration: change `System.out.println` to `System.out.printl` and compile again. Java rejects the typo. Java uses braces `{}` and semicolons `;`; **Python uses colons and indentation**. Java source files are `.java`; compiled bytecode files are `.class`.

## Lesson 2 — Data types

**Why:** a name is text, quantity is a whole number, price is money, and paid status is true/false.

`TypesDemo.java`:

```java
public class TypesDemo {
    public static void main(String[] args) {
        String drink = "Latte";
        int quantity = 2;
        int priceCents = 450;  // integer cents avoids floating-point money errors
        boolean paid = false;
        double temperature = 72.5; // floating point: not for currency
        System.out.println(drink + " " + quantity + " " + priceCents + " " + paid);
    }
}
```

Run `javac TypesDemo.java && java TypesDemo`. Contrast Java `String`, `int`, `boolean`, `double` with Python `str`, `int`, `bool`, `float`. Exercise: try `quantity = "two";` — Java refuses it at compile time.

## Lesson 3 — Variables and constants

**Why:** prices are referenced repeatedly; constants communicate intent.

`VariablesDemo.java`:

```java
public class VariablesDemo {
    public static void main(String[] args) {
        int priceCents = 450;
        priceCents = 475;
        final int TAX_PERCENT = 8;
        System.out.println(priceCents + " cents, tax rate " + TAX_PERCENT);
        // TAX_PERCENT = 9; // Uncomment to see a compile error.
    }
}
```

Java uses **static typing**, so the variable's declared type constrains what can be assigned. `final` prevents reassignment. For class-wide constants we commonly use `public static final`.

## Lesson 4 — Operators

`OperatorsDemo.java`:

```java
public class OperatorsDemo {
    public static void main(String[] args) {
        int priceCents = 450;
        int quantity = 2;
        int subtotal = priceCents * quantity;
        int tax = subtotal * 8 / 100; // integer division for this classroom example
        int total = subtotal + tax;
        System.out.println("Total cents: " + total); // 972
        System.out.println(total == 972); // true; == compares, = assigns
    }
}
```

Explain `+`, `-`, `*`, `/`, `%`, `==`, `>`, `&&`, and parentheses. Exercise: calculate three espressos at 300 cents each.

## Lesson 5 — Functions in Java are methods

`FunctionsDemo.java`:

```java
public class FunctionsDemo {
    static int calculateTotal(int priceCents, int quantity) {
        int subtotal = priceCents * quantity;
        return subtotal + subtotal * 8 / 100;
    }
    public static void main(String[] args) {
        System.out.println(calculateTotal(450, 2)); // 972
    }
}
```

**Parameters** are declared slots; **arguments** are supplied values; `return` sends a result back. Contrast with Python `def calculate_total(price_cents, quantity):`.

## Lesson 6 — Objects and classes

**Why:** customer orders should keep their properties and behavior together.

`OrderDemo.java`:

```java
class Order {
    String drink;
    int quantity;
    int priceCents;
    boolean paid;
    Order(String drink, int quantity, int priceCents) {
        this.drink = drink;
        this.quantity = quantity;
        this.priceCents = priceCents;
    }
    int totalCents() { return priceCents * quantity; }
    void markPaid() { paid = true; } // demo concept, no payment processing
}
public class OrderDemo {
    public static void main(String[] args) {
        Order sam = new Order("Latte", 2, 450);
        Order sarah = new Order("Mocha", 1, 525);
        sam.markPaid();
        System.out.println(sam.paid);   // true
        System.out.println(sarah.paid); // false
    }
}
```

`class` is a blueprint, `new` creates an object, `this` references the current object. A method is a function belonging to a class. Real app code uses private fields and getters.

## Lesson 7 — Arrays and collections

**Why:** customers may order multiple items.

`ListsDemo.java`:

```java
import java.util.ArrayList;
import java.util.List;
public class ListsDemo {
    public static void main(String[] args) {
        String[] specials = {"Latte", "Mocha"}; // fixed-length array
        List<String> basket = new ArrayList<>();  // resizable list
        basket.add(specials[0]);
        basket.add("Espresso");
        for (String item : basket) System.out.println(item);
    }
}
```

Contrast Python `list` and Java `List` / `ArrayList`. Exercise: add and remove a drink.

## Lesson 8 — Compiler, bytecode, JVM and JIT

```bash
javac HelloCoffee.java
javap -c HelloCoffee
java HelloCoffee
```

`javac` compiles Java source to **platform-neutral JVM bytecode**. The Java Virtual Machine loads/verifies bytecode, interprets and/or JIT-compiles it for the host CPU. Java is not directly compiled to a native executable in this teaching workflow. Maven automates compilation, testing, and packaging but **does not replace the JVM**.

---

## Lesson 9 — The actual Nexus Coffee web app

**Why:** HTML provides structure, CSS controls appearance, JavaScript updates the preview, and Java Servlet code on Tomcat decides the real total and accepts demo orders. **The browser must never choose the authoritative price.**

The working project is already included in the ZIP:

```text
Nexus_Coffee_Java_Lab/
├── pom.xml
├── Jenkinsfile
├── src/main/java/org/nitacademy/nexus/
│   ├── CoffeeOrder.java
│   ├── CoffeeShop.java
│   └── CoffeeServlet.java
├── src/main/webapp/
│   ├── index.html
│   └── assets/
│       ├── style.css
│       └── app.js
└── src/test/java/org/nitacademy/nexus/
    └── CoffeeShopTest.java
```

**How it works:** `index.html` displays the Nexus Coffee menu; `app.js` handles selecting drinks and sends `POST api/orders`; `CoffeeServlet` reads form fields and calls `CoffeeShop.placeOrder`; `CoffeeShop` uses its fixed server-side prices and validates quantity 1–20; `CoffeeOrder` calculates cents and tax. `GET api/orders` returns the recorded demonstration orders.

In VS Code open the project folder and view `src/main/webapp/index.html`, `assets/style.css` and `assets/app.js`. Those three files determine the screen's appearance. Java serves the backend logic. Students can restyle the page without changing the Java business rules.

### First build and manual deploy (before CI/CD)

```bash
cd ~/Nexus_Coffee_Java_Lab
mvn -B clean verify
ls -lh target/nexus-coffee.war
# Use your real Tomcat installation location; example below assumes /opt/tomcat:
sudo cp target/nexus-coffee.war /opt/tomcat/webapps/
# Automatic WAR deployment requires the Tomcat Host to have autoDeploy enabled.
# Alternatively deploy through Tomcat Manager or restart the authorized service.
```

Check Tomcat logs and your allocated listener port:

```bash
tail -n 40 /opt/tomcat/logs/catalina.out
ss -tulpn | grep java
curl -I http://127.0.0.1:8080/nexus-coffee/
```

Replace `8080` with your actual Tomcat port, e.g. `8081`. Do not assume Jenkins, nginx, and Tomcat can all bind the same address and port.

### Test the API

```bash
curl -i -X POST 'http://localhost:8080/nexus-coffee/api/orders' \
  -d 'drink=Latte&quantity=2'
curl 'http://localhost:8080/nexus-coffee/api/orders'
```

Expected demo order: **972 cents = $9.72** (2 × $4.50 plus 8% illustrative tax). Invalid `drink` or quantity returns HTTP 400. The server ignores any price the client may attempt to send.

---

# ⛔ STOP — CHECKPOINT A: Verify the web design BEFORE Jenkins

**Do not move forward until the instructor approves the look and functionality.**

1. From a computer able to reach the VM, browse to `http://<VM-IP>:<TOMCAT-PORT>/nexus-coffee/`.
2. Compare it with the reference Nexus Coffee pictorial: dark heading, purple buttons, menu cards, four drinks, a quantity stepper, total, and demo-order button.
3. Press `F12` → choose a mobile viewport in the browser's device toolbar; inspect narrow-width layout.
4. Select **Latte**, tap `+` once to quantity **2**, verify **$9.72** shown (tax included), and tap **Place demo order**.
5. Confirm order number and **server total** are displayed. Visit `/nexus-coffee/api/orders` to see JSON.
6. Change the CSS, images, or text until your students have the required look. Refresh and repeat.

**Appearance checkpoint rubric:** brand title ✓, mobile layout ✓, drinks/prices ✓, quantity ✓, total ✓, submission ✓, error response ✓. The supplied design is a functional student **interpretation** of the Nexus Coffee pictorial, not a pixel-for-pixel copy. It uses emoji instead of licensed coffee photographs, so students can easily replace visuals later.

**Fast option before Tomcat:** open `src/main/webapp/index.html` in a browser for a *visual-only* preview. HTML/CSS and quantity controls work, but **Place demo order will not work** without the deployed Servlet. Use the running Tomcat URL for complete testing.

---

# ⛔ STOP — CHECKPOINT B: Show the same Java web application on Android

## Path 1 — Easiest: Android Studio emulator's Chrome browser

1. Install/open **Android Studio** on the student's PC and create any basic project or open Device Manager.
2. **Tools → Device Manager → Create device** → select a Pixel device → download a supported system image → start the emulator.
3. Open Chrome inside the emulator.
4. In the address bar, enter:
   - **If Tomcat is on your Rocky Linux VM:** `http://<VM-IP>:<TOMCAT-PORT>/nexus-coffee/` (VM must be reachable from your workstation/emulator network).
   - **If Tomcat runs directly on the Windows/Mac computer hosting the emulator:** `http://10.0.2.2:<TOMCAT-PORT>/nexus-coffee/`.
5. Test drinks, quantity, total, and order creation again. Capture a screenshot.

`10.0.2.2` is a special emulator alias to the **computer running Android Studio**, not automatically an alias to a remote Rocky Linux VM. For a VM on another host, use the VM's reachable address, a permitted hostname, or appropriate tunneling.

## Path 2 — Wrap the web app inside a simple Android Studio WebView

The ZIP contains `android-webview-example/` with `MainActivity.java` and a manifest fragment. **This is a companion snippet, not a complete Gradle Android Studio project.** Create a new Android Studio **Empty Views Activity (Java)** project (not a Compose-only Activity) and replace the generated Activity's content with the example, retaining your project's actual package name.

1. AndroidManifest.xml: add `<uses-permission android:name="android.permission.INTERNET"/>` under the `<manifest>` root.
2. Put a WebView on the screen programmatically as demonstrated in `MainActivity.java`.
3. Change `APP_URL` to the full Tomcat URL accessible to the emulator.
4. For an HTTP-only student test server, the provided manifest example shows `android:usesCleartextTraffic="true"`. **Development only**. Prefer HTTPS in any deployed application and remove the cleartext exception.
5. Click **Run** on the emulator and check the same menu and order flow.

**Important:** A WebView packages the **web interface** in an Android application; it does not compile the Tomcat Java Servlet into the APK. The backend continues running on Tomcat. For a native Android app later, build a Kotlin/Java UI that calls the same API.

## Alternative without installing Android Studio

The browser's mobile device-emulation tool (F12 → Toggle device toolbar) gives a fast **appearance preview**, but it is not a full Android runtime. Cloud phone emulators generally need a published URL or APK and may have access restrictions; for a private classroom VM, Android Studio Emulator is the more reliable integration test.

**Instructor approval:** Collect one desktop screenshot, one mobile-browser screenshot, and one emulator screenshot before proceeding to Jenkins.

---

## Lesson 10 — Maven turns Java code into a deployable WAR

**Why:** repeatable builds avoid compiling files by hand. Maven reads the project's `pom.xml`.

```bash
mvn -version
mvn clean
mvn test
mvn package
mvn verify
ls -lh target/nexus-coffee.war
unzip -l target/nexus-coffee.war | head -25
```

- `compile`: turns `.java` into `.class` files.
- `test`: runs JUnit tests (`CoffeeShopTest`).
- `package`: packages classes and website into `target/nexus-coffee.war`.
- `verify`: runs the build lifecycle through verification.
- `war`: Java web archive; Tomcat expands/loads it as a web application.

**Tomcat 9 compatibility:** Maven declares `javax.servlet-api` with `provided` scope so the server supplies its own Servlet API. Do not bundle a second servlet runtime inside the WAR.

**Exercise:** change Java's Latte price from `450` to `500`. The unit test expecting `972` should fail. Update the test *only if the new requirement is approved*, and synchronize the HTML/JavaScript displayed menu price. This shows why tests and the server-side price must agree.

## Lesson 11 — Git → Jenkins → Maven → Tomcat

**Why:** a CI/CD pipeline checks code, runs tests, builds one artifact, and deploys only when ready.

```text
Student edits project
    ↓
Git commit and push to GitHub
    ↓
Jenkins pipeline (Jenkinsfile)
    ↓
Checkout → Java/Maven checks → mvn clean verify
    ↓
JUnit reports → archive nexus-coffee.war
    ↓
Optional deployment approval/parameter
    ↓
SSH copy WAR to /opt/tomcat/webapps on Tomcat server
    ↓
Browser / Android emulator smoke test
```

### Part A — Publish repository

```bash
cd ~/Nexus_Coffee_Java_Lab
git init
git add .
git commit -m "Initial Nexus Coffee Java Maven application"
git branch -M main
git remote add origin https://github.com/<YOUR-ACCOUNT>/nexus-coffee-java.git
git push -u origin main
```

Create the remote repository first. Use an appropriate SSH key or personal access token; do not store passwords in Git.

### Part B — Configure Jenkins

1. Verify the Jenkins agent has **Java 21** and **Maven**. Jenkins itself can use the same JDK if its version supports it.
2. **New Item → Pipeline** → name `nexus-coffee-java`.
3. Under Pipeline, choose **Pipeline script from SCM**, select Git, enter the repository URL, and set `Script Path` to `Jenkinsfile`.
4. Run the job first with **DEPLOY_TO_TOMCAT unchecked**. Observe Checkout, Java/Maven checks, `mvn -B clean verify`, test report, and archived WAR.
5. Click the build's artifacts and confirm `target/nexus-coffee.war` exists.

### Part C — Prepare optional SSH deployment (instructor-admin setup)

The included Jenkinsfile demonstrates an **optional** deploy using the Jenkins SSH Agent plugin, credential ID `tomcat-deploy-ssh`, a restricted SSH account `nexusdeploy`, and a target directory `/opt/tomcat/webapps`.

Before enabling deployment, an administrator must:

- Create a **dedicated least-privilege deploy account/key** and a secured way to install the WAR (a narrowly scoped deploy directory/permission, or a controlled deployment service). Do not grant arbitrary root or blanket writable permissions to Tomcat directories.
- Register its **private key** in Jenkins Credentials as `tomcat-deploy-ssh`; **never put the key into Git**.
- Ensure the Jenkins build agent trusts the correct Tomcat host's SSH host key in `~/.ssh/known_hosts`; the pipeline intentionally uses `StrictHostKeyChecking=yes`.
- Update `DEPLOY_HOST`, `DEPLOY_USER`, and `DEPLOY_DIR` in `Jenkinsfile` to match the lab. The sample will **not deploy unchanged** because `DEPLOY_HOST` is a placeholder.
- Install/configure the **SSH Agent** plugin and ensure the Jenkins agent can reach the server on SSH.
- Confirm Tomcat WAR deployment is enabled and that the deployment mechanism is appropriate for the existing installation.

Run the job again with **DEPLOY_TO_TOMCAT checked**. Deployment should occur **only after tests succeed**. Visit the target app URL and check Tomcat logs for errors.

**Same-VM option:** If Jenkins and Tomcat run on the same VM, still use a restricted deployment account or an administrator-controlled deploy step. The build artifact is the same WAR. Do not run the Jenkins service as root just to copy a file.

### Student challenge: break the pipeline on purpose

Change the tax calculation or Latte price so the JUnit test fails → commit/push → observe Jenkins stop **before** deployment. Fix and push → Jenkins becomes green → deploy → verify website and Android emulator.

## Troubleshooting

| Symptom | Likely cause / check |
|---|---|
| `mvn: command not found` | Install Maven; check PATH |
| `invalid target release: 21` | Maven is running with older JDK; `mvn -version` |
| `package javax.servlet does not exist` | Maven could not fetch dependency; check `pom.xml`, network, Maven logs |
| HTTP 404 at `/nexus-coffee/` | WAR not deployed; incorrect context path; Tomcat logs |
| `Address already in use` | Jenkins/nginx/Tomcat listener conflict; check `ss -tulpn` |
| UI shows but demo order fails | Servlet not deployed, wrong context/API URL, or blocked network; inspect DevTools Network tab |
| API returns 400 | Invalid drink or quantity outside 1–20 |
| Android emulator cannot connect | Check whether Tomcat is on host or VM; use reachable VM IP; firewall/routes/HTTP policy |
| Android WebView blank | INTERNET permission, URL, Android cleartext policy, WebView JavaScript, or TLS problem |
| Jenkins fails on deploy | Credential ID, SSH Agent plugin, known_hosts, SSH reachability, permissions |
| Test fails after price edit | Expected totals and menu pricing out of sync |

## Instructor notes and expected outputs

- **Lesson 4 / 5:** `972` cents ($9.72) for two $4.50 lattes, using 8% demo tax.
- **Lesson 8:** a `.class` file and bytecode displayed by `javap -c`.
- **Lesson 9:** working purple/white responsive Nexus Coffee menu, Java-backed demo order, JSON order list.
- **Checkpoint A:** approved desktop + mobile-browser screenshot.
- **Checkpoint B:** approved Android emulator screenshot. Students should understand they previewed a web app, not compiled server Java into an APK.
- **Lesson 10:** passing tests and a deployable `target/nexus-coffee.war`.
- **Lesson 11:** Jenkins successful build, archived WAR, and (after admin setup) deployment to Tomcat 9.

### Differences to demonstrate: Python versus Java

| Concept | Python | Java |
|---|---|---|
| Source | `.py` | `.java` |
| Variable | `quantity = 2` | `int quantity = 2;` |
| Constant | `TAX_PERCENT = 8` (convention) | `final int TAX_PERCENT = 8;` |
| Function | `def total(...):` | `static int total(...) { ... }` |
| Object | `class Order:` | `class Order { ... }` |
| Collection | `[]` / `list` | `List` / `ArrayList` |
| Execution | CPython bytecode interpreter/VM | `javac` bytecode + JVM interpreter/JIT |
| Simple web framework | Flask | Servlet on Tomcat |
| Deployment | Python process / WSGI server | Maven WAR → Tomcat |

### Suggested follow-on labs

1. Replace in-memory orders with PostgreSQL + JDBC/JNDI connection pooling.
2. Add an Android native Activity that uses an HTTP API rather than WebView.
3. Introduce Docker only after students understand the direct WAR deployment.
4. Add a staging environment, approval gate, rollback, and automated smoke tests.

---

## Official technical references

- Apache Tomcat 9 documentation: https://tomcat.apache.org/tomcat-9.0-doc/
- Maven WAR plugin: https://maven.apache.org/plugins/maven-war-plugin/
- Android emulator networking: https://developer.android.com/studio/run/emulator-networking
- Android WebView connecting to local servers: https://developer.android.com/develop/ui/views/layout/webapps/access-local-server
