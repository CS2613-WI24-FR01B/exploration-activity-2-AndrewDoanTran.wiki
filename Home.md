**Welcome to the exploration-activity-2-AndrewDoanTran wiki!**
# **1. Which package/library did you select?**
   The library I select for this program Graphic User Interface in Racket. 
# **2. what is the package/library?**

## > The purpose does it serve:
 > > The library support you to create some graphics and setting the images with some basic tool in this library. Besides that, it gives you drawing contexts, such PostScript files and bitmaps, so you can work with low-level graphics.

## > How do use you it?
> > For this library, you do not need to install any software or package to run this library. You only need to install Racket language on your device, and in your code just put one line "#lang racket/gui". Then you can use the gui on racket language. For more information, how to create text, test field... you can visit on racket document for more useful tools that can support you to create your own program with gui.

## Important part(some useful feature in this library)
> > *Creating Windows: The fundamental components of GUI programs, such as frames (top-level windows), modal dialogues, menus, buttons, check boxes, text fields, and radio buttons, are all available as classes in the windowing toolbox.

> > *Creating message: A static bitmap or line of text serves as a message control. The bitmap or text matches the label of the message. Besides that, inside the message have some feature such as label, style, font, colour... For example, we can choose style for message is italic bold underline... 

> > *Creating textfield(text-field%): An editable text field with an optional label shown in front of it is called a text-field% object. Two types of text fields exist:
 There is only one line of text shown, and when the user hits Return or Enter (while the text field is focused), a unique control event is created; the text field's frame or dialogue do not handle this event (see on-traverse-char in top-level-window<%> ).

 There are several lines of text visible, yet Enter is not treated differently.
Moreover, the textfield in racket gui also have some feature to set up the label, style, font, colour... same as message feature.

> > *Creating button: The callback mechanism of a button is triggered each time a button is clicked by the user. Upon creating each button, an initialization argument containing a callback procedure is provided. 

> > *Editor function: copy-clipboard, copy-append-clipboard, cut-clipboard, undo, ... Those function are used to create a text editor widget that allows users to view and edit text. This widget is commonly used in graphical user interfaces to provide users with the ability to input and modify textual information.

# **3.What are the functionalities of the package/library?

_Sample code:_

; Make a frame by instantiating the frame% class
(define frame (new frame% [label "Employee salary calculator"]
                   [width 350] ; set the width of window in R
                   [height 300] ; set the height of window in R
                   ))

These line of code is create a frame with the label "Employee salary calculator", and the frame has the length of width and height followed by these size 350, 300.

_Sample code:_

(define welcome (new message% [parent frame]
                          [label "Welcome to program!"]))

These line of code is create a message in the gui racket

_Sample code:_

(define text-field-name (new text-field%
                        [parent frame]
                        [label "\n***Name employee: "]
                        [init-value ""]
                        [style '(single)]
                        [font normal-control-font]
                        [enabled #t]))

These line of code is creating a text-field. The code has style '(single), and the font is normal-control-font. THe user can input the value that they want to input to the program to do the function.


_Sample code:_

(define calculate (new button%
                       [parent frame]
                       [label "Calculate"]
                       [callback (lambda (button event)
                                   (let* ([name (send text-field-name get-value)]
                                          [ID (send text-field-ID get-value)]
                                          [position (send text-field-position get-value)]
                                          [hours (string->number (send text-field-hours get-value))]
                                          [late-times (string->number (send text-field-late-times get-value))])
                                     (send output-label set-label (format "~a, ID: ~a has $~a for this month." name ID (number->string (salary-cal hours position late-times)))))
                                     )]))


These line of code is creating a button. The code has callback, create a lambda function that get input from user as type text, then convert the text to integer, number or string ... Then use that values as parameter to call the function to calculate the result. After calculate the result, the result will be displayed on the message by format followed these order name, id, salary.


_Sample code:_

(define (salary-cal total-hours position late_times)
  (define punishment 0)
  (define position-salary 0)

  ; Calculate the punishment based on the number of times late
  (cond
    [(< late_times 4) (set! punishment 50)]
    [else (set! punishment 100)]
    )

  ; Determine the position salary based on the employee's position
  (cond
    ; Using string-downcase to lower case the string
    [(string=? (string-downcase position) "manager") (set! position-salary 25)]
    [(string=? (string-downcase position) "supervisor") (set! position-salary 17)]
    [else (set! position-salary 14.75)]
    )
  
  ; Calculate the salary based on the total hours and position salary
  (define salary (- (* total-hours position-salary) punishment))
  
  ; Ensure that salary is not negative
  (cond
    [(< salary 0) (set! salary 0)])
  
  salary) ; Return the calculated salary
 
   
These line of code is the main function of this program, because this function is supporting the user to calculate the salary of employees. In this function, the function take parameters from input to calculate, how many times the employee was late, total hours that they worked for the past two week. Then calculate the final result.


_Sample code:_

(define clear-button (new button%
                       [parent frame]
                       [label "Clear"]
                       [callback (lambda (button event)
                                   (send text-field-name set-value "")
                                   (send text-field-ID set-value "")
                                   (send text-field-position set-value "")
                                   (send text-field-hours set-value "")
                                   (send text-field-late-times set-value "")
                                   (send output-label set-label "\t\tThe result will be printed here")
                                   )]))


This is a function that clear all text-field and reset everything back to begin after the users input some information of previous employee. After, clicking on the button, the program will set everything back to beginning.

# **4.When was it created?
> > I can not find the when was this library created. In my opinion, this library is created same time with racket language. 

# **5.Why did you select this library?
 > > As the previous "Explore Activity 1", I has discovered the Graphic User Interface on Python. The reason I picked this library is the same reason with previous explore activity because I am curious about what graphic user interface in each language look like. As a computer science student, I just only write the code on the IDE, then run the program on the terminal with black and white colour. I never visualize that an program with the window looks like, whether its look like an application on computer or smart phone... So I am curious about Graphic User Interface. Now I know some basic features and know how to make a window or graphic of a program. And I want to know that, which language will be easier to make gui. Then I choose this language to make a gui program, at first I thought this program will be hard to make a gui because the syntax of this language is very complicated, but it is not I expected. The final reason that, I want to build more foundation to create a gui with more languages, then I will have the chance and idea to go further with graphic user interface.

# **6.How did learning the package/library influence your learning of the language?
> > After learning this library, I know how to create a basic program with gui library in Racket. The gui in this Racket, is easier to create than another language. Learning this library, help me feel more confident for learning this language, it is not hard as I think. And the gui of this language is very basic to understand and create. The interesting that gui of Racket, that I can pick the style, font... to look better. Besides that, I have a chance to learn that how to convert text to number or string, then pass all inputs to a function to do. Moreover, some previous lab, I curious about what is the purpose lambda function is used for, now I can see the lamdba function is applied to create a button then do some instance function to do task.

# **7. How was your overall
