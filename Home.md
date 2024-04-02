**Welcome to the exploration-activity-2-AndrewDoanTran wiki!**

# **1. Which package/library did you select?**

The library I select for this program Graphic User Interface in Racket.

#  2. What is the package/library?

## > The purpose does it serve:

With a variety of fundamental tools, the library facilitates the development of graphics and allows for picture editing. It also offers drawing contexts, like bitmaps and PostScript files, so users may do low-level graphics operations.

## > How do use you it?

To utilize this library, there is no requirement to install additional software or packages. Simply install the Racket language on your device and include the line "#lang racket/gui" in your code. This enables the use of the Racket GUI functionalities. For further guidance on creating text fields and other components, refer to the Racket documentation, which provides valuable tools to support the creation of GUI programs.

## >Important part(some useful feature in this library)

*Creating Windows: The fundamental components of GUI programs, including frames (top-level windows), modal dialogues, menus, buttons, check boxes, text fields, and radio buttons, are all provided as classes within the windowing toolbox.[1]

*Creating message: A static bitmap or line of text serves as a message control, where the bitmap or text aligns with the message's label. Additionally, message controls offer various features such as label customization, styles, fonts, and colors. For instance, users can opt for styles like italic, bold, or underline to enhance the appearance of the message.[2]


*Creating text fields (text-field%): An editable text field with an optional label displayed in front of it is referred to as a text-field% object. There are two types of text fields:

Single-line text field: Only one line of text is visible. When the user presses the Return or Enter key while the text field is focused, a unique control event is generated. Notably, the text field's frame or dialogue does not handle this event directly (refer to on-traverse-char in top-level-window<%>).
Multi-line text field: Several lines of text are visible, and pressing Enter does not trigger any special behavior.
Furthermore, text fields in the Racket GUI offer features for customizing labels, styles, fonts, and colors, similar to the message feature.[3]


*Creating button: The callback mechanism of a button is activated each time a user clicks the button. When creating each button, an initialization argument containing a callback procedure is supplied. This procedure defines the action to be performed when the button is clicked, allowing for dynamic and interactive behavior in GUI applications.[4]

*Editor function: Functions such as copy-clipboard, copy-append-clipboard, cut-clipboard, and undo are utilized to construct a text editor widget, facilitating users in viewing and editing text. This widget is frequently employed in graphical user interfaces to grant users the capability to input and modify textual information with ease.[5]


# **3. What are the functionalities of the package/library?**

**_Sample code:_**

_; Make a frame by instantiating the frame% class_
_(define frame (new frame% [label "Employee salary calculator"]_
_[width 350] ; set the width of window in R_
_[height 300] ; set the height of window in R_
_))_

> These line of code is create a frame with the label "Employee salary calculator", and the frame has the length of width and height followed by these size 350, 300.

**_Sample code:_**

_(define welcome (new message% [parent frame]_
_[label "Welcome to program!"]))_

> These line of code is create a message in the gui racket

**_Sample code:_**

