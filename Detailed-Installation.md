Follow the four steps below to install.


## 1. Ensure Python3 and Pip are installed.
Run ``python3 --version``. If you get an "comand not found" error, [install Python3](https://www.python.org/) and ensure it's on Path.

Run ``pip --version``. If you get an "comand not found" error, [install Pip](https://pypi.org/project/pip/) and ensure it's on Path.

## 2. Download the program
Do one of following:
- [Download directly](https://github.com/lewisforbes/Quiz-Whiz/archive/refs/heads/main.zip) and extract the files.
- Use Git clone.

## 3. Open folder in terminal
Open the unzipped folder in the terminal ([windows instructions](https://www.wikihow.com/Open-a-Folder-in-Cmd)). The path of the folder will end in `Quiz-Whiz-main` or `Quiz Whiz`.


## 4. Install dependencies
Run ``python3 main.py``. 
If you get a ``No such file or directory`` error, you do not have the correct folder open in the terminal.

Follow instructions to install required dependencies:

- If the required Pip packages are not already installed, the program will prompt you to install them. Type `yes` to proceed.
- If Pandoc is not already installed, the program will ask you to install it. Type `yes` to proceed.

## 5. Check installation was succesful.
The program is installed when the following message occurs after runnning `python3 main.py`:

```
> python3 main.py
----------------------------------
All installation requirements met.
----------------------------------
Run `python3 main.py -h` for usage information.
Run `python3 main.py assets/example_input.md --learn` for example usage.
```

## Next steps
Once the program has been installed, follow the [walkthrough](https://github.com/lewisforbes/Quiz-Whiz/wiki/Walkthrough) to learn how to use it. 