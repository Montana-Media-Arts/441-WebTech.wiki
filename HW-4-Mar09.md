_Due March 9th, 2017 before class starts_

# Starting to work with Node.js

For this HW assignment, you are to install and start working with Node.js. You will be asked to produce a number of simple files that perform utilitarian tasks on the server computer.


## Install node.js

If you have not already done so, you should [install Node.js] for your operating system and ensure it is working.

NOTE: please install the latest LTS version and not the
"v7 Current" version.

NOTE: It is suggested you leave the pre-selected install options as they are. These are "very sensible" install options.

#### Testing Node

To test node JS;

On Unix systems, open the terminal and execute the `node` command, which should open an interactive node session in which you can type valid javascript code.

On windows, open the node-bash executable, which will do that same.

**{ TODO: }**

- declare a variable, and initialize it to an integer value. `var der = 35;`
- Call the variable. `der`
- Perform math on that variable. `der += 10;`


## HW-Files

For this assignment, you are to download a zip'd file containing empty files that you are to fill in.

- [Download Zip HW-4 Directory](https://github.com/Montana-Media-Arts/441-web-technologies/raw/master/HW_Examples/HW-4/HW-4.zip)

After downloading the directory and un-zip-ing it, you should move it to your git repository for this course.


## 1. Console Printing

Open `01_printing.js`.

When this file is executed, it should print a multi-line string to the console. Line one should be blank. (i.e. There should be a blank line between the node call, and the printing. Line two should say: "`The name of this file is 01_printing.js`". Line three should say: "`Whoa, part 1 is done`".
Line 4 should be another blank line.

To accomplish the second line, you should use a template literal string, which references a variable which is set within your code to the filename. (For example, you string might look like: ` `The name of this file is ${name_of_file}` `. To access and set the filename you will need to use the global info variable as well as the "path" module.

All lines need to be created using a single log function. (i.e. you cannot call the log function more than 1 time.)

#### Example

The file will be run with the following command (`node 01_printing.js`), which should produce the following results. (NOTE: '$' represent a command prompt line, not output code or a character included in the execution the app.)

```bash
$ node 01_printing.js

The name of this file is 01_printing.js
Whoa, part 1 is done.

$
```


## 2. Shell Variable Printing

Open `02_shell_var_printing.js`

Write an application that can parse input variables supplied with the node call and print these to the console. This app should be capable of discarding flags (i.e. `-f` and/or `--flag`) and only printing the proceeding variables, each on their own line.

Furthermore, your app should be looking for a "message" flag signified by "`-m`". The value following this flag should be printed last, regardless of where it comes in the input variable sequence and should have a blank line above it.

When I test this app, I will include a number of values proceeded by flags (i.e. `--flag "some value"`).

You will need to leverage the 'process' module to complete this exercise.


#### Example

Here are a few examples of possible app calls, and expected output.

```bash
$ node 02_shell_var_printing.js --flag hahaha -f "when is lunch?" -m "Hey There!"

hahaha
when is lunch?

Hey There!
```

```bash
$ node 02_shell_var_printing.js -f "lets" -m buffs --flag go

lets
go

buffs
```

## 3. Interactive Fibonacci Printing

Open `03_fib_print.js`

Write an app that asks the user for a Fibonacci sequence level, prints out the value, then asks the user to type another number or to type 'exit'.

#### Example

```bash
$ node 03_fib_print.js

Please enter a Fibonacci number to computer? 3
Fib 3 => 2

Enter another Fib number to compute or 'exit' > 10
Fib 10 => 55

Enter another Fib number to compute or 'exit' > der
der is not a valid value...

Enter another Fib number to compute or 'exit' > 1000
1000 is to high, please only enter number below 80...

Enter another Fib number to compute or 'exit' > 20
Fib 20 => 6765

Enter another Fib number to compute or 'exit' > exit

$
```

#### Further Spec

Your app should check that values entered are integers below 80. If the value does not meet those requirements, the app should tell the user, and re-ask the prompt.

When the user enters `exit` that app should exit.

You are required to use the readline module to create a interface for stdin/stdout.


# Weekly Readme.md

So in addition to the homework files, you should write a readme, or short technical description of your process, trials, triumphs, etc. 


# SUBMISSIONS

When you are finished, provide a link to the HW-4 directory in your git repo.

- Michael Musick [submission](https://github.com/Montana-Media-Arts/441-web-technologies/tree/master/HW_Examples/HW-4)
- Cheyanne Flickinger [submission](https://github.com/CEFSTUDIO/441-work/tree/master/HW-4)
- Brandon Rolquin [submission](https://github.com/Br0210/441-work/tree/master/HW-4)
- Mariah Forbes [submission](https://github.com/mf217126/441work/tree/master/HW4_response)
- kyle gustafson[submission](https://github.com/SN0WH0USE/441-web-design/tree/master/HW-4)