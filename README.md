# Information Registration

This is a simple Java project that creates a graphical interface for registering personal information, such as name, last name, profession, and age. The interface consists of text fields for entering data and buttons for actions such as "OK" (to confirm registration) and "Clear" (to clear the fields).

## Features

**Input Fields:** The form has fields for:
- Name
- Last Name
- Profession
- Age

**Buttons:**
- **OK:** Displays a message with the entered data and confirms the registration.
- **Clear:** Clears all input fields and the final message.

**Message Display:** After clicking "OK", a message with the entered data is displayed in the interface.

## Code Structure

The code is divided into distinct parts that organize the graphical interface and the functionalities. Let's look at the main components:

### 1. Fonts and Layout Settings

The code uses the Arial font with size 18 and bold style for all visible text in the interface. The layout is built with `JPanel`, and the main layout is `BorderLayout`, with a `GridLayout` for the input fields and buttons.

### 2. Text Fields and Labels

The interface has four text fields (`JTextField`) for data entry, with indicative labels (`JLabel`). Each field has a panel (`JPanel`) to group the label and the input field. These fields are configured as follows:

- Name (`tfName`)

- Last Name (`tfLastName`)

- Profession (`tfProfession`)

- Age (`tfAge`)

The "Age" text field has a special conversion. When capturing the value entered in this field, the received `String` must be converted to an integer value, since age is a number. This is done using the `Integer.valueOf(age)` method, which converts the received `String` into an integer value. This converted value is then used in the final message displayed to the user.

### 3. Buttons

Two buttons are added to the interface:

- **OK:** When this button is clicked, the data entered in the text fields is retrieved, formatted into an HTML string, and displayed on the screen.
- **Clear:** This button clears all input fields and the displayed message.

### 4. Final Message

After filling in the fields and confirming with the "OK" button, a message is generated showing the entered data. If the "Clear" button is pressed, the message is erased.

### 5. Behavior and Actions

When the "OK" button is pressed, the text from the input fields is retrieved using the `getText()` method, and the age is converted to an integer value with `Integer.valueOf()`. The message with the entered data is generated in HTML and displayed in the center of the interface.

When the "Clear" button is pressed, the text fields are cleared with `setText("")` and the final message is erased.

### 6. Main Window

The main window (`JFrame`) is configured with a title, size, bounds, and closing behavior. It contains:

- The registration form in the top panel
- The final message in the center panel
- The buttons in the bottom panel