_(define text-field-name (new text-field%_
_[parent frame]_
_[label "\n***Name employee: "]_
_[init-value ""]_
_[style '(single)]_
_[font normal-control-font]_
_[enabled #t]))_

> These line of code is creating a text-field. The code has style '(single), and the font is normal-control-font. THe user can input the value that they want to input to the program to do the function.

**_Sample code:_**

_(define calculate (new button%_
_[parent frame]_
_[label "Calculate"]_
_[callback (lambda (button event)_
_(let* ([name (send text-field-name get-value)]_
_[ID (send text-field-ID get-value)]_
_[position (send text-field-position get-value)]_
_[hours (string->number (send text-field-hours get-value))]_
_[late-times (string->number (send text-field-late-times get-value))])_
_(send output-label set-label (format "~a, ID: ~a has $~a for this month." name ID (number->string (salary-cal hours position late-times)))))_
_)]))_

> These line of code is creating a button. The code has callback, create a lambda function that get input from user as type text, then convert the text to integer, number or string ... Then use that values as parameter to call the function to calculate the result. After calculate the result, the result will be displayed on the message by format followed these order name, id, salary.

**_Sample code:_**

_(define (salary-cal total-hours position late_times)_
_(define punishment 0)_
_(define position-salary 0)_

_; Calculate the punishment based on the number of times late_
_(cond_
_[(< late_times 4) (set! punishment 50)]_
_[else (set! punishment 100)]_
_)_

_; Determine the position salary based on the employee's position_
_(cond_
_; Using string-downcase to lower case the string_
_[(string=? (string-downcase position) "manager") (set! position-salary 25)]_
_[(string=? (string-downcase position) "supervisor") (set! position-salary 17)]_
_[else (set! position-salary 14.75)]_
_)_

_; Calculate the salary based on the total hours and position salary_
_(define salary (- (* total-hours position-salary) punishment))_

_; Ensure that salary is not negative_
_(cond_
_[(< salary 0) (set! salary 0)])_

_salary) ; Return the calculated salary_

> These line of code is the main function of this program, because this function is supporting the user to calculate the salary of employees. In this function, the function take parameters from input to calculate, how many times the employee was late, total hours that they worked for the past two week. Then calculate the final result.

**_Sample code:_**

_(define clear-button (new button%_
_[parent frame]_
_[label "Clear"]_
_[callback (lambda (button event)_
_(send text-field-name set-value "")_
_(send text-field-ID set-value "")_
_(send text-field-position set-value "")_
_(send text-field-hours set-value "")_
_(send text-field-late-times set-value "")_
_(send output-label set-label "\t\tThe result will be printed here")_
_)]))_

> This is a function that clear all text-field and reset everything back to begin after the users input some information of previous employee. After, clicking on the button, the program will set everything back to beginning.

# 4. When was it created?

I can not find the when was this library created. In my opinion, this library is created same time with racket language.


# 5. Why did you select this library?

Similar to my previous exploration activity with Graphic User Interface (GUI) in Python, I chose this library out of curiosity about how GUIs differ across programming languages. As a computer science student accustomed to coding in IDEs and running programs in terminal interfaces, I lacked exposure to visual applications resembling those found on computers or smartphones. This curiosity led me to explore GUIs, and now, having gained familiarity with basic features and window creation, I seek to compare GUI development across languages. Initially daunted by the perceived complexity of Racket's syntax, I found GUI creation surprisingly manageable. My aim is to establish a solid foundation in GUI development across multiple languages, providing me with the opportunity and knowledge to delve deeper into the realm of graphical user interfaces.

# 6. How did learning the package/library influence your learning of the language?

After acquiring proficiency in this library, I've gained the ability to develop basic GUI programs in Racket with ease. Compared to other languages, Racket's GUI development is notably straightforward. Mastering this library has bolstered my confidence in learning Racket, dispelling initial concerns about its complexity. The simplicity of Racket's GUI toolkit makes it intuitive to comprehend and implement. An intriguing aspect of Racket's GUI is the flexibility to customize styles, fonts, and other visual elements to enhance aesthetics. Additionally, I've learned techniques for converting text inputs into numerical or string formats and passing them as parameters to functions. Moreover, I've clarified the utility of lambda functions, which I previously found puzzling. Now, I recognize their application in creating buttons and executing specific tasks within GUI programs.

# 7. How was your overall experience with the package/library?

This package is too Wonderfull and interesting, I do not think I will not wait until when to recommend someone.
I think I will continue to discover and make more feature for this library




**# Reference**

[1] https://docs.racket-lang.org/gui/windowing-overview.html#%28part._.Creating_.Windows%29

[2] https://docs.racket-lang.org/gui/message_.html

[3] https://docs.racket-lang.org/gui/text-field_.html

[4] https://docs.racket-lang.org/gui/button_.html

[5] https://docs.racket-lang.org/gui/Editor_Functions.html