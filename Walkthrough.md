This walkthrough demonstrates how Quiz Whiz can be used to generate a file which can be imported into Moodle.

## 1. Look at the example file
Open the file `docs/example.md` (the file is within the `docs` folder). It should look like this:

<img src='https://github.com/lewisforbes/Quiz-Whiz/blob/main/docs/images/example_input.png' width='50%'>

This file contains quiz questions. When using the program, you will write your own file of this this format.

## 2. Construct the command
The basic command format is `python3 main.py InputFilepath --OutputType`. Because we are importing to Learn, we change `--OutputType` to `--learn`:

`python3 main.py docs/example.md --learn`

## 3. Run the command 
1. Open the program folder in the terminal ([instructions](https://www.wikihow.com/Open-a-Folder-in-Cmd))
2. Run `python3 main.py docs/example_input.md --learn`


This should yield the following output:

<img src='https://github.com/lewisforbes/Quiz-Whiz/blob/main/docs/images/example_program_output1.png' width='60%'>

## 4. Examine output & fix mistakes
The program gave a warning because it detected a potential mistake. This mistake occured becasuse there is no newline between the question and answers in the first question of the example. To fix this, open `docs/example_input.md` and change the first question to:

```
# Which ocean is the warmest?

- ^Atlantic
- Pacific
- Arctic
```
Save the file after adding the newline.

## 5. Rerun the program
Rerun `python3 main.py docs/example_input.md --learn`. There should now be no warnings, and the parse table shows one less essay question and one more multiple choice question, as a result of the first question now being parsed correctly.

<img src='https://github.com/lewisforbes/Quiz-Whiz/blob/main/docs/images/example_program_output2.png' width='60%'>

## 6. Access the output
The file created by the program can be found in the `output` folder, and it's called `LEARN_example_input.txt`. It can be imported into Learn using these [upload instructions](https://help.blackboard.com/Learn/Instructor/Ultra/Tests_Pools_Surveys/Reuse_Questions/Upload_Questions). The output should look like [this file](LEARN_example_input.txt).

To change where the output is saved, use the `--output` flag. For example, including `--output to_upload` will save the output to the `to_upload` directory.
