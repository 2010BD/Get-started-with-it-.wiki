#a Englist
This lesson will take you to know python, a simple and easy to understand programming language.
The turtle Library in Python is a very interesting library. So in this on-1, we will learn some simple codes in turn. They are [forward, turn left, turn right, change the size of the brush, and how to create the brush, import the library, and run the code]. Let's start

#The python codes see

import turtle #Start by importing the turtle library ， be careful：！！！You can't write the names of import and library wrong here

mypen = turtle.Pen()#Then, in the form of an assignment, name the brush. The name of the brush will do anything. But the Pen initials after the parentheses must be capitalized.be careful：！！！be careful：！！！

mypen.pensize(20)#Sets the size of the brush, the value in parentheses can be modified, but only in numeric form.
mypen.forward(100)#Sets the number of advances before the brush, and the values in parentheses can be modified, but only in numeric form.
mypen.right(90)#Sets the rotation angle of the brush, and the values in parentheses can be modified, but only in numeric form. Right is the right turn and left is the left turn.

turtle.done()#Used to end the program and run the program, if it is drawing in the turtle library, you must use this code, otherwise the program will be packaged incorrectly.
#
！！！This is the English version of Python！！！
#

#中文
本课将带您了解python，一种简单易懂的编程语言。
python中的turtle库是一个十分有趣的库。所以在本次ON-1中我们将依次的学习一些简单的代码。他们分别是【前进，左转，右转，改变画笔的大小，还有如何创建画笔和导入库，以及运行代码】那就，开始吧
#python 代码示例
import turtle #首先导入turtle库

mypen = turtle.Pen()#然后以赋值的形式，命名画笔。画笔的名称什么都行。但是再括号后面的Pen首字母必须大写。

mypen.pensize(20)#设置画笔的大小，括号内数值可修改，但只能是数字形式。
mypen.forward(100)#设置画笔的前进步数，括号内数值可修改，但只能是数字形式。
mypen.right(90)#设置画笔的旋转角度，括号内数值可修改，但只能是数字形式。right是右转，left是左转。

turtle.done()#用于结束程序和运行程序，在turtle库中如果是画图，必须使用这个代码，不然程序会报错。

#
！！！python 的中文版到此结束！！！
#
