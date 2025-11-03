🧮 Java Swing Calculator

A simple GUI-based Calculator built using Java Swing and AWT. It supports basic arithmetic operations such as addition, subtraction, multiplication, and division — with a clean and responsive user interface.

⸻

🚀 Features

✅ Performs Addition, Subtraction, Multiplication, Division ✅ Supports decimal inputs ✅ Has a clear (“C”) button to reset input ✅ Error handling for division by zero ✅ Built with Swing and AWT layout managers ✅ User-friendly interface with responsive button grid

⸻

🖼️ Preview

When you run the program, a calculator window appears like this:

| 123 + 45 |

| 7 | 8 | 9 | / | | 4 | 5 | 6 | * | | 1 | 2 | 3 | - | | 0 | . | = | + | | C |

⸻

⚙️ How It Works • Numbers and operators are entered using on-screen buttons. • Press = to calculate the result. • Press C to clear the display. • The calculator automatically handles decimal points and prevents invalid inputs.

⸻

🧩 Code Structure

Component Description JFrame Main window of the calculator JTextField Displays the current input and result JPanel (GridLayout) Holds calculator buttons in a grid ActionListener Handles all button click events StringBuilder currentInput Stores the user’s current number input firstNum, operator Stores the first operand and operator until = is pressed

⸻

💻 How to Run

🪟 For Windows / macOS / Linux 1. Clone this repository:

git clone https://github.com//java-swing-calculator.git

2.	Navigate to the project folder:
cd java-swing-calculator

3.	Compile the code:
javac Calculator.java

4.	Run the program:
java Calculator

⸻

🛠️ Requirements • Java JDK 8 or later • Any IDE (Eclipse, IntelliJ IDEA, VS Code, or terminal)

⸻

🧠 Concepts Used • Object-Oriented Programming (OOP) • Event Handling in Java • Swing GUI components (JFrame, JButton, JTextField, JPanel) • Layout Management (BorderLayout, GridLayout)

⸻

📄 License

This project is open-source and available under the MIT License.

⸻

👨‍💻 Author

Boyapati Amith Narayan  boyapatiamith@gmail.com
