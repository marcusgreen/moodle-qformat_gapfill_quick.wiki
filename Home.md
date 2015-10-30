This Moodle import filter is designed to work only with the Gapfill question type.
https://docs.moodle.org/29/en/Gapfill_question_type.
It allows the creation of plain text files outside Moodle which can then be imported via Question Bank/Import. This is based on the concepts in the Moodle Gift format type https://docs.moodle.org/en/GIFT_format. 

The benefit of this type of filter is that it allows the creation of large numbers of questions with slight variations with the "click wait" cycle inherent in creating via the Moodle interface.

The filter ships with an example file illustrating most of the features of the filter. The filter is restricted to only using the [ and ] characters as gap delimiters.

If you create a file called question.txt containing
The [cat] sat on the [mat] 
It will create a question a question with two gaps and the words cat and mat as the draggable possible answers.
To add some distractors change the file to contain 
The [cat] sat on the [mat] ~[hat,fat,bat,rug] 

The example file shows how the various types of feedback can be added and options set such as case sensitivity.

Each new question is indicated by putting in a blank line. By default the name will be the start of the question text. To give a specific name to a question such as Q1 use the following notation 

::Q1::[cat] sat on the [mat] ~[hat,fat,bat,rug]

