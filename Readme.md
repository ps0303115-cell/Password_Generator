#Python Random Password Generator:
  A lightweight command-line password generator built using the core runtime of Python.  
  Generate secure, unpredictable passwords with 'letters + numbers + uppercase injection'.

#Features:
  -Generate multiple passwords at once
  -Custom length for each password
  -Random lowercase letters ('a-z')
  -Random digits ('0-9') inserted in the first half
  -Random uppercase letters inserted in the second half
  -Minimum password length enforced (3 characters)
  -No external dependencies — uses only the built-in 'random' module

#Setup & Run:
  -Clone the repository:
    git clone https://github.com/yourusername/password-generator.git
  -Go into the project folder:
    cd password-generator
  -Run the script:
    python main.py


#Note:
  The number and uppercase replacement functions currently return inside the loop, so only one character is modified.#How It Works:
  -Takes user input for:
        -Number of passwords
        -Individual password lengths (min 3)
  -Generates random character strings
  -Injects:
        -Numbers → first half
        -Uppercase letters → second half
  -Prints labelled passwords instantly

#Project Structure:
  password-generator/
  ├── Source Code File.py
  ├── README.md

  To apply multiple modifications, move return outside the loop if extending this project.
