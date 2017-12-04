Basic syntax

Variables




ルビーのプログラムのほとんどは値を返す式。




プログラミングはデータを操作する事が全て。




Class




class test

  def hi

    puts 'hi'

  end

end




object = test.new

object.hi




When you define a method in class which happens for the most case, you can call that method on the instance of that class.




Instance variable




A variable which you can refer to only from an instance. You can maintain an objects state through instance variables.




A variable allows us to give data a name which we can reference somewhere else in our program. 




puts “Today, I wrote code”




text = “Today, I wrote code”




puts text




The above defines a variable called text and sets its value to the string Today, I wrote code. The puts method displays text, the value of the variable. 




text is the name of the variable. 




variable names with multiple words are created by using an underscore between words like awesome_freaking_text.




Benefits of using a variable




-if using the same piece of data across multiple lines of code, we won’t have to copy and paste.




-allows us to deal with data that we don’t know when we are writing the program, such as user-entered data. 




Unlike in math class, in ruby programs, we can change the value of a variable after we set it(called re-assignment).




text = “Today, I wrote code”




text = “Today, I didn’t wrote code”




puts text




Getting user input




Many programs will prompt the user to enter data(information processed or stored by a computer. This information may be in the form of texts, images, audio-clips etc. At its most rudimentary level, computer data is bunch of ones and zeros) and then use the value they enter in the program(programs are collections of instructions for manipulating data).




The gets method




puts “ur name”




name = gets.chomp










when the gets method gets a value and the enter key is pressed, a new line is created because of that and the chomp method cuts that off so that the returned value is in one line.










string interpolation










puts “ur name”




name = gets










greeting = “Hello, #{name}”




puts greeting










multiple variables










puts “ur name”




name = gets.chomp










puts “what u got”




item = gets.chomp










greeting = "hi #{name} gimme that #{item}”




puts greeting










math and numbers










Most computers will need to perform some mathematical operations. You won't nee any complicated calculus but some algebra and simple arithmetics.










number = 10




puts number










numbers do not need yo be wrapped with a double quote and a number without decimals is called an integer.










number = 10.0




puts number










Numbers with decimal points are called floats 










A number can also be represented using a string so there are three ways to represent a number. 










Types










The fact that the number 10 can have three different representation means that different pieces of data can have different types as Ruby will treat each type differently. 










In Ruby, we can ask for the class of value to find out its data type. 










The inspect method tells us what the value of the data is and its data type. The inspect method is useful for debugging.










Mathematical operations










val1 = 10 + 2




puts val1










Stores the value of 10 + 2 into the variable val1 and puts outputs the value.










The plus sign is called an operator.










Methods










Methods allow us to group code up and re-use the same code in multiple places.










It is common as a programmer to want to bundle together different lines of code that are solving a specific problem into a re-usable entity. And this is done by defining a method. 










def double(num)




    return num * 2




end










val = double(10)




puts val










Analysis 










We define a method called double. Defining a method means to name a grouping of code so that it can be triggered easily later. The keyword def indicates that a method is about to be defined. The word that comes after def is the name of the grouping of code aka name of the method we are defining. Every line of code under def until end is bundled together(body of the method).










The method has a parameter(variable) called num.










A method can have many arguments and commas will separate these. 










The return keyword can be used within the body of a method and instruct the program to*










-stop running the function. Lines of code below that line will not execute.




-The return value will be passed to the code that triggered the method.










We trigger, call the method with the code double(10). The num variable becomes the value 10 and gets passed on into the body of the method.










The value 20, rest of the function call, gets stored into val and is outputted. 










puts vs return 










def double(num)




    puts num * 2




end










val = double(10)




puts val










If we use puts instead of return in the method body, we will have a blank value for the variable val and will return a blank line. If you expect to store a result to a variable , we expect it to have a value and not be blank.










One quirk of Ruby is that if a method does not have a return keyword in it, the value produced by the last line of code that was executed will be returned. 










Refactoring 










Your first goal when writing code is to figure out a way for your program to work as you expect. The second goal is to ask yourself if you can make that code better.










Overview










Programs are generally composed of methods, which uses other methods, which in turn uses other methods.










Good programmers will break their programs down into small methods, which solve simple problems. By breaking up large tasks into small concrete until that work together, you don’t need to think about every aspect of a problem at hand, only the small pieces that are broken off. 










If statements










An if statement allows programmers toは execute a code only if a certain property is true. It is common as a programmer to want to take a certain action only if certain conditions are met. 










Checking that a certain condition is true before executing a certain code is also called flow control. There are other ways to deal with flow control in Ruby such as if, unless, case expressions and ternary operator but if is the most important. Other ways are just different ways to write code that does the same thing.










Boolean values










The keywords true and false are special in Ruby and these are the only two possible values of a Boolean. If statements work together with Boolean values.










The double-equal operator == compares its left side with its right side.










Else










Else statements work together with if statements to execute code







Variable 




A variable is the name of an object(data).




A variable name can only be assigned to one object/data so if you use the same name for another variable name, the object/data will be overwritten.




You shall put spaces around operators.




Ruby evaluates the expression the right first when it comes to variables as Ruby needs to know what that object is before assigning it to a variable.




Analogy 




Post it note

引っ越し




Data types 




Simple objects




Data types are types of objects such as numbers and strings which represent data.




Numbers 

Strings

True false nil

Symbol

Array

Hash




Numbers 




1 integer 

-1

1.0 floats




Use floating numbers when doing division.




Strings




A string is a collection of characters such as letter and digits, dots and symbols.




It can be defined by enclosing characters with a single or double quotation.




Hello.upcase




Concatenation 




Used to glue strings together.




"Snow" + "ball" 




String interpolation 




True false nil




True and false is an object as well.




Nil is an object that represents nothingness. This data type is needed since every method returns one single object and sometimes the returned object is nothing.




Symbols 




A symbol is created by adding a colon in front of a word.




Rule of thumb of when to use a string vs a symbols is when you have text in the form of data at hand, use a string. When it's code use symbol. Especially when used as key for hashes.




Symbols aren't really text but unique identifiers like a bar code. Whole strings can change, symbols are static.




Data structures




Array




An array is an object that can store other objects.




A collection or a list of objects.




Array objects always stays in the same order unless you change em.




Use a square bracket and an object separated by commas.




[1, true, "hello", :symbol]




Arrays can also store other arrays.




Retrieving an element from an array




Many things can be done with an array hit the most basic is retrieving an object.




word = ["hello", "hi"]

puts word[0]




We use a variable to assign a name to our array.




Each object in an array is called an array element.




puts stands for output string.




The word index is used to refer to the position of an array element. And that index stars with 0.




Appending an array element to an array




Shovel operator <<




number = [1, 2, 3]

numbers << 8

puts numbers[3]




number = [1, 2, 3]

number[3] = 4

puts number[3]




No spaces inside square brackets and one space after comma.




Nil




number = [1, 2, 3]

puts number[5]




Will return nil as there is nothing. Puts is a method and a return is necessary so nil is what it gets.




Hashes




Hashes are another object which stores other objects.




While an array is like a list, hashes are like dictionaries.




We can look up a value from a hash using a key.




{ "mori" => "jump", "yama", "duck" }




Hash rocket




code = { "mori" => "jump", "yama", "duck" }

puts code["mori"]




{ :mori => "jump"}

{ mori: "jump"}




Object class and methods




Difference between a class and a data type is that a data type is a noun and it is an abstract interface. A class is an implementation of a datatype. A class is a datatype but a datatype is not a class.




Every object has a class and when an object is created, we say an object has been instantiated.




A class has a bunch of characteristic and methods specific to it. When an object is instantiated, the object inherits all of the features of a class.




Methods are an object behavior. We communicate with objects through the method it has. We call methods and an object responds to it.




What an object can do depends on its class, data type.




object.method




Most methods are questions that ask for info about an object or ask it to modify itself.




You can chain methods as one object will be returned when a method is called and we call another method on that returned object.




Arguments




Sometimes an object needs extra info to do what you asked for.




The concept of abstraction 




Programmers are offered a level of abstraction where Ruby is written in C and gets translated to assembly language, then into machine language which the computer can finally understand.




Rails is a domain specific language that is an abstraction of Ruby and these abstractions make it easier to program.




Learning Ruby first makes the transition to Rails easier as Rails is an abstraction of Ruby.







Variable 




A variable is the name of an object(value).




A variable name can only be assigned to one object/value so if you use the same name for another variable name, the object/value will be overwritten.




You shall put spaces around operators.




Ruby evaluates the expression the right first when it comes to variables as Ruby needs to know what that object is before assigning it to a variable.




Variables and assignment




So far, when we puts a number or a string out, we have to type in the same thing twice. Variables allow you to store values to be recalled better. It may make the code longer at first sight, but it is much prettier.




string = "hi"

puts string




We can reassign what a variable holds as it varies, so we call it a variable.




Variables can point to other stuff not just strings.




Variables can't point to other variables but actually points to the value within that variable.




var1 = 8

var2 = var 1




Analogy 




Post it note

引っ越し




Data types 




Simple objects




Data types are types of objects such as numbers and strings which represent data.




Numbers 

Strings

True false nil

Symbol

Array

Hash




Numbers 




1 integer 

-1

1.0 floats




Use floating numbers when doing division.







Numbers




puts simply writes on the screen whatever comes after it. Puts stands for put strings. 




puts 1 + 2




Strings




groups of letters in a program are called strings(beads with letters being strung together). 




puts 'hello'




puts 'Hey,' + ' girl.'




puts 1 + 2

 //3

puts '1' + '2' 

//12

puts '1 + 2' 

//1 + 2

puts 2*5 

//22222

puts 'You\'re swell!'




Strings




A string is a collection of characters such as letter and digits, dots and symbols.




It can be defined by enclosing characters with a single or double quotation.




Hello.upcase




Conversion




Use .to_s to convert an object into a string.




var1 = 2

var2 = '3'

puts var1.to_s + var2

// 23




gets method




gets stands for get string




chomp method




.chomp chomp a off blank spaces and Enter after a gets




puts 'Who are u'

name = gets

puts 'Yo,' + name




Concatenation 




Used to glue strings together.




"Snow" + "ball" 




String interpolation 




True false nil




True and false is an object as well.




Nil is an object that represents nothingness. This data type is needed since every method returns one single object and sometimes the returned object is nothing.




Nil is the same as false. Everything other than nil and false is considered to be true. 




Symbols 




A symbol is created by adding a colon in front of a word.




Rule of thumb of when to use a string vs a symbols is when you have text in he form of data at hand, use a string. When it's code use symbol. Especially when used as key for hashes.




Symbols aren't really text but unique identifiers like a bar code. Whole strings can change, symbols are static.




Data structures




Array




When dealing with an array of items, it is natural to go through each of the items. Programmers use the word iterate which means go through each of the items one by one. As you iterate through a list, you will get access to each item one at a time. 




An array is an object that can store other objects.




A collection or a list of objects.




Array objects always stays in the same order unless you change em.




Use a square bracket and an object separated by commas.




[1, true, "hello", :symbol]




Arrays can also store other arrays.







Arrays




names = ['nishikawa', 'ooshima', 'asakura']




puts names = [0]




counting of the index starts at 0. 




nil is ruby's way of saying nothing, not any other object. 







Retrieving an element from an array




Many things can be done with an array hit the most basic is retrieving an object.




word = ["hello", "hi"]

puts word[0]




We use a variable to assign a name to our array.




Each object in an array is called an array element.




puts stands for output string.




The word index is used to refer to the position of an array element. And that index stars with 0.




Appending an array element to an array




Shovel operator <<




number = [1, 2, 3]

numbers << 8

puts numbers[3]




number = [1, 2, 3]

number[3] = 4

puts number[3]




No spaces inside square brackets and one space after comma.




Array push




Tanki = [ ] 

Tanki.push("Totani")

Tanki.push("Ueda")

Tanki.push("Komizo")




Nil




number = [1, 2, 3]

puts number[5]




Will return nil as there is nothing. Puts is a method and a return is necessary so nil is what it gets.




Hashes




Hashes are another object which stores other objects.




While an array is like a list, hashes are like dictionaries.




We can look up a value from a hash using a key.




{ "mori" => "jump", "yama", "duck" }




Hash rocket




code = { "mori" => "jump", "yama", "duck" }

puts code["mori"]




{ :mori => "jump"}

{ mori: "jump"}




{ "name" => "mo", "age" => 29, "school" => "Johns Hopkins" }




{ :name => "mo", :age => 29, :school => "Johns Hopkins" }




{ name: "mo", age: 29, school: "Johns Hopkins" }




Object class and methods




Difference between a class and a data type is that a data type is a noun and it is an abstract interface. A class is an implementation of a class.




Every object has a class and when an object is created, we day an object has been instantiated.




A class has a bunch of characteristic and methods specific to it. When an object is instantiated, thy object inherits all of the features of a class.




Methods




Methods are an object behavior. We communicate with objects through the method it has. We call methods and an object responds to it.




What an object can do depends on its class, data type.




object.method




Most methods are questions that ask for info about an object or ask it to modify itself.




You can chain methods as a method is called on for one object and a new object is returned. Then, we can call a method on the newly returned object and get another object in return.




predicate methods




methods that end with a question mark will return either true or false. 




5.odd?

true




Everything in programming is about dealing with data and doing interesting things with it. The data part is about data types and data structures whereas, methods deal with the interesting part. 




Variables name objects. methods name behavior of code. You can refer to a code using variables while you can execute a block of code using methods. 




anatomy of a method




name of method

block of code

accepting input(optionally)(argument)

returning output(return value)




Not all methods need arguments and not always do we care about the output.




So far we have been dealing with methods that the object has from the start. But we can also define our own methods. 




def add_two(number)

     number + 2

end




The argument list defines the name of an object(argument) that gets passed into the parameter(argument list). 




The number variable that is encapsulated(method body) is considered as a local variable.




Once defined, we can call a method. This means to execute the code that the method body has, plus if any input given. 




def add_two(number)

     number + 2

end




puts add_two(3)




Ruby know we are calling a method and she looks at the argument it wants to pass on. A number object is created and it is passed onto the method body and assigned to the local variable number deviating from the normal code flow, jumping up.. The code block gets executed and it returns a value of 5 which is then outputted to the screen by the puts method. 




Arguments




Sometimes an object needs extra info to do what you asked for.




Return value




In Ruby, a method returns  exactly one object. The object returned can be nil. We can return a bunch of object using an Array but an Array itself is a single object. 




If we don't do anything else, the return value that gets returned will come from the last method that has been evaluated.




Scope




A scope defines where in a program a variable is accessible.




OOP provides encapsulation for properties and methods and protects data from outside interference, misuse. 




Where you define your variables matters. 




Debug




use .inspect as it return a string that is a representation of an object itself. 




Block




A block is like a method except that it does not have a name and it does not belong to an object. 




Methods can not only accept input in the form of an object as an argument but it can accept a block of code and then execute the block of code.




5.times do

     puts "Hi"

end




Five times do output the message. 




Each




Block arguments such used for each does not use round parentheses but uses pipes for the variables aka argument. 




[1, 2, 3].each do |number|

     put "#{number}"

end




each method




each allows us to do something to each object the array points to. 




bros = ['mo', 'rome']




bros.each do |bro|

     puts 'What up' + bro

end




For each object in bros, point the variable bro to the object, and do everything until you come to the end. 




do and end is used to specify blocks of code.




This is what I want the each method to do(puts what up) for the objects in the array. 




The vertical bar is used to let the each method know which variable to use to feed in the objects of the array. 




each is similar to the for and while loop but it is different in that each is a method but for and while is not. Methods like each that act like loops are called "iterators."







Methods




Methods are things that do stuff. They are the verbs of an object.




Every method is being done by an object even if it doesn't have a dot as the prefix.




== stands for "Are these equal?"










Iterators 




methods on arrays and hashes that take a block of code are also referred to as iterators. 




The iterators iterate over an array, they take each element and do something with it.




Conditionals 




If this is true then do that




Often we want to check a condition and then based on it, do either one thing or another. Or we want to do something only when a condition is true. 




number = 20




if number.between?(1, 10)

     puts "hi"

elsif number.between?(20, 30)

     puts "bye"

else 

     puts "ho"

end




There must be an if statement. There can be more than one elsif statements and there can be one else statement. 




Branching




puts 'Whats your name'

name = gets.chomp

puts 'Hi' + name




if name == 'Asakura'

     puts 'sup'

end




// Whats your name

// Asakura

// Hi Asakura

// sup




IF what comes after the if is true, we run the code. If not, we don`t run the code.




Chris Pine uses an indentation of 2 spaces.




puts 'Who r u'

name = gets.chomp

puts 'Hello,' + name




if name == 'Nishikawa'

     puts 'haha'

else

     puts 'waddup'

end




Branching is like coming to a fork, a split in the code.




You can have branches that have branches. 




Use indentation to make it easier to keep track of the branching. 




Write down the end when you write if so that you don't forget, as well as else. 







 

Looping




Often, you'll want your computer to do the same thing over and over again; looping is what computers are meant to be good at anyways. 




When you tell your computer to repeat something, you also need to tell it when to stop or it will keep on looping forever.







snake_case




When u define or initialize a method, create a file or a variable, they should all be in snake case.




CamelCase




Class name should be in camel case.




API




API can refer to how applications talk to eachother and also a language documentation.




Basic commands




mkdir foldername




touch filename




rm filename or foldername




cd ..




String interpolation




name = "Mo"

Puts "Hello #{name}"




Symbols




Ruby symbols are created by placing a colon before a word.




Symbols are used like a string but symbols aren't intended to printing it out on the screen nor to change it.




Numbers




Numbers have multiple forms as in an integer and as in a float.




nil




nil is a way to express nothingness.

It can also mean completely empty and not any speech type.




Boolean language 




True or false 




Equality comparison 




==




4 == 4

true




Type conversion




12.to_i




Conversion method are a way to convert one basic type to another.




Data structure(grouping of data)




Arrays and hashes




Arrays




An array is used to organize information into an ordered list.




The list can be made up of any data type.




Arrays are denoted with square brackets separated by commas.




[1, 2, 3]




Each element in an array can be accessed through an index.




[1, 2, 3][0]




Hashes 




Hashes are a set of key value pairs.




The key of a hash is usually denoted with a colon.




{:Kawahara=>"Ruby", :Komatsu=>"JS"}




We can retrieve the value by referring the key.




{:Kawahara=>"Ruby", :Komatsu=>"JS"}[:Kawahara]







Strings




Puts "Hello"




Puts "Hello" + "World"




Numbers




Puts 1+1




Variable




name = "Ichiro"




Conversions




var1 = 2

var2 = "3"

var1.to_s + var2




gets




puts means output string whereas gets mean to retrieve strings




The each method




beasts = ["Munger", "Taleb", "Miller"]




beasts.each do |beast|

     puts "All hail " + beast

end




//All hail Munger

//All hail Taleb

//All hail Miller




The word within the vertical lines is the variable that is feeded into the each method for it to iterate within the objects in the array. 




beasts is the array object and the each method is the action that is given to the array object. 




For each object in beasts, assign the variable beast onto it and do the block of code below until there are no more objects left; end.




A hash is a data structure that organizes data in a key-value pair style. 




It is also referred to as a dictionary or an associative array.




tanki_men = ["Komatsu", "Kawahara", "Ikeda", "Atsuta"]




tanki_men.each do | tanki |

    puts tanki

end




-First, we declare a variable called tank_men which is an array of each member.

-We indicate that we want to iterate through the items in the array by using tanks_men.each do | tanki |

-What goes in the pipe is the variable to represent each item. 

-All code within tank_men.each do | tanki | and end will get executed one time for each item in the array.

-The tank variable contains the specific item in the array that is being looped over. 

-When the code block is triggered, tanki will have the value “Komatsu” and will be outputted to the screen, and so on.




Epicodus







Ruby has two main concepts to know about



1.things(objects)
2.action you tell the things to do(method)




The object is on the left and the method is on the right. Another object is returned after the method is used.




e.g.




Numbers




5.next




//6




5 is the object and .next is the method which tells what action to take.




You can chain methods together:




5.7.round.next




//7




5.7 is rounded up to 6 and the next method turns it into 7




Strings




"Hello".length




//5




We use strings when we have texts we want to work with. Texts can be letters, numbers and symbols.




Class




There are different types of objects aka class.




2.3 has a class float.

2 is of the class fixnum.

strings are of the class string.




Instance




Every object is an instance of a class.




2.3 is an instance of a float class.

2 is an instance of a fixnum.

strings are of the instance of class string.




If there was a person class, there could be instances called Nishikawa, Asakura, Ueda.




You can always see what class an object is using the class method.




Arguments




"hi".concat"guy"




//higuy




string concatenation 




"zig" + "zag"




"ohmy".concat("gosh".upcase())




//ohmyGOSH




Arrays




Sometimes we want to create a collection of objects.




[2,4,6,8]




range




(1...10)




Variable




Variables store objects.




name = "itoh" 




In the above context, name is the variable and the variable stores an object.




Variables are lower cases since classes are upper cases. 




Use an underscore when separating words.







#{} string interpolation can be done only within double quotation.




gets is a Ruby  takes the most recent user input and chomp removes anything extra like spaces.




Everything is an object including strings and integers arrays and everything.




https://rubymonk.com/learning/books/1-ruby-primer/chapters/6-objects/lessons/35-introduction-to-objects




To make things happen in ruby, one puts oneself into the shoes of an object and talks to other objects to make them do stuff.




Talking to objects




One object interacts with another object using so called methods, one object calls or invokes a method of another object.




2.even? 




invoking a method on an object inevitably generates a response which is also an object.




When talking to an object through a method, you can provide additional info through what is called an argument.




The word argument makes sense as a method is the communication path between objects.




['rock','paper','scissors'].index('paper')




index is the method and paper is the argument. You can pass in more arguments by using commas.




234.class 




.class finds out what class the object is. A string comes from a class string.




http://www.darrencoxall.com/ruby/everything-is-an-object/







Computers are way dumber than we are so we have to give them consume directions and that is the hard part.




There is no implied communication towards the computer and giving instructions is so hard that robots aren't making sandwiches for us yet.




Japanese people are not good at programming because communication is implied a lot and not explicit as other countries.




Programming is all about telling a computer how to do something.




It is important to break down a problem into pieces from a point of what a computer can do.




To tell your computer language how to do something, you have to use a programming language.




A program is not like a bridge which its a one time build but something to be grown. Thus, it is important to use DRY code so that changes later will save you a lot of time.




Always keep in mind that a program will change and you want to make that change easy so that time can be saved.




puts 1-2

puts 'I like ' + 'programming.'

puts 'hello' * 2 

puts 'you\'re good'




\ is used to escape the apostrophe and the backslash itself.




Variables and assignment 




Instead of having to type the same thing over again which goes against DRY, we can store a value to a variable and use it over again.




This process is called assignment and we give a variable a name.




name = 'mo'

puts 'my name is ' + name 




name = 'rome'

puts 'my name is ' + name + '.'




gets method




the get method retrieves only strings that is inputted from the user.




All strings are instances of the string class. 




double quotes allow escape sequence but singe quotes do not. What goes inside the #{} isn't just variables but other valid code can be evaluated and inserted into that location.




A single quotation does not support string interpolation.




'Ruby' + 'Monk' 




each is used to loop through an array or hash. 




symbols are sort of a name not a string.




symbols are usually used for hash names or to refer a method name. Symbols are better as the key in a hash because it is immutable, takes up less memory thus, is faster.










Ruby has two main concepts to know about



1.things(objects)
2.action you tell the things to do(method)




The object is on the left and the method is on the right. Another object is returned after the method is used.




e.g.




Numbers




5.next




//6




5 is the object and .next is the method which tells what action to take.




You can chain methods together:




5.7.round.next




//7




5.7 is rounded up to 6 and the next method turns it into 7




Strings




"Hello".length




//5




We use strings when we have texts we want to work with. Texts can be letters, numbers and symbols.




Class




There are different types of objects aka class.




2.3 has a class float.

2 is of the class fixnum.

strings are of the class string.




Instance




Every object is an instance of a class.




2.3 is an instance of a float class.

2 is an instance of a fixnum.

strings are of the instance of class string.




If there was a person class, there could be instances called Nishikawa, Asakura, Ueda.




You can always see what class an object is using the class method.




Arguments




"hi".concat"guy"




//higuy




string concatenation 




"zig" + "zag"




"ohmy".concat("gosh".upcase())




//ohmyGOSH




Arrays




Sometimes we want to create a collection of objects.




[2,4,6,8]




range




(1...10)




Variable




Variables store objects.




name = "itoh" 




In the above context, name is the variable and the variable stores an object.




Variables are lower cases since classes are upper cases. 




Use an underscore when separating words.










Computers are way dumber than we are so we have to give them consume directions and that is the hard part.




There is no implied communication towards the computer and giving instructions is so hard that robots aren't making sandwiches for us yet.




Japanese people are not good at programming because communication is implied a lot and not explicit as other countries.




Programming is all about telling a computer how to do something.




It is important to break down a problem into pieces from a point of what a computer can do.




To tell your computer language how to do something, you have to use a programming language.




A program is not like a bridge which its a one time build but something to be grown. Thus, it is important to use DRY code so that changes later will save you a lot of time.




Always keep in mind that a program will change and you want to make that change easy so that time can be saved.




puts 1-2

puts 'I like ' + 'programming.'

puts 'hello' * 2 

puts 'you\'re good'




\ is used to escape the apostrophe and the backslash itself.




Variables and assignment 




Instead of having to type the same thing over again which goes against DRY, we can store a value to a variable and use it over again.




This process is called assignment and we give a variable a name.




name = 'mo'

puts 'my name is ' + name 




name = 'rome'

puts 'my name is ' + name + '.'




gets method




the get method retrieves only strings that is inputted from the user.




All strings are instances of the string class. 




double quotes allow escape sequence but singe quotes do not. What goes inside the #{} isn't just variables but other valid code can be evaluated and inserted into that location.




A single quotation does not support string interpolation.




'Ruby' + 'Monk' 




each is used to loop through an array or hash. 




symbols are sort of a name not a string.




symbols are usually used for hash names or to refer a method name. Symbols are better as the key in a hash because it is immutable, takes up less memory thus, is faster.




Round 2




Separate contents so that learners can learn only one concept at a time.




Basic contents can be taught individually from each other even if the concepts are basic concepts and complicated concepts that are related to each other.




There are many ways to do one thing but it is important to teach only one thing as it leads to less confusion and programmers become more creative to solve a problem using primitive problem solving ways.




There aren`t robots making sandwiches because describing how to make a sandwich to a computer is hard. Tasks that are easy to describe but hard to do for slow creatures like human can be sufficient for a computer to do.




Programming is telling your computer how to do something.




Large tasks must be broken down into smaller tasks.




You need to know what the computer can do to figure out how to break down a problem into smaller tasks which the computer can accomplish. 




So you will learn what a computer can do, basic stuffs first, then create a task that you can break it down using those basic tasks. 




To tell your computer how to do something, you must use a programming language. A programming language is similar to human language as it is made up of basic elements and we combine them to create meaning. 




Ruby program tends to be short comparing to other programming languages. 




A program is always growing and changing as they are refactored and rewritten. Because of this, code has to be written with change in mind.




The first and most basic rule for good programming is to not repeat code(DRY). Make the program flexible so that when that day of change comes, it will be easy on you.




Numbers




puts simply writes on the screen whatever comes after it. Puts stands for put strings. 




puts 1 + 2




Strings




groups of letters in a program are called strings(beads with letters being strung together). 




puts 'hello'




puts 'Hey,' + ' girl.'




puts 1 + 2

 //3

puts '1' + '2' 

//12

puts '1 + 2' 

//1 + 2

puts 2*5 

//22222

puts 'You\'re swell!'




Variables and assignment




So far, when we puts a number or a string out, we have to type in the same thing twice. Variables allow you to store values to be recalled better. It may make the code longer at first sight, but it is much prettier.




string = "hi"

puts string




We can reassign what a variable holds as it varies, so we call it a variable.




Variables can point to other stuff not just strings.




Variables can't point to other variables but actually points to the value within that variable.




var1 = 8

var2 = var 1




Conversion




Use .to_s to convert an object into a string.




var1 = 2

var2 = '3'

puts var1.to_s + var2

// 25




gets method




gets stands for get string




chomp method




.chomp chomp a off blank spaces and Enter after a gets




puts 'Who are u'

name = gets

puts 'Yo,' + name




Methods




Methods are things that do stuff. They are the verbs of an object.




Every method is being done by an object even if it doesn't have a dot as the prefix.




== stands for "Are these equal?"




Branching




puts 'Whats your name'

name = gets.chomp

puts 'Hi' + name




if name == 'Asakura'

     puts 'sup'

end




// Whats your name

// Asakura

// Hi Asakura

// sup




IF what comes after the if is true, we run the code. If not, we don`t run the code.




Chris Pine uses an indentation of 2 spaces.




puts 'Who r u'

name = gets.chomp

puts 'Hello,' + name




if name == 'Nishikawa'

     puts 'haha'

else

     puts 'waddup'

end




Branching is like coming to a fork, a split in the code.




You can have branches that have branches. 




Use indentation to make it easier to keep track of the branching. 




Write down the end when you write if so that you don't forget, as well as else. 




Looping




Often, you'll want your computer to do the same thing over and over again; looping is what computers are meant to be good at anyways. 




When you tell your computer to repeat something, you also need to tell it when to stop or it will keep on looping forever.







Arrays




names = ['nishikawa', 'ooshima', 'asakura']




puts names = [0]




counting of the index starts at 0. 




nil is ruby's way of saying nothing, not any other object. 




each method




each allows us to do something to each object the array points to. 




bros = ['mo', 'rome']




bros.each do |bro|

     puts 'What up' + bro

end




For each object in bros, point the variable bro to the object, and do everything until you come to the end. 




do and end is used to specify blocks of code.




This is what I want the each method to do(puts what up) for the objects in the array. 




The vertical bar is used to let the each method know which variable to use to feed in the objects of the array. 




each is similar to the for and while loop but it is different in that each is a method but for and while is not. Methods like each that act like loops are called "iterators."




Objects, classes, methods




Pretty much everything in Ruby is an object and pretty much everything else is a method. 




Every object has a class, and being part of that class gives that object lost of methods. 




The number 12 is more than just a number but an object which allows you to do things like adding or asking for its class etc.




You can look up an object’s method by typing out 1.methods. Objects that tells you something about the object itself is called a reflection method.




A method is just a function or a black box. It sucks in whats on the right and spits out a return. Every method returns something.




Methods can take inputs too which are included in parentheses to the right of a method name. Parenthesis can be omitted in Ruby as it looks better without it. 




Method chaining is when you stick bunch of methods onto each other. It evaluates whats on the left and pass whatever it returns to the method on the right and it keeps going on. This is considered great since you can write multiple expressions on one line instead of several.




Classes makes a life of a programmer easier because it enables organization of code.




With classes, you won't have 100 of different methods and variables. You can recycle methods and update data at one place at a time.




When you find that you want the same method to run on different object, you should start thinking about using a class.




OOP allows data that is carried around by objects, data plus methods equals an object.




Objects are data structure that consists of methods and data.




Objects don't have methods internally but classes do.




The new method is used to instantiate an object from a class. The new method is a class method which you can call on the class but not on the specific instance of that class. 




A class instantiates an object. 




文字列 




文字列とは、ダブルクォテーションマークに囲まれた数字や文字、記号の集まりのことを言います。




"削除してよろしいですか？"　




文字列と言うのは、ウエブサイトがウエブサイトを使う人とコミュニケーションを取りたい時に使われる事が多いです。




フェイスブックにログインしようとして、パスワードを打ち間違えたら、「入力されたパスワードが正しくありません」と教えてくれるように。




さて、あなたが入力したこの文字列を、パソコンの画面に表示させたいとします。




その時に使うのが、putsと言う単語を使います。




putsと言うのは、「出す」と言う事を意味するputと言う英単語と、文字列を意味するstringと言う英単語のsだけを取って、組み合わせた単語となります。




と言う事で、putsは文字列を画面に出すため、表示させるために使います。




puts "削除してよろしいですか？"




と入力しまして、irbを使っている方はお手元のキーボードのenterボタン、paiza.ioを使っている方は左下の実行ボタンをenterボタンを押しますと、"削除してよろしいですか？"と言う文字列が画面に表示されるかと思います。







データ型




変数をたくさん作らずに済む方法。




データ型とは、「データの種類を表している」と思って下さい。データの種類には、数字があったり、文字があったり。例えば、人の名前と言うデータを表すためには、文字を使うように。電話番号と言うデータを表すのに、数字を使うように。




人には文字と数字の違いが分かると思いますが、パソコンには文字と数字の違いは分かりません。ですので、データ型を使うことにより、データの種類が違うよとパソコンに教えてあげることが出来ると言うわけです。




例えば、スマホで誰かにメッセージを送るとします。そのメッセージには、「今度行くゴーカートの参加費は六千円だから」と書いてあるとします。人同士であれば、六千円と言うのが、お金を表していると言うことが分かると思いますが、パソコンには分かりません。







数字 




数字とは、皆様がご想像する数字です。




1、-6、0.4など。




数字を使って、四則演算が出来ます。




puts 1 + 2

puts -6 - 2

puts 2.5 * 4

puts 10 / 2




数字に関しては、こんなもんで十分です。四則演算はあまり使われる事がないので、ここはザッと




result = 5 + 3




+ method of the Fixnum instance named 5 is called. The Fixnum instance named 3 is passed to the parameter of the + method. The result of the call us another Fixnum instance and is assigned to an object called result which also becomes a fixnum instance.




http://www.rubyfleebie.com/oh-ruby-who-are-you-trying-to-fool/




数字はfixnumと言うクラスのインスタンス化されたオブジェクトである。




1.class

=>Fixnum




'hello'.class

=>String




'hello' is the receiver . means message




[1,2,3,4,].class

=>Array




{a: 1, b: 2}.class

=>Hash




変数 




変数とはデータの名前です。

変数とはただの名前です。




例えば、ブログには主にどんなデータがあるでしょうか？




投稿した記事なんかは主なデータの一つだと思いますが、記事の事をコードの上で何と呼ぶか考える時に、例えばpostと呼ぶ事が出来ます。




post = "今日も、無駄に1日を過ごしました"




= を使う事により、データに対して名前、レーベルを付ける事が出来ます。




何かを保存し、後で使うため




変数と呼ばれるのは、変数のデータが変わるものであるから。




@lesson = Lesson.new(lesson_params)




新しくレッスンを作るさい、中身は基本的に変わる。




we need to use words to communicate efficiently. People would not have developed this much without words. We need words to refer to something, like someones name. We are using a variable to make things easier to understand for a programmer. 




anything which is interacting with the variable is essentially interacting with the value within.




the variable does not equal to the value but it refers to the value stored in the memory. Again, it does not contain data but it contains the address of the data. Distinguish between containing data and referring to it.




http://ruby.bastardsbook.com/chapters/variables/




シンボル 




シンボル（ルビーの基礎編では必要ない説）




シンボルとは、文字列に似た謎の記号です。文脈がないと説明がしずらく、皆様の理解に到りにくいと思います。シンボルを使う時は、何かを識別するために使います。




def course_params

params.require(:course).permit(:title)

end




・識別するため

・変わらない

・ハッシュのキーとして使う。




:titleはコースのタイトルで変わらない。キーの値は変わる。




:somethingと書く時は何かを参照している、引き合いに出している事が分かる。




before_action :find_course, only: [:show, :edit, :update, :destroy]




シンボルはストリングスを使うよりも効率が良いため、識別記号として使われている。上記がfind courseと言うメソッドを参照している識別記号であるように、showがコントローラーアクションを参照している識別記号であるように。




データ構造




データの整理整頓。




データ構造とは、データを収納する箱。どの箱を使うかは状況に応じて変わってくる。ルビーの場合は配列かハッシュになり、配列よりもハッシュを使う場面が多いので、ハッシュを重点的に理解すべし。




箱の中の物を操作したり、クエリーする必要がある時が来まして、箱の中のデータをより整理整頓された状態にすると言う役割もある。




https://www.quora.com/What-are-data-structures-and-why-do-we-use-them




配列 




配列とは、データを格納する箱のような物。




before actionに関しては、フィルターと呼ばれており、コントローラーのアクションの前に実行されるメソッドである。




before_action :find_course, only: [:show, :edit, :update, :destroy]




似ているデータを格納する。




大体の配列のデータに対しては、ループする事になる。




http://www.cs.utah.edu/~germain/PPS/Topics/arrays.html




おそらく、active recordによるデータベースへのクエリーは配列で帰ってくる。その配列に対して、eachで必要な値を取り出す。




https://teamtreehouse.com/community/when-do-you-use-an-array-versus-a-hash-in-ruby




You will later use hashes a lot in Rails (arrays not that much), 




eachは配列に使う、eachが存在すると言うことは配列が存在すると言うこと。eachを説明するためには、配列を説明しなければならないので軽く。







ハッシュ 




ハッシュは配列と同じく、データを保管するために使います。




ハッシュは値に対してキーを指定する事により、そのキーを参照する事により値にアクセス出来る。




ハッシュにアクセスするためには、角括弧を使う。




メソッドの引数として、ハッシュを使う事がある。




http://culttt.com/2015/04/08/working-with-hashes-in-ruby/




h = {:name => 'Charles', "name" => 'Something else'}




h

[:name] #=> 'Charles'




h

["name"] #=> 'Something else'

このキーに関連付いているバリューを取ってきて。




paramsが上記で言う変数の部分になる。




{"utf8"=>"✔", "authenticity_token"=>"UDbJdVIJjK+qim3m3N9qtZZKgSI0053S7N8OkoCmDjA=", "article"=>{"title"=>"Fourth Sample", "body"=>"This is my fourth sample article."}, "commit"=>"Create", "action"=>"create", "controller"=>"articles"}




上記がparamsの中身。




params[:id]




controller has the method params which returns an object as of rails 5 of the request parameter. 

 

メソッド 







オブジェクトの挙動を呼び起こすためには、オブジェクトに対してメッセージを送る必要がある。それがメソッドによって行われる。メソッドを呼ぶとうのは、オブジェクトに対してメッセージを送る事と同じ意味である。




https://bparanj.gitbooks.io/ruby-basics/content/what_is_an_object.html




most methods are invoked with a dot operator. Those that aren't are common enough you will recognize them like puts.




ビルトインのメソッドと自分で定義するメソッド




メソッドとは、コードをひとまとめにし、他の場所で再利用するために使います。




何かしろの問題を解決するためのコードをひとまとめにし、そのコードを再利用したい場面が出てきます。その時にメソッドを定義する事で、他の場所ではそのメソッドを呼び出すだけで、使えるようになると言うもの。




defは定義を意味するdefineの略であり、次に来るのがコードのひとまとめの名前です。defからendまでがコードのひとまとまりです。ですので、defとendの間に書かれるコードは複数の行があっても大丈夫です。







メソッドによっては、引数を必要とする場合がございます。




メソッドと引数と言うのはポケモンに例えると分かりやすくなると私は思ってまして、私の相棒であるケンタロスを使わせてもらいます。例えば、草むらを歩いていて目の前に２体のコラッタが戦闘モードで出現したとします。私はケンタロスを繰り出すわけですが、一発目からケンタロスにはかいこうせんを使わせてコラッタ達を蹴散らそうと思うわけです。そんでケンタロスに命令するわけです。「ケンタロス、はかいこうせん！」。まず、これがメソッドです。はかいこうせんが実際にどういう仕組みなのかは分かりませんが、何かしらの手順があるわけです。




1.　体内のエネルギーと溜め込んで

2.　光線状に吐き出す




的な。この一連の流れをひとまとめにしたのがはかいこうせんという技であるわけです。別に、ケンタロスに向かって「ケンタロス！体内のエネルギーを貯めて、光線状に吐き出せ」と言っても良いのでしょうが、長いですよね。技によっちゃさらに複雑で長くなったりして。長い手順をひとまとめにしてはかいこうせんと呼んでいるわけです。




メソッドも同じです。いくつかある手順を、コードをひとまとめにして、再利用しやすくする事、呼び出しやすくする事を目的としているわけです。




最初から備え付けられているメソッド、そのポケモンが覚えられる技があるのと同時に




ポケモンに覚えさせるオリジナル技とかもあるわけです。それは、プログラミングで言うあなたが定義するメソッドです。




次に引数とは何か？




さてケンタロスとコラッタ２体の戦闘シーンに戻りますが、ケンタロスにはかいこうせんを指令したところで一つ問題があります。ケンタロスからしたら、誰に？どこにはかいこうせんをすれば良いか分からないのです。トレーナーからしたら、「コラッタ２体にですやん笑」となるのかもしれませんが、ケンタロスからしたらそれは分からない。コラッタ１体を粉砕するのか、それとも威嚇行為として、はかいこうせんを良い具合に外すのかなどなど。だからケンタロスのはかいこうせんと言うメソッドに、引数と言う追加情報を与えてあげる必要があるのです。




「左のコラッタに向かってはかいこうせん！」という感じで。




もちろん、ポケモンの技によっては、引数を与えなくて良い技もありますよね。例えば、プリンのうたをうたうとかはその場で歌い始めるだけですし、マタドガスのだいばくはつもその場でじばくするわけで、特に追加情報は必要ないわけです。



> 5.3.round()
=> 5




The thing that is displayed after the method is the result of the action taken by that object. We call it the return value, and it is also an object. And because it is another object, we can chain methods together.




メソッド定義と呼び出し、コードが走ると言う流れについて




メソッドを最初に勉強していた時に、定義するのと呼び出すのは違うと言うことが全く理解できませんでした。メソッドと言うのはまずどこかしらで定義して、それを呼び出してメソッドの中身のコードを使うことが出来る、何回も同じコードを書くのではなくて、一箇所で定義して使い回すと言うのがオブジェクト志向に置ける理想に沿った形となるわけです。




例えるならば、建物の屋上に潜伏するスナイパー。引き金に指を掛けて、いつでも引き金を引く事が出来る準備万端な状態が「メソッドの定義」、上から指示が出た瞬間のことを「メソッドを呼び出す」と考えて、銃弾が放たれた事をコードが走るとイメージしてみれば少し分かりやすくなるのではないでしょうか。













if 




https://launchschool.com/books/ruby/read/flow_control#conditionals




computer program is like a journey for your data.




https://www.thefirehoseproject.com/intro/24




The ability to perform a task only if a certain criteria is met is a cornerstone of programming.




flow control-checking that a certain condition is true before executing certain code




if is the most important and other ways are just different ways to write code.




もしウエブサイトの管理人がウエブサイトにログインしていたらこの画面を表示する。管理人以外の一般ユーザがログインしていたらこの画面を表示する。




if文はシンプルにこれです。状況によって、どのコードを使うかを判断する、ただそれだけです。




each 




collection




iterator




methods that naturally loop over a given set of data and allow you to operate on each element in the collection.




When you are working with an array or hash , you would often want to perform operation on each item.




It assigns a variable to each element in the array. 






1.MVC　ソフトウエアはデータを操作するのが全て。全体の流れ、データオブジェクトの流れ　https://selftaughtcoders.com/from-idea-to-launch/lesson-9/how-objects-flow-through-web-applications/
2.build an app




https://first20hours.com/programming/










oop

mvc

function

object







http://calnewport.com/blog/2008/11/25/case-study-how-i-got-the-highest-grade-in-my-discrete-math-class/







CRUD

authentication

multiple models







https://github.com/plataformatec/devise/wiki/How-to-Setup-Multiple-Devise-User-Models




facebook login in vs sign in

admin sign in needs to log in as regular user for some reason

css next page




railsではputsをあまり使わない事の説明。




cross model visits







a = b * 2;




The characters a and b are called variables which are like simple boxes you can store stuff in. In a program, a variable holds values.




Comments

One important lesson about writing code is that code is not just for the computer as it is also about the developer.










Your computer only cares about machine code which is a series of 0s and 1s that comes from compilation. The choices about what you write your code matters to your team members and to your future self.










Comments are bits of text inserted into your code to explain things to human as the interpreter and compiler will ignore these comments.










//










/**/










Variables










Most useful programs need to track changes to your program over time, which undergo different operations.










We use variables as the value in this controller varies over time as needed.










JS uses dynamic typing meaning variables can hold values of any type without any type enforcement.










var amount = 99.99;










amount = amount * 2;










console.log( amount );










amount = “$" + String( amount );










console.log ( amount );










The variable amount holds a running value which changes over the course of the program which illustrates the primary purpose of a variable; managing program state.










Constants










Another common usage of variables is setting a value which is not intended to change throughout the program.










Constants are often declared at the top of a text file for convince purposes.










const TAX_RATE = 0.08;










var amount = 99.9;










amount = amount * 2;










amount = amount + (amount * TAX_RATE)










console.log( amount );










Constants prevent accidentally changing a value somewhere else after the initial setting.
















Blocks










We call grouping a series of statements together a block. In JS, a block is defined by wrapping one or more statements inside curly-brace pair.










Conditionals










If statements which you are essentially saying if this condition is true, do the following.










Blocks are usually attached to control statements like ifs and loops










var amount = 99.9;










if (amount > 10) {




amount = amount * 2;




console.log( amount );




}










var bank_balance = 302.13;




var amount = 99.99;










if (amount < bank_balance) {




console.log(“I want this shit”);




}







http://searchsoftwarequality.techtarget.com/definition/program




https://github.com/getify/You-Dont-Know-JS/blob/master/up%20%26%20going/ch1.md







The concept of abstraction 




Programmers are offered a level of abstraction where Ruby is written in C and gets translated to assembly language, then into machine language which the computer can finally understand.




Rails is a domain specific language that is an abstraction of Ruby and these abstractions make it easier to program.




Learning Ruby first makes the transition to Rails easier as Rails is an abstraction of Ruby.




snake_case




When u define or initialize a method, create a file or a variable, they should all be in snake case.




CamelCase




Class name should be in camel case.




API




API can refer to how applications talk to eachother and also a language documentation.




Basic commands




mkdir foldername




touch filename




rm filename or foldername




cd ..




String interpolation




name = "Mo"

Puts "Hello #{name}"




Symbols




Ruby symbols are created by placing a colon before a word.




Symbols are used like a string but symbols aren't intended to printing it out on the screen nor to change it.




Numbers




Numbers have multiple forms as in an integer and as in a float.




nil




nil is a way to express nothingness.

It can also mean completely empty and not any speech type.




Boolean language 




True or false 




Equality comparison 




==




4 == 4

true




Type conversion




12.to_i




Conversion method are a way to convert one basic type to another.




Data structure(grouping of data)




Arrays and hashes




Arrays




An array is used to organize information into an ordered list.




The list can be made up of any data type.




Arrays are denoted with square brackets separated by commas.




[1, 2, 3]




Each element in an array can be accessed through an index.




[1, 2, 3][0]




Hashes 




Hashes are a set of key value pairs.




The key of a hash is usually denoted with a colon.




{:Kawahara=>"Ruby", :Komatsu=>"JS"}




We can retrieve the value by referring the key.




{:Kawahara=>"Ruby", :Komatsu=>"JS"}[:Kawahara]







Strings




Puts "Hello"




Puts "Hello" + "World"




Numbers




Puts 1+1




Variable




name = "Ichiro"




Conversions




var1 = 2

var2 = "3"

var1.to_s + var2




gets




puts means output string whereas gets mean to retrieve strings




The each method




beasts = ["Munger", "Taleb", "Miller"]




beasts.each do |beast|

     puts "All hail " + beast

end




//All hail Munger

//All hail Taleb

//All hail Miller




The word within the vertical lines is the variable that is feeded into the each method for it to iterate within the objects in the array. 




beasts is the array object and the each method is the action that is given to the array object. 




For each object in beasts, assign the variable beast onto it and do the block of code below until there are no more objects left; end.




A hash is a data structure that organizes data in a key-value pair style. 




It is also referred to as a dictionary or an associative array.













Ruby has two main concepts to know about



1.things(objects)
2.action you tell the things to do(method)




The object is on the left and the method is on the right. Another object is returned after the method is used.




e.g.




Numbers




5.next




//6




5 is the object and .next is the method which tells what action to take.




You can chain methods together:




5.7.round.next




//7




5.7 is rounded up to 6 and the next method turns it into 7




Strings




"Hello".length




//5




We use strings when we have texts we want to work with. Texts can be letters, numbers and symbols.




Class




There are different types of objects aka class.




2.3 has a class float.

2 is of the class fixnum.

strings are of the class string.




Instance




Every object is an instance of a class.




2.3 is an instance of a float class.

2 is an instance of a fixnum.

strings are of the instance of class string.




If there was a person class, there could be instances called Nishikawa, Asakura, Ueda.




You can always see what class an object is using the class method.




Arguments




"hi".concat"guy"




//higuy




string concatenation 




"zig" + "zag"




"ohmy".concat("gosh".upcase())




//ohmyGOSH




Arrays




Sometimes we want to create a collection of objects.




[2,4,6,8]




range




(1...10)




Variable




Variables store objects.




name = "itoh" 




In the above context, name is the variable and the variable stores an object.




Variables are lower cases since classes are upper cases. 




Use an underscore when separating words.







#{} string interpolation can be done only within double quotation.




gets is a Ruby  takes the most recent user input and chomp removes anything extra like spaces.




Everything is an object including strings and integers arrays and everything.




https://rubymonk.com/learning/books/1-ruby-primer/chapters/6-objects/lessons/35-introduction-to-objects




To make things happen in ruby, one puts oneself into the shoes of an object and talks to other objects to make them do stuff.




Talking to objects




One object interacts with another object using so called methods, one object calls or invokes a method of another object.




2.even? 




invoking a method on an object inevitably generates a response which is also an object.




When talking to an object through a method, you can provide additional info through what is called an argument.




The word argument makes sense as a method is the communication path between objects.




['rock','paper','scissors'].index('paper')




index is the method and paper is the argument. You can pass in more arguments by using commas.




234.class 




.class finds out what class the object is. A string comes from a class string.




http://www.darrencoxall.com/ruby/everything-is-an-object/







Computers are way dumber than we are so we have to give them consume directions and that is the hard part.




There is no implied communication towards the computer and giving instructions is so hard that robots aren't making sandwiches for us yet.




Japanese people are not good at programming because communication is implied a lot and not explicit as other countries.




Programming is all about telling a computer how to do something.




It is important to break down a problem into pieces from a point of what a computer can do.




To tell your computer language how to do something, you have to use a programming language.




A program is not like a bridge which its a one time build but something to be grown. Thus, it is important to use DRY code so that changes later will save you a lot of time.




Always keep in mind that a program will change and you want to make that change easy so that time can be saved.




puts 1-2

puts 'I like ' + 'programming.'

puts 'hello' * 2 

puts 'you\'re good'




\ is used to escape the apostrophe and the backslash itself.




Variables and assignment 




Instead of having to type the same thing over again which goes against DRY, we can store a value to a variable and use it over again.




This process is called assignment and we give a variable a name.




name = 'mo'

puts 'my name is ' + name 




name = 'rome'

puts 'my name is ' + name + '.'




gets method




the get method retrieves only strings that is inputted from the user.




All strings are instances of the string class. 




double quotes allow escape sequence but singe quotes do not. What goes inside the #{} isn't just variables but other valid code can be evaluated and inserted into that location.




A single quotation does not support string interpolation.




'Ruby' + 'Monk' 




each is used to loop through an array or hash. 




symbols are sort of a name not a string.




symbols are usually used for hash names or to refer a method name. Symbols are better as the key in a hash because it is immutable, takes up less memory thus, is faster.




Round 2




Separate contents so that learners can learn only one concept at a time.




Basic contents can be taught individually from each other even if the concepts are basic concepts and complicated concepts that are related to each other.




There are many ways to do one thing but it is important to teach only one thing as it leads to less confusion and programmers become more creative to solve a problem using primitive problem solving ways.




There aren`t robots making sandwiches because describing how to make a sandwich to a computer is hard. Tasks that are easy to describe but hard to do for slow creatures like human can be sufficient for a computer to do.




Programming is telling your computer how to do something.




Large tasks must be broken down into smaller tasks.




You need to know what the computer can do to figure out how to break down a problem into smaller tasks which the computer can accomplish. 




So you will learn what a computer can do, basic stuffs first, then create a task that you can break it down using those basic tasks. 




To tell your computer how to do something, you must use a programming language. A programming language is similar to human language as it is made up of basic elements and we combine them to create meaning. 




Ruby program tends to be short comparing to other programming languages. 




A program is always growing and changing as they are refactored and rewritten. Because of this, code has to be written with change in mind.




The first and most basic rule for good programming is to not repeat code(DRY). Make the program flexible so that when that day of change comes, it will be easy on you.




Numbers




puts simply writes on the screen whatever comes after it. Puts stands for put strings. 




puts 1 + 2




Strings




groups of letters in a program are called strings(beads with letters being strung together). 




puts 'hello'




puts 'Hey,' + ' girl.'




puts 1 + 2

 //3

puts '1' + '2' 

//12

puts '1 + 2' 

//1 + 2

puts 2*5 

//22222

puts 'You\'re swell!'




Variables and assignment




So far, when we puts a number or a string out, we have to type in the same thing twice. Variables allow you to store values to be recalled better. It may make the code longer at first sight, but it is much prettier.




string = "hi"

puts string




We can reassign what a variable holds as it varies, so we call it a variable.




Variables can point to other stuff not just strings.




Variables can't point to other variables but actually points to the value within that variable.




var1 = 8

var2 = var 1




Conversion




Use .to_s to convert an object into a string.




var1 = 2

var2 = '3'

puts var1.to_s + var2

// 25




gets method




gets stands for get string




chomp method




.chomp chomp a off blank spaces and Enter after a gets




puts 'Who are u'

name = gets

puts 'Yo,' + name




Methods




Methods are things that do stuff. They are the verbs of an object.




Every method is being done by an object even if it doesn't have a dot as the prefix.




== stands for "Are these equal?"




Branching




puts 'Whats your name'

name = gets.chomp

puts 'Hi' + name




if name == 'Asakura'

     puts 'sup'

end




// Whats your name

// Asakura

// Hi Asakura

// sup




IF what comes after the if is true, we run the code. If not, we don`t run the code.




Chris Pine uses an indentation of 2 spaces.




puts 'Who r u'

name = gets.chomp

puts 'Hello,' + name




if name == 'Nishikawa'

     puts 'haha'

else

     puts 'waddup'

end




Branching is like coming to a fork, a split in the code.




You can have branches that have branches. 




Use indentation to make it easier to keep track of the branching. 




Write down the end when you write if so that you don't forget, as well as else. 




Looping




Often, you'll want your computer to do the same thing over and over again; looping is what computers are meant to be good at anyways. 




When you tell your computer to repeat something, you also need to tell it when to stop or it will keep on looping forever.







Arrays




names = ['nishikawa', 'ooshima', 'asakura']




puts names = [0]




counting of the index starts at 0. 




nil is ruby's way of saying nothing, not any other object. 




each method




each allows us to do something to each object the array points to. 




bros = ['mo', 'rome']




bros.each do |bro|

     puts 'What up' + bro

end




For each object in bros, point the variable bro to the object, and do everything until you come to the end. 




do and end is used to specify blocks of code.




This is what I want the each method to do(puts what up) for the objects in the array. 




The vertical bar is used to let the each method know which variable to use to feed in the objects of the array. 




each is similar to the for and while loop but it is different in that each is a method but for and while is not. Methods like each that act like loops are called "iterators."





Conflicting modification on 2017年10月29日 22:48:06:


Basic syntax




https://docs.ruby-lang.org/ja/1.8.7/doc/index.html




https://qiita.com/jnchito/items/640f17e124ab263a54dd




https://ruby-hacking-guide.github.io/minimum.html




http://boffinism.com/why-hanami-will-never-unseat-rails/




https://rrees.me/2011/04/03/intuitive-versus-reasoning-programmers/




https://ed.stanford.edu/news/stanford-study-shows-success-different-learning-styles-computer-science-class




https://teamgaslight.com/blog/adventures-in-teaching-a-ruby-on-rails-programming-class




https://www.wisdomjobs.com/e-university/rspec-tutorial-1493/rspec-basic-syntax-17577.html




a number has to be an object. You can perform methods on it.  1 is a literal which creates the Integer object. 




A literal is a special syntax in Ruby language that creates an object of a specific type.




An object you build has to be instantiated by using the new method but literals can instantiate by just typing it out. Built in objects can be generated through just typing it. 




https://www.thoughtco.com/string-literals-2908302




Macro




Programming is about manipulating data.




We name data using variables.




We define what a data is using properties.




We manipulate(perform operations like crud) data by using methods.




There are built in data like strings and integers which you will likely use.




You can also create your own data.




You can store a lot of related data using data structures like arrays and hashes.




classes define objects and you can create objects from classes and do stuff on objects using methods.




conditionals is used to run code in certain circumstances.




I think it is fair to say that objects are used to represent data. 




An integer class can instantiate an integer object. A class you make can instantiate the object of that class. A built in data type is an integer. A user-defined data-type is a class.




There are no data types in Ruby but just objects. Integers, strings are pre-defined classes which are objects. 




As there are objects that define texts like strings, numbers like integers, we can create objects that define users, tweets, comments etc. These circular objects interact with each other to...




https://www.quora.com/What-is-the-difference-between-a-data-type-and-a-class-in-Ruby




Arrays and hashes are objects used to store objects.




Cookbook app




You would want to create recipes.




OOP allows you to create classes and objects that model(representation) the needed components.




You could create a recipe class and an author, ingredient attribute. 




A class's purpose it to model something in your application.




The object can hold data and do things related to being a recipe like hold a list of ingredients or add ingredients to that list. Also enforce constraints like whether the value of an attribute has to be numeric. 




Collections




An object that holds a group of related objects. This relation can be the same data type, purpose(all of them are names) etc.




Collections can keep related objects organized and perform operations across all its members. Each member is also still a separate data item which can be operated on.




Arrays




built-in collection, integer indexed and ordered collection of elements. 




Arrays can hold any types, even variables, values returned from methods or even nothing.




Hash(also known as dictionary or associative array)




collection of values indexed used other than numbers.




Variables




Names for values that live in the memory of your computer. In Ruby, variables point to a location in memory.




If your pointer points to another pointer, both pointer will point to the same value.




http://ruby-for-beginners.rubymonstas.org/variables/right_goes_first.html




right side goes first as Ruby needs to figure out what gets assigned to a variable.




Methods




Blocks of code where you can call from anywhere.




When methods are being called in Ruby, you aren't technically calling it but sending a message to an object saying "Do you have this method?" If they do, the method is executed.




Methods are used to remove redundancy. 




parameters or arguments that are passed in are local variables and can only be used within that block.




Every method returns an object, nil represents the absence of things.




Flow control




Allows you to run code based on conditions, run the same code numerous times: conditionals and loops. 




Conditionals compare value to determine the truth and base on that truth which code should be executed.




In an if statement, if a condition turns out true, the code contained in the main branch gets executed. If not true, the code in the else code block gets executed or nothing gets executed.




Loops




 http://www.humblelittlerubybook.com/book/html/index.html







http://codelikethis.com/lessons/learn_to_code/computers




http://zetcode.com/lang/rubytutorial/lexis/




https://medium.com/the-renaissance-developer/ruby-101-the-basics-f10961f990ac




One thing to keep in mind is that there are baked in classes but you will be making your own classes later on.




http://ruby-for-beginners.rubymonstas.org/object_oriented_programming.html




Variables




We need variables so that we can do things with objects and organize our sentence.




You can assign a name to an object by using a variable.




The variable is not the object itself but points to it and you can access the object using the name you created using the concept of a variable. 




number = 1




data and behavior.




instance variables are data and instance methods become methods.




A string is an object as it has methods and properties just like an object you create will have properties and methods. 




In MVC web app, you have all the methods a model object has when you instantiate an object. Instance variables are probably assigned through user input. 




Everything is an object, including the baked ones like Strings and Integers and the ones you build. 




You can overwrite variable assignment




number = 4

number = number * 3

puts number + 2




Variables







A variable allows us to give data a name which we can reference somewhere else in our program. 




puts “Today, I wrote code”




text = “Today, I wrote code”




puts text




The above defines a variable called text and sets its value to the string Today, I wrote code. The puts method displays text, the value of the variable. 




text is the name of the variable. 




variable names with multiple words are created by using an underscore between words like awesome_freaking_text.




Benefits of using a variable




-if using the same piece of data across multiple lines of code, we won’t have to copy and paste.




-allows us to deal with data that we don’t know when we are writing the program, such as user-entered data. 




Unlike in math class, in ruby programs, we can change the value of a variable after we set it(called re-assignment).




text = “Today, I wrote code”




text = “Today, I didn’t wrote code”




puts text




Getting user input




Many programs will prompt the user to enter data(information processed or stored by a computer. This information may be in the form of texts, images, audio-clips etc. At its most rudimentary level, computer data is bunch of ones and zeros) and then use the value they enter in the program(programs are collections of instructions for manipulating data).




The gets method




puts “ur name”




name = gets.chomp










when the gets method gets a value and the enter key is pressed, a new line is created because of that and the chomp method cuts that off so that the returned value is in one line.










string interpolation










puts “ur name”




name = gets










greeting = “Hello, #{name}”




puts greeting










multiple variables










puts “ur name”




name = gets.chomp










puts “what u got”




item = gets.chomp










greeting = "hi #{name} gimme that #{item}”




puts greeting










math and numbers










Most computers will need to perform some mathematical operations. You won't nee any complicated calculus but some algebra and simple arithmetics.










number = 10




puts number










numbers do not need yo be wrapped with a double quote and a number without decimals is called an integer.










number = 10.0




puts number










Numbers with decimal points are called floats 










A number can also be represented using a string so there are three ways to represent a number. 










Types










The fact that the number 10 can have three different representation means that different pieces of data can have different types as Ruby will treat each type differently. 










In Ruby, we can ask for the class of value to find out its data type. 










The inspect method tells us what the value of the data is and its data type. The inspect method is useful for debugging.










Mathematical operations










val1 = 10 + 2




puts val1










Stores the value of 10 + 2 into the variable val1 and puts outputs the value.










The plus sign is called an operator.










Methods










Methods allow us to group code up and re-use the same code in multiple places.










It is common as a programmer to want to bundle together different lines of code that are solving a specific problem into a re-usable entity. And this is done by defining a method. 










def double(num)




    return num * 2




end










val = double(10)




puts val










Analysis 










We define a method called double. Defining a method means to name a grouping of code so that it can be triggered easily later. The keyword def indicates that a method is about to be defined. The word that comes after def is the name of the grouping of code aka name of the method we are defining. Every line of code under def until end is bundled together(body of the method).










The method has a parameter(variable) called num.










A method can have many arguments and commas will separate these. 










The return keyword can be used within the body of a method and instruct the program to*










-stop running the function. Lines of code below that line will not execute.




-The return value will be passed to the code that triggered the method.










We trigger, call the method with the code double(10). The num variable becomes the value 10 and gets passed on into the body of the method.










The value 20, rest of the function call, gets stored into val and is outputted. 










puts vs return 










def double(num)




    puts num * 2




end










val = double(10)




puts val










If we use puts instead of return in the method body, we will have a blank value for the variable val and will return a blank line. If you expect to store a result to a variable , we expect it to have a value and not be blank.










One quirk of Ruby is that if a method does not have a return keyword in it, the value produced by the last line of code that was executed will be returned. 










Refactoring 










Your first goal when writing code is to figure out a way for your program to work as you expect. The second goal is to ask yourself if you can make that code better.










Overview










Programs are generally composed of methods, which uses other methods, which in turn uses other methods.










Good programmers will break their programs down into small methods, which solve simple problems. By breaking up large tasks into small concrete until that work together, you don’t need to think about every aspect of a problem at hand, only the small pieces that are broken off. 










If statements










An if statement allows programmers to execute a code only if a certain property is true. It is common as a programmer to want to take a certain action only if certain conditions are met. 










Checking that a certain condition is true before executing a certain code is also called flow control. There are other ways to deal with flow control in Ruby such as if, unless, case expressions and ternary operator but if is the most important. Other ways are just different ways to write code that does the same thing.










Boolean values










The keywords true and false are special in Ruby and these are the only two possible values of a Boolean. If statements work together with Boolean values.










The double-equal operator == compares its left side with its right side.










Else










Else statements work together with if statements to execute code







Variable 




A variable is the name of an object(data).




A variable name can only be assigned to one object/data so if you use the same name for another variable name, the object/data will be overwritten.




You shall put spaces around operators.




Ruby evaluates the expression the right first when it comes to variables as Ruby needs to know what that object is before assigning it to a variable.




Analogy 




Post it note

引っ越し




Data types 




Simple objects




Data types are types of objects such as numbers and strings which represent data.




Numbers 

Strings

True false nil

Symbol

Array

Hash




Numbers 




1 integer 

-1

1.0 floats




Use floating numbers when doing division.




Strings




A string is a collection of characters such as letter and digits, dots and symbols.




It can be defined by enclosing characters with a single or double quotation.




Hello.upcase




Concatenation 




Used to glue strings together.




"Snow" + "ball" 




String interpolation 




True false nil




True and false is an object as well.




Nil is an object that represents nothingness. This data type is needed since every method returns one single object and sometimes the returned object is nothing.




Symbols 




A symbol is created by adding a colon in front of a word.




Rule of thumb of when to use a string vs a symbols is when you have text in the form of data at hand, use a string. When it's code use symbol. Especially when used as key for hashes.




Symbols aren't really text but unique identifiers like a bar code. Whole strings can change, symbols are static.




symbols are immutable but a string is mutable.

symbol identifies something of importance but a string just hold text.

symbols have better performance.




When




Identify things




person = {:name=> "Philip"




We wont have the overhead of a string.



before_action :find_post, only: [:edit, :update, :show, :delete]

def find_post

    @post = Post.find(params[:id])

  end

We use symbols to pass in a method to a method.




http://culttt.com/2015/04/22/what-are-symbols-in-ruby/




Data structures




Array




An array is an object that can store other objects.




A collection or a list of objects.




Array objects always stays in the same order unless you change em.




Use a square bracket and an object separated by commas.




[1, true, "hello", :symbol]




Arrays can also store other arrays.




Retrieving an element from an array




Many things can be done with an array hit the most basic is retrieving an object.




word = ["hello", "hi"]

puts word[0]




We use a variable to assign a name to our array.




Each object in an array is called an array element.




puts stands for output string.




The word index is used to refer to the position of an array element. And that index stars with 0.




Appending an array element to an array




Shovel operator <<




number = [1, 2, 3]

numbers << 8

puts numbers[3]




number = [1, 2, 3]

number[3] = 4

puts number[3]




No spaces inside square brackets and one space after comma.




Nil




number = [1, 2, 3]

puts number[5]




Will return nil as there is nothing. Puts is a method and a return is necessary so nil is what it gets.




Hashes




Hashes are another object which stores other objects.




While an array is like a list, hashes are like dictionaries.




We can look up a value from a hash using a key.




{ "mori" => "jump", "yama", "duck" }




Hash rocket




code = { "mori" => "jump", "yama", "duck" }

puts code["mori"]




{ :mori => "jump"}

{ mori: "jump"}




Object class and methods




Difference between a class and a data type is that a data type is a noun and it is an abstract interface. A class is an implementation of a datatype. A class is a datatype but a datatype is not a class.




Every object has a class and when an object is created, we say an object has been instantiated.




A class has a bunch of characteristic and methods specific to it. When an object is instantiated, the object inherits all of the features of a class.




Methods are an object behavior. We communicate with objects through the method it has. We call methods and an object responds to it.




What an object can do depends on its class, data type.




object.method




Most methods are questions that ask for info about an object or ask it to modify itself.




You can chain methods as one object will be returned when a method is called and we call another method on that returned object.




Arguments




Sometimes an object needs extra info to do what you asked for.




The concept of abstraction 




Programmers are offered a level of abstraction where Ruby is written in C and gets translated to assembly language, then into machine language which the computer can finally understand.




Rails is a domain specific language that is an abstraction of Ruby and these abstractions make it easier to program.




Learning Ruby first makes the transition to Rails easier as Rails is an abstraction of Ruby.







Variable 




A variable is the name of an object(value).




A variable name can only be assigned to one object/value so if you use the same name for another variable name, the object/value will be overwritten.




You shall put spaces around operators.




Ruby evaluates the expression the right first when it comes to variables as Ruby needs to know what that object is before assigning it to a variable.




Variables and assignment




So far, when we puts a number or a string out, we have to type in the same thing twice. Variables allow you to store values to be recalled better. It may make the code longer at first sight, but it is much prettier.




string = "hi"

puts string




We can reassign what a variable holds as it varies, so we call it a variable.




Variables can point to other stuff not just strings.




Variables can't point to other variables but actually points to the value within that variable.




var1 = 8

var2 = var 1




Analogy 




Post it note

引っ越し




Data types 




Simple objects




Data types are types of objects such as numbers and strings which represent data.




Numbers 

Strings

True false nil

Symbol

Array

Hash




Numbers 




1 integer 

-1

1.0 floats




Use floating numbers when doing division.







Numbers




puts simply writes on the screen whatever comes after it. Puts stands for put strings. 




puts 1 + 2




Strings




groups of letters in a program are called strings(beads with letters being strung together). 




puts 'hello'




puts 'Hey,' + ' girl.'




puts 1 + 2

 //3

puts '1' + '2' 

//12

puts '1 + 2' 

//1 + 2

puts 2*5 

//22222

puts 'You\'re swell!'




Strings




A string is a collection of characters such as letter and digits, dots and symbols.




It can be defined by enclosing characters with a single or double quotation.




Hello.upcase




Conversion




Use .to_s to convert an object into a string.




var1 = 2

var2 = '3'

puts var1.to_s + var2

// 23




gets method




gets stands for get string




chomp method




.chomp chomp a off blank spaces and Enter after a gets




puts 'Who are u'

name = gets

puts 'Yo,' + name




Concatenation 




Used to glue strings together.




"Snow" + "ball" 




String interpolation 




True false nil




True and false is an object as well.




Nil is an object that represents nothingness. This data type is needed since every method returns one single object and sometimes the returned object is nothing.




Nil is the same as false. Everything other than nil and false is considered to be true. 




Symbols 




A symbol is created by adding a colon in front of a word.




Rule of thumb of when to use a string vs a symbols is when you have text in he form of data at hand, use a string. When it's code use symbol. Especially when used as key for hashes.




Symbols aren't really text but unique identifiers like a bar code. Whole strings can change, symbols are static.




Data structures




Array




When dealing with an array of items, it is natural to go through each of the items. Programmers use the word iterate which means go through each of the items one by one. As you iterate through a list, you will get access to each item one at a time. 




An array is an object that can store other objects.




A collection or a list of objects.




Array objects always stays in the same order unless you change em.




Use a square bracket and an object separated by commas.




[1, true, "hello", :symbol]




Arrays can also store other arrays.







Arrays




names = ['nishikawa', 'ooshima', 'asakura']




puts names = [0]




counting of the index starts at 0. 




nil is ruby's way of saying nothing, not any other object. 







Retrieving an element from an array




Many things can be done with an array hit the most basic is retrieving an object.




word = ["hello", "hi"]

puts word[0]




We use a variable to assign a name to our array.




Each object in an array is called an array element.




puts stands for output string.




The word index is used to refer to the position of an array element. And that index stars with 0.




Appending an array element to an array




Shovel operator <<




number = [1, 2, 3]

numbers << 8

puts numbers[3]




number = [1, 2, 3]

number[3] = 4

puts number[3]




No spaces inside square brackets and one space after comma.




Array push




Tanki = [ ] 

Tanki.push("Totani")

Tanki.push("Ueda")

Tanki.push("Komizo")




Nil




number = [1, 2, 3]

puts number[5]




Will return nil as there is nothing. Puts is a method and a return is necessary so nil is what it gets.




Hashes




Hashes are another object which stores other objects.




While an array is like a list, hashes are like dictionaries.




We can look up a value from a hash using a key.




{ "mori" => "jump", "yama", "duck" }




Hash rocket




code = { "mori" => "jump", "yama", "duck" }

puts code["mori"]




{ :mori => "jump"}

{ mori: "jump"}




{ "name" => "mo", "age" => 29, "school" => "Johns Hopkins" }




{ :name => "mo", :age => 29, :school => "Johns Hopkins" }




{ name: "mo", age: 29, school: "Johns Hopkins" }




Object class and methods




Difference between a class and a data type is that a data type is a noun and it is an abstract interface. A class is an implementation of a class.




Every object has a class and when an object is created, we day an object has been instantiated.




A class has a bunch of characteristic and methods specific to it. When an object is instantiated, thy object inherits all of the features of a class.




Methods




Methods are an object behavior. We communicate with objects through the method it has. We call methods and an object responds to it.




What an object can do depends on its class, data type.




object.method




Most methods are questions that ask for info about an object or ask it to modify itself.




You can chain methods as a method is called on for one object and a new object is returned. Then, we can call a method on the newly returned object and get another object in return.




predicate methods




methods that end with a question mark will return either true or false. 




5.odd?

true




Everything in programming is about dealing with data and doing interesting things with it. The data part is about data types and data structures whereas, methods deal with the interesting part. 




Variables name objects. methods name behavior of code. You can refer to a code using variables while you can execute a block of code using methods. 




anatomy of a method




name of method

block of code

accepting input(optionally)(argument)

returning output(return value)




Not all methods need arguments and not always do we care about the output.




So far we have been dealing with methods that the object has from the start. But we can also define our own methods. 




def add_two(number)

     number + 2

end




The argument list defines the name of an object(argument) that gets passed into the parameter(argument list). 




The number variable that is encapsulated(method body) is considered as a local variable.




Once defined, we can call a method. This means to execute the code that the method body has, plus if any input given. 




def add_two(number)

     number + 2

end




puts add_two(3)




Ruby know we are calling a method and she looks at the argument it wants to pass on. A number object is created and it is passed onto the method body and assigned to the local variable number deviating from the normal code flow, jumping up.. The code block gets executed and it returns a value of 5 which is then outputted to the screen by the puts method. 




Arguments




Sometimes an object needs extra info to do what you asked for.




Return value




In Ruby, a method returns  exactly one object. The object returned can be nil. We can return a bunch of object using an Array but an Array itself is a single object. 




If we don't do anything else, the return value that gets returned will come from the last method that has been evaluated.




Scope




A scope defines where in a program a variable is accessible.




OOP provides encapsulation for properties and methods and protects data from outside interference, misuse. 




Where you define your variables matters. 




Debug




use .inspect as it return a string that is a representation of an object itself. 




Block




A block is like a method except that it does not have a name and it does not belong to an object. 




Methods can not only accept input in the form of an object as an argument but it can accept a block of code and then execute the block of code.




5.times do

     puts "Hi"

end




Five times do output the message. 




Each




Block arguments such used for each does not use round parentheses but uses pipes for the variables aka argument. 




[1, 2, 3].each do |number|

     put "#{number}"

end




each method




each allows us to do something to each object the array points to. 




bros = ['mo', 'rome']




bros.each do |bro|

     puts 'What up' + bro

end




For each object in bros, point the variable bro to the object, and do everything until you come to the end. 




do and end is used to specify blocks of code.




This is what I want the each method to do(puts what up) for the objects in the array. 




The vertical bar is used to let the each method know which variable to use to feed in the objects of the array. 




each is similar to the for and while loop but it is different in that each is a method but for and while is not. Methods like each that act like loops are called "iterators."







Methods




Methods are things that do stuff. They are the verbs of an object.




Every method is being done by an object even if it doesn't have a dot as the prefix.




== stands for "Are these equal?"










Iterators 




methods on arrays and hashes that take a block of code are also referred to as iterators. 




The iterators iterate over an array, they take each element and do something with it.




Conditionals 




If this is true then do that




Often we want to check a condition and then based on it, do either one thing or another. Or we want to do something only when a condition is true. 




number = 20




if number.between?(1, 10)

     puts "hi"

elsif number.between?(20, 30)

     puts "bye"

else 

     puts "ho"

end




There must be an if statement. There can be more than one elsif statements and there can be one else statement. 




Branching




puts 'Whats your name'

name = gets.chomp

puts 'Hi' + name




if name == 'Asakura'

     puts 'sup'

end




// Whats your name

// Asakura

// Hi Asakura

// sup




IF what comes after the if is true, we run the code. If not, we don`t run the code.




Chris Pine uses an indentation of 2 spaces.




puts 'Who r u'

name = gets.chomp

puts 'Hello,' + name




if name == 'Nishikawa'

     puts 'haha'

else

     puts 'waddup'

end




Branching is like coming to a fork, a split in the code.




You can have branches that have branches. 




Use indentation to make it easier to keep track of the branching. 




Write down the end when you write if so that you don't forget, as well as else. 







 

Looping




Often, you'll want your computer to do the same thing over and over again; looping is what computers are meant to be good at anyways. 




When you tell your computer to repeat something, you also need to tell it when to stop or it will keep on looping forever.







snake_case




When u define or initialize a method, create a file or a variable, they should all be in snake case.




CamelCase




Class name should be in camel case.




API




API can refer to how applications talk to eachother and also a language documentation.




Basic commands




mkdir foldername




touch filename




rm filename or foldername




cd ..




String interpolation




name = "Mo"

Puts "Hello #{name}"




Symbols




Ruby symbols are created by placing a colon before a word.




Symbols are used like a string but symbols aren't intended to printing it out on the screen nor to change it.




Numbers




Numbers have multiple forms as in an integer and as in a float.




nil




nil is a way to express nothingness.

It can also mean completely empty and not any speech type.




Boolean language 




True or false 




Equality comparison 




==




4 == 4

true




Type conversion




12.to_i




Conversion method are a way to convert one basic type to another.




Data structure(grouping of data)




Arrays and hashes




Arrays




An array is used to organize information into an ordered list.




The list can be made up of any data type.




Arrays are denoted with square brackets separated by commas.




[1, 2, 3]




Each element in an array can be accessed through an index.




[1, 2, 3][0]




Hashes 




Hashes are a set of key value pairs.




The key of a hash is usually denoted with a colon.




{:Kawahara=>"Ruby", :Komatsu=>"JS"}




We can retrieve the value by referring the key.




{:Kawahara=>"Ruby", :Komatsu=>"JS"}[:Kawahara]







Strings




Puts "Hello"




Puts "Hello" + "World"




Numbers




Puts 1+1




Variable




name = "Ichiro"




Conversions




var1 = 2

var2 = "3"

var1.to_s + var2




gets




puts means output string whereas gets mean to retrieve strings




The each method




beasts = ["Munger", "Taleb", "Miller"]




beasts.each do |beast|

     puts "All hail " + beast

end




//All hail Munger

//All hail Taleb

//All hail Miller




The word within the vertical lines is the variable that is feeded into the each method for it to iterate within the objects in the array. 




beasts is the array object and the each method is the action that is given to the array object. 




For each object in beasts, assign the variable beast onto it and do the block of code below until there are no more objects left; end.




A hash is a data structure that organizes data in a key-value pair style. 




It is also referred to as a dictionary or an associative array.




tanki_men = ["Komatsu", "Kawahara", "Ikeda", "Atsuta"]




tanki_men.each do | tanki |

    puts tanki

end




-First, we declare a variable called tank_men which is an array of each member.

-We indicate that we want to iterate through the items in the array by using tanks_men.each do | tanki |

-What goes in the pipe is the variable to represent each item. 

-All code within tank_men.each do | tanki | and end will get executed one time for each item in the array.

-The tank variable contains the specific item in the array that is being looped over. 

-When the code block is triggered, tanki will have the value “Komatsu” and will be outputted to the screen, and so on.




Epicodus







Ruby has two main concepts to know about



1.things(objects)
2.action you tell the things to do(method)




The object is on the left and the method is on the right. Another object is returned after the method is used.




e.g.




Numbers




5.next




//6




5 is the object and .next is the method which tells what action to take.




You can chain methods together:




5.7.round.next




//7




5.7 is rounded up to 6 and the next method turns it into 7




Strings




"Hello".length




//5




We use strings when we have texts we want to work with. Texts can be letters, numbers and symbols.




Class




There are different types of objects aka class.




2.3 has a class float.

2 is of the class fixnum.

strings are of the class string.




Instance




Every object is an instance of a class.




2.3 is an instance of a float class.

2 is an instance of a fixnum.

strings are of the instance of class string.




If there was a person class, there could be instances called Nishikawa, Asakura, Ueda.




You can always see what class an object is using the class method.




Arguments




"hi".concat"guy"




//higuy




string concatenation 




"zig" + "zag"




"ohmy".concat("gosh".upcase())




//ohmyGOSH




Arrays




Sometimes we want to create a collection of objects.




[2,4,6,8]




range




(1...10)




Variable




Variables store objects.




name = "itoh" 




In the above context, name is the variable and the variable stores an object.




Variables are lower cases since classes are upper cases. 




Use an underscore when separating words.







#{} string interpolation can be done only within double quotation.




gets is a Ruby  takes the most recent user input and chomp removes anything extra like spaces.




Everything is an object including strings and integers arrays and everything.




https://rubymonk.com/learning/books/1-ruby-primer/chapters/6-objects/lessons/35-introduction-to-objects




To make things happen in ruby, one puts oneself into the shoes of an object and talks to other objects to make them do stuff.




Talking to objects




One object interacts with another object using so called methods, one object calls or invokes a method of another object.




2.even? 




invoking a method on an object inevitably generates a response which is also an object.




When talking to an object through a method, you can provide additional info through what is called an argument.




The word argument makes sense as a method is the communication path between objects.




['rock','paper','scissors'].index('paper')




index is the method and paper is the argument. You can pass in more arguments by using commas.




234.class 




.class finds out what class the object is. A string comes from a class string.




http://www.darrencoxall.com/ruby/everything-is-an-object/







Computers are way dumber than we are so we have to give them consume directions and that is the hard part.




There is no implied communication towards the computer and giving instructions is so hard that robots aren't making sandwiches for us yet.




Japanese people are not good at programming because communication is implied a lot and not explicit as other countries.




Programming is all about telling a computer how to do something.




It is important to break down a problem into pieces from a point of what a computer can do.




To tell your computer language how to do something, you have to use a programming language.




A program is not like a bridge which its a one time build but something to be grown. Thus, it is important to use DRY code so that changes later will save you a lot of time.




Always keep in mind that a program will change and you want to make that change easy so that time can be saved.




puts 1-2

puts 'I like ' + 'programming.'

puts 'hello' * 2 

puts 'you\'re good'




\ is used to escape the apostrophe and the backslash itself.




Variables and assignment 




Instead of having to type the same thing over again which goes against DRY, we can store a value to a variable and use it over again.




This process is called assignment and we give a variable a name.




name = 'mo'

puts 'my name is ' + name 




name = 'rome'

puts 'my name is ' + name + '.'




gets method




the get method retrieves only strings that is inputted from the user.




All strings are instances of the string class. 




double quotes allow escape sequence but singe quotes do not. What goes inside the #{} isn't just variables but other valid code can be evaluated and inserted into that location.




A single quotation does not support string interpolation.




'Ruby' + 'Monk' 




each is used to loop through an array or hash. 




symbols are sort of a name not a string.




symbols are usually used for hash names or to refer a method name. Symbols are better as the key in a hash because it is immutable, takes up less memory thus, is faster.










Ruby has two main concepts to know about



1.things(objects)
2.action you tell the things to do(method)




The object is on the left and the method is on the right. Another object is returned after the method is used.




e.g.




Numbers




5.next




//6




5 is the object and .next is the method which tells what action to take.




You can chain methods together:




5.7.round.next




//7




5.7 is rounded up to 6 and the next method turns it into 7




Strings




"Hello".length




//5




We use strings when we have texts we want to work with. Texts can be letters, numbers and symbols.




Class




There are different types of objects aka class.




2.3 has a class float.

2 is of the class fixnum.

strings are of the class string.




Instance




Every object is an instance of a class.




2.3 is an instance of a float class.

2 is an instance of a fixnum.

strings are of the instance of class string.




If there was a person class, there could be instances called Nishikawa, Asakura, Ueda.




You can always see what class an object is using the class method.




Arguments




"hi".concat"guy"




//higuy




string concatenation 




"zig" + "zag"




"ohmy".concat("gosh".upcase())




//ohmyGOSH




Arrays




Sometimes we want to create a collection of objects.




[2,4,6,8]




range




(1...10)




Variable




Variables store objects.




name = "itoh" 




In the above context, name is the variable and the variable stores an object.




Variables are lower cases since classes are upper cases. 




Use an underscore when separating words.










Computers are way dumber than we are so we have to give them consume directions and that is the hard part.




There is no implied communication towards the computer and giving instructions is so hard that robots aren't making sandwiches for us yet.




Japanese people are not good at programming because communication is implied a lot and not explicit as other countries.




Programming is all about telling a computer how to do something.




It is important to break down a problem into pieces from a point of what a computer can do.




To tell your computer language how to do something, you have to use a programming language.




A program is not like a bridge which its a one time build but something to be grown. Thus, it is important to use DRY code so that changes later will save you a lot of time.




Always keep in mind that a program will change and you want to make that change easy so that time can be saved.




puts 1-2

puts 'I like ' + 'programming.'

puts 'hello' * 2 

puts 'you\'re good'




\ is used to escape the apostrophe and the backslash itself.




Variables and assignment 




Instead of having to type the same thing over again which goes against DRY, we can store a value to a variable and use it over again.




This process is called assignment and we give a variable a name.




name = 'mo'

puts 'my name is ' + name 




name = 'rome'

puts 'my name is ' + name + '.'




gets method




the get method retrieves only strings that is inputted from the user.




All strings are instances of the string class. 




double quotes allow escape sequence but singe quotes do not. What goes inside the #{} isn't just variables but other valid code can be evaluated and inserted into that location.




A single quotation does not support string interpolation.




'Ruby' + 'Monk' 




each is used to loop through an array or hash. 




symbols are sort of a name not a string.




symbols are usually used for hash names or to refer a method name. Symbols are better as the key in a hash because it is immutable, takes up less memory thus, is faster.




Round 2




Separate contents so that learners can learn only one concept at a time.




Basic contents can be taught individually from each other even if the concepts are basic concepts and complicated concepts that are related to each other.




There are many ways to do one thing but it is important to teach only one thing as it leads to less confusion and programmers become more creative to solve a problem using primitive problem solving ways.




There aren`t robots making sandwiches because describing how to make a sandwich to a computer is hard. Tasks that are easy to describe but hard to do for slow creatures like human can be sufficient for a computer to do.




Programming is telling your computer how to do something.




Large tasks must be broken down into smaller tasks.




You need to know what the computer can do to figure out how to break down a problem into smaller tasks which the computer can accomplish. 




So you will learn what a computer can do, basic stuffs first, then create a task that you can break it down using those basic tasks. 




To tell your computer how to do something, you must use a programming language. A programming language is similar to human language as it is made up of basic elements and we combine them to create meaning. 




Ruby program tends to be short comparing to other programming languages. 




A program is always growing and changing as they are refactored and rewritten. Because of this, code has to be written with change in mind.




The first and most basic rule for good programming is to not repeat code(DRY). Make the program flexible so that when that day of change comes, it will be easy on you.




Numbers




puts simply writes on the screen whatever comes after it. Puts stands for put strings. 




puts 1 + 2




Strings




groups of letters in a program are called strings(beads with letters being strung together). 




puts 'hello'




puts 'Hey,' + ' girl.'




puts 1 + 2

 //3

puts '1' + '2' 

//12

puts '1 + 2' 

//1 + 2

puts 2*5 

//22222

puts 'You\'re swell!'




Variables and assignment




So far, when we puts a number or a string out, we have to type in the same thing twice. Variables allow you to store values to be recalled better. It may make the code longer at first sight, but it is much prettier.




string = "hi"

puts string




We can reassign what a variable holds as it varies, so we call it a variable.




Variables can point to other stuff not just strings.




Variables can't point to other variables but actually points to the value within that variable.




var1 = 8

var2 = var 1




Conversion




Use .to_s to convert an object into a string.




var1 = 2

var2 = '3'

puts var1.to_s + var2

// 25




gets method




gets stands for get string




chomp method




.chomp chomp a off blank spaces and Enter after a gets




puts 'Who are u'

name = gets

puts 'Yo,' + name




Methods




Methods are things that do stuff. They are the verbs of an object.




Every method is being done by an object even if it doesn't have a dot as the prefix.




== stands for "Are these equal?"




Branching




puts 'Whats your name'

name = gets.chomp

puts 'Hi' + name




if name == 'Asakura'

     puts 'sup'

end




// Whats your name

// Asakura

// Hi Asakura

// sup




IF what comes after the if is true, we run the code. If not, we don`t run the code.




Chris Pine uses an indentation of 2 spaces.




puts 'Who r u'

name = gets.chomp

puts 'Hello,' + name




if name == 'Nishikawa'

     puts 'haha'

else

     puts 'waddup'

end




Branching is like coming to a fork, a split in the code.




You can have branches that have branches. 




Use indentation to make it easier to keep track of the branching. 




Write down the end when you write if so that you don't forget, as well as else. 




Looping




Often, you'll want your computer to do the same thing over and over again; looping is what computers are meant to be good at anyways. 




When you tell your computer to repeat something, you also need to tell it when to stop or it will keep on looping forever.







Arrays




names = ['nishikawa', 'ooshima', 'asakura']




puts names = [0]




counting of the index starts at 0. 




nil is ruby's way of saying nothing, not any other object. 




each method




each allows us to do something to each object the array points to. 




bros = ['mo', 'rome']




bros.each do |bro|

     puts 'What up' + bro

end




For each object in bros, point the variable bro to the object, and do everything until you come to the end. 




do and end is used to specify blocks of code.




This is what I want the each method to do(puts what up) for the objects in the array. 




The vertical bar is used to let the each method know which variable to use to feed in the objects of the array. 




each is similar to the for and while loop but it is different in that each is a method but for and while is not. Methods like each that act like loops are called "iterators."




Objects, classes, methods




Pretty much everything in Ruby is an object and pretty much everything else is a method. 




Every object has a class, and being part of that class gives that object lost of methods. 




The number 12 is more than just a number but an object which allows you to do things like adding or asking for its class etc.




You can look up an object’s method by typing out 1.methods. Objects that tells you something about the object itself is called a reflection method.




A method is just a function or a black box. It sucks in whats on the right and spits out a return. Every method returns something.




Methods can take inputs too which are included in parentheses to the right of a method name. Parenthesis can be omitted in Ruby as it looks better without it. 




Method chaining is when you stick bunch of methods onto each other. It evaluates whats on the left and pass whatever it returns to the method on the right and it keeps going on. This is considered great since you can write multiple expressions on one line instead of several.




Classes makes a life of a programmer easier because it enables organization of code.




With classes, you won't have 100 of different methods and variables. You can recycle methods and update data at one place at a time.




When you find that you want the same method to run on different object, you should start thinking about using a class.




OOP allows data that is carried around by objects, data plus methods equals an object.




Objects are data structure that consists of methods and data.




Objects don't have methods internally but classes do.




The new method is used to instantiate an object from a class. The new method is a class method which you can call on the class but not on the specific instance of that class. 




A class instantiates an object. 




文字列 




文字列とは、ダブルクォテーションマークに囲まれた数字や文字、記号の集まりのことを言います。




"削除してよろしいですか？"　




文字列と言うのは、ウエブサイトがウエブサイトを使う人とコミュニケーションを取りたい時に使われる事が多いです。




フェイスブックにログインしようとして、パスワードを打ち間違えたら、「入力されたパスワードが正しくありません」と教えてくれるように。




さて、あなたが入力したこの文字列を、パソコンの画面に表示させたいとします。




その時に使うのが、putsと言う単語を使います。




putsと言うのは、「出す」と言う事を意味するputと言う英単語と、文字列を意味するstringと言う英単語のsだけを取って、組み合わせた単語となります。




と言う事で、putsは文字列を画面に出すため、表示させるために使います。




puts "削除してよろしいですか？"




と入力しまして、irbを使っている方はお手元のキーボードのenterボタン、paiza.ioを使っている方は左下の実行ボタンをenterボタンを押しますと、"削除してよろしいですか？"と言う文字列が画面に表示されるかと思います。







データ型




変数をたくさん作らずに済む方法。




データ型とは、「データの種類を表している」と思って下さい。データの種類には、数字があったり、文字があったり。例えば、人の名前と言うデータを表すためには、文字を使うように。電話番号と言うデータを表すのに、数字を使うように。




人には文字と数字の違いが分かると思いますが、パソコンには文字と数字の違いは分かりません。ですので、データ型を使うことにより、データの種類が違うよとパソコンに教えてあげることが出来ると言うわけです。




例えば、スマホで誰かにメッセージを送るとします。そのメッセージには、「今度行くゴーカートの参加費は六千円だから」と書いてあるとします。人同士であれば、六千円と言うのが、お金を表していると言うことが分かると思いますが、パソコンには分かりません。







数字 




数字とは、皆様がご想像する数字です。




1、-6、0.4など。




数字を使って、四則演算が出来ます。




puts 1 + 2

puts -6 - 2

puts 2.5 * 4

puts 10 / 2




数字に関しては、こんなもんで十分です。四則演算はあまり使われる事がないので、ここはザッと




result = 5 + 3




+ method of the Fixnum instance named 5 is called. The Fixnum instance named 3 is passed to the parameter of the + method. The result of the call us another Fixnum instance and is assigned to an object called result which also becomes a fixnum instance.




http://www.rubyfleebie.com/oh-ruby-who-are-you-trying-to-fool/




数字はfixnumと言うクラスのインスタンス化されたオブジェクトである。




1.class

=>Fixnum




'hello'.class

=>String




'hello' is the receiver . means message




[1,2,3,4,].class

=>Array




{a: 1, b: 2}.class

=>Hash




変数 




変数とはデータの名前です。

変数とはただの名前です。




例えば、ブログには主にどんなデータがあるでしょうか？




投稿した記事なんかは主なデータの一つだと思いますが、記事の事をコードの上で何と呼ぶか考える時に、例えばpostと呼ぶ事が出来ます。




post = "今日も、無駄に1日を過ごしました"




= を使う事により、データに対して名前、レーベルを付ける事が出来ます。




何かを保存し、後で使うため




変数と呼ばれるのは、変数のデータが変わるものであるから。




@lesson = Lesson.new(lesson_params)




新しくレッスンを作るさい、中身は基本的に変わる。




we need to use words to communicate efficiently. People would not have developed this much without words. We need words to refer to something, like someones name. We are using a variable to make things easier to understand for a programmer. 




anything which is interacting with the variable is essentially interacting with the value within.




the variable does not equal to the value but it refers to the value stored in the memory. Again, it does not contain data but it contains the address of the data. Distinguish between containing data and referring to it.




http://ruby.bastardsbook.com/chapters/variables/




シンボル 




シンボル（ルビーの基礎編では必要ない説）




シンボルとは、文字列に似た謎の記号です。文脈がないと説明がしずらく、皆様の理解に到りにくいと思います。シンボルを使う時は、何かを識別するために使います。




def course_params

params.require(:course).permit(:title)

end




・識別するため

・変わらない

・ハッシュのキーとして使う。




:titleはコースのタイトルで変わらない。キーの値は変わる。




:somethingと書く時は何かを参照している、引き合いに出している事が分かる。




before_action :find_course, only: [:show, :edit, :update, :destroy]




シンボルはストリングスを使うよりも効率が良いため、識別記号として使われている。上記がfind courseと言うメソッドを参照している識別記号であるように、showがコントローラーアクションを参照している識別記号であるように。




データ構造




データの整理整頓。




データ構造とは、データを収納する箱。どの箱を使うかは状況に応じて変わってくる。ルビーの場合は配列かハッシュになり、配列よりもハッシュを使う場面が多いので、ハッシュを重点的に理解すべし。




箱の中の物を操作したり、クエリーする必要がある時が来まして、箱の中のデータをより整理整頓された状態にすると言う役割もある。




https://www.quora.com/What-are-data-structures-and-why-do-we-use-them




配列 




配列とは、データを格納する箱のような物。




before actionに関しては、フィルターと呼ばれており、コントローラーのアクションの前に実行されるメソッドである。




before_action :find_course, only: [:show, :edit, :update, :destroy]




似ているデータを格納する。




大体の配列のデータに対しては、ループする事になる。




http://www.cs.utah.edu/~germain/PPS/Topics/arrays.html




おそらく、active recordによるデータベースへのクエリーは配列で帰ってくる。その配列に対して、eachで必要な値を取り出す。




https://teamtreehouse.com/community/when-do-you-use-an-array-versus-a-hash-in-ruby




You will later use hashes a lot in Rails (arrays not that much), 




eachは配列に使う、eachが存在すると言うことは配列が存在すると言うこと。eachを説明するためには、配列を説明しなければならないので軽く。







ハッシュ 




ハッシュは配列と同じく、データを保管するために使います。




ハッシュは値に対してキーを指定する事により、そのキーを参照する事により値にアクセス出来る。




ハッシュにアクセスするためには、角括弧を使う。




メソッドの引数として、ハッシュを使う事がある。




http://culttt.com/2015/04/08/working-with-hashes-in-ruby/




h = {:name => 'Charles', "name" => 'Something else'}




h

[:name] #=> 'Charles'




h

["name"] #=> 'Something else'

このキーに関連付いているバリューを取ってきて。




paramsが上記で言う変数の部分になる。




{"utf8"=>"✔", "authenticity_token"=>"UDbJdVIJjK+qim3m3N9qtZZKgSI0053S7N8OkoCmDjA=", "article"=>{"title"=>"Fourth Sample", "body"=>"This is my fourth sample article."}, "commit"=>"Create", "action"=>"create", "controller"=>"articles"}




上記がparamsの中身。




params[:id]




controller has the method params which returns an object as of rails 5 of the request parameter. 

 

メソッド 







オブジェクトの挙動を呼び起こすためには、オブジェクトに対してメッセージを送る必要がある。それがメソッドによって行われる。メソッドを呼ぶとうのは、オブジェクトに対してメッセージを送る事と同じ意味である。




https://bparanj.gitbooks.io/ruby-basics/content/what_is_an_object.html




most methods are invoked with a dot operator. Those that aren't are common enough you will recognize them like puts.




ビルトインのメソッドと自分で定義するメソッド




メソッドとは、コードをひとまとめにし、他の場所で再利用するために使います。




何かしろの問題を解決するためのコードをひとまとめにし、そのコードを再利用したい場面が出てきます。その時にメソッドを定義する事で、他の場所ではそのメソッドを呼び出すだけで、使えるようになると言うもの。




defは定義を意味するdefineの略であり、次に来るのがコードのひとまとめの名前です。defからendまでがコードのひとまとまりです。ですので、defとendの間に書かれるコードは複数の行があっても大丈夫です。







メソッドによっては、引数を必要とする場合がございます。




メソッドと引数と言うのはポケモンに例えると分かりやすくなると私は思ってまして、私の相棒であるケンタロスを使わせてもらいます。例えば、草むらを歩いていて目の前に２体のコラッタが戦闘モードで出現したとします。私はケンタロスを繰り出すわけですが、一発目からケンタロスにはかいこうせんを使わせてコラッタ達を蹴散らそうと思うわけです。そんでケンタロスに命令するわけです。「ケンタロス、はかいこうせん！」。まず、これがメソッドです。はかいこうせんが実際にどういう仕組みなのかは分かりませんが、何かしらの手順があるわけです。




1.　体内のエネルギーと溜め込んで

2.　光線状に吐き出す




的な。この一連の流れをひとまとめにしたのがはかいこうせんという技であるわけです。別に、ケンタロスに向かって「ケンタロス！体内のエネルギーを貯めて、光線状に吐き出せ」と言っても良いのでしょうが、長いですよね。技によっちゃさらに複雑で長くなったりして。長い手順をひとまとめにしてはかいこうせんと呼んでいるわけです。




メソッドも同じです。いくつかある手順を、コードをひとまとめにして、再利用しやすくする事、呼び出しやすくする事を目的としているわけです。




最初から備え付けられているメソッド、そのポケモンが覚えられる技があるのと同時に




ポケモンに覚えさせるオリジナル技とかもあるわけです。それは、プログラミングで言うあなたが定義するメソッドです。




次に引数とは何か？




さてケンタロスとコラッタ２体の戦闘シーンに戻りますが、ケンタロスにはかいこうせんを指令したところで一つ問題があります。ケンタロスからしたら、誰に？どこにはかいこうせんをすれば良いか分からないのです。トレーナーからしたら、「コラッタ２体にですやん笑」となるのかもしれませんが、ケンタロスからしたらそれは分からない。コラッタ１体を粉砕するのか、それとも威嚇行為として、はかいこうせんを良い具合に外すのかなどなど。だからケンタロスのはかいこうせんと言うメソッドに、引数と言う追加情報を与えてあげる必要があるのです。




「左のコラッタに向かってはかいこうせん！」という感じで。




もちろん、ポケモンの技によっては、引数を与えなくて良い技もありますよね。例えば、プリンのうたをうたうとかはその場で歌い始めるだけですし、マタドガスのだいばくはつもその場でじばくするわけで、特に追加情報は必要ないわけです。



> 5.3.round()
=> 5




The thing that is displayed after the method is the result of the action taken by that object. We call it the return value, and it is also an object. And because it is another object, we can chain methods together.




メソッド定義と呼び出し、コードが走ると言う流れについて




メソッドを最初に勉強していた時に、定義するのと呼び出すのは違うと言うことが全く理解できませんでした。メソッドと言うのはまずどこかしらで定義して、それを呼び出してメソッドの中身のコードを使うことが出来る、何回も同じコードを書くのではなくて、一箇所で定義して使い回すと言うのがオブジェクト志向に置ける理想に沿った形となるわけです。




例えるならば、建物の屋上に潜伏するスナイパー。引き金に指を掛けて、いつでも引き金を引く事が出来る準備万端な状態が「メソッドの定義」、上から指示が出た瞬間のことを「メソッドを呼び出す」と考えて、銃弾が放たれた事をコードが走るとイメージしてみれば少し分かりやすくなるのではないでしょうか。













if 




https://launchschool.com/books/ruby/read/flow_control#conditionals




computer program is like a journey for your data.




https://www.thefirehoseproject.com/intro/24




The ability to perform a task only if a certain criteria is met is a cornerstone of programming.




flow control-checking that a certain condition is true before executing certain code




if is the most important and other ways are just different ways to write code.




もしウエブサイトの管理人がウエブサイトにログインしていたらこの画面を表示する。管理人以外の一般ユーザがログインしていたらこの画面を表示する。




if文はシンプルにこれです。状況によって、どのコードを使うかを判断する、ただそれだけです。




each 




collection




iterator




methods that naturally loop over a given set of data and allow you to operate on each element in the collection.




When you are working with an array or hash , you would often want to perform operation on each item.




It assigns a variable to each element in the array. 






1.MVC　ソフトウエアはデータを操作するのが全て。全体の流れ、データオブジェクトの流れ　https://selftaughtcoders.com/from-idea-to-launch/lesson-9/how-objects-flow-through-web-applications/
2.build an app




https://first20hours.com/programming/










oop

mvc

function

object







http://calnewport.com/blog/2008/11/25/case-study-how-i-got-the-highest-grade-in-my-discrete-math-class/







CRUD

authentication

multiple models







https://github.com/plataformatec/devise/wiki/How-to-Setup-Multiple-Devise-User-Models




facebook login in vs sign in

admin sign in needs to log in as regular user for some reason

css next page




railsではputsをあまり使わない事の説明。




cross model visits







a = b * 2;




The characters a and b are called variables which are like simple boxes you can store stuff in. In a program, a variable holds values.




Comments

One important lesson about writing code is that code is not just for the computer as it is also about the developer.










Your computer only cares about machine code which is a series of 0s and 1s that comes from compilation. The choices about what you write your code matters to your team members and to your future self.










Comments are bits of text inserted into your code to explain things to human as the interpreter and compiler will ignore these comments.










//










/**/










Variables










Most useful programs need to track changes to your program over time, which undergo different operations.










We use variables as the value in this controller varies over time as needed.










JS uses dynamic typing meaning variables can hold values of any type without any type enforcement.










var amount = 99.99;










amount = amount * 2;










console.log( amount );










amount = “$" + String( amount );










console.log ( amount );










The variable amount holds a running value which changes over the course of the program which illustrates the primary purpose of a variable; managing program state.










Constants










Another common usage of variables is setting a value which is not intended to change throughout the program.










Constants are often declared at the top of a text file for convince purposes.










const TAX_RATE = 0.08;










var amount = 99.9;










amount = amount * 2;










amount = amount + (amount * TAX_RATE)










console.log( amount );










Constants prevent accidentally changing a value somewhere else after the initial setting.
















Blocks










We call grouping a series of statements together a block. In JS, a block is defined by wrapping one or more statements inside curly-brace pair.










Conditionals










If statements which you are essentially saying if this condition is true, do the following.










Blocks are usually attached to control statements like ifs and loops










var amount = 99.9;










if (amount > 10) {




amount = amount * 2;




console.log( amount );




}










var bank_balance = 302.13;




var amount = 99.99;










if (amount < bank_balance) {




console.log(“I want this shit”);




}







http://searchsoftwarequality.techtarget.com/definition/program




https://github.com/getify/You-Dont-Know-JS/blob/master/up%20%26%20going/ch1.md







The concept of abstraction 




Programmers are offered a level of abstraction where Ruby is written in C and gets translated to assembly language, then into machine language which the computer can finally understand.




Rails is a domain specific language that is an abstraction of Ruby and these abstractions make it easier to program.




Learning Ruby first makes the transition to Rails easier as Rails is an abstraction of Ruby.




snake_case




When u define or initialize a method, create a file or a variable, they should all be in snake case.




CamelCase




Class name should be in camel case.




API




API can refer to how applications talk to eachother and also a language documentation.




Basic commands




mkdir foldername




touch filename




rm filename or foldername




cd ..




String interpolation




name = "Mo"

Puts "Hello #{name}"




Symbols




Ruby symbols are created by placing a colon before a word.




Symbols are used like a string but symbols aren't intended to printing it out on the screen nor to change it.




Numbers




Numbers have multiple forms as in an integer and as in a float.




nil




nil is a way to express nothingness.

It can also mean completely empty and not any speech type.




Boolean language 




True or false 




Equality comparison 




==




4 == 4

true




Type conversion




12.to_i




Conversion method are a way to convert one basic type to another.




Data structure(grouping of data)




Arrays and hashes




Arrays




An array is used to organize information into an ordered list.




The list can be made up of any data type.




Arrays are denoted with square brackets separated by commas.




[1, 2, 3]




Each element in an array can be accessed through an index.




[1, 2, 3][0]




Hashes 




Hashes are a set of key value pairs.




The key of a hash is usually denoted with a colon.




{:Kawahara=>"Ruby", :Komatsu=>"JS"}




We can retrieve the value by referring the key.




{:Kawahara=>"Ruby", :Komatsu=>"JS"}[:Kawahara]







Strings




Puts "Hello"




Puts "Hello" + "World"




Numbers




Puts 1+1




Variable




name = "Ichiro"




Conversions




var1 = 2

var2 = "3"

var1.to_s + var2




gets




puts means output string whereas gets mean to retrieve strings




The each method




beasts = ["Munger", "Taleb", "Miller"]




beasts.each do |beast|

     puts "All hail " + beast

end




//All hail Munger

//All hail Taleb

//All hail Miller




The word within the vertical lines is the variable that is feeded into the each method for it to iterate within the objects in the array. 




beasts is the array object and the each method is the action that is given to the array object. 




For each object in beasts, assign the variable beast onto it and do the block of code below until there are no more objects left; end.




A hash is a data structure that organizes data in a key-value pair style. 




It is also referred to as a dictionary or an associative array.













Ruby has two main concepts to know about



1.things(objects)
2.action you tell the things to do(method)




The object is on the left and the method is on the right. Another object is returned after the method is used.




e.g.




Numbers




5.next




//6




5 is the object and .next is the method which tells what action to take.




You can chain methods together:




5.7.round.next




//7




5.7 is rounded up to 6 and the next method turns it into 7




Strings




"Hello".length




//5




We use strings when we have texts we want to work with. Texts can be letters, numbers and symbols.




Class




There are different types of objects aka class.




2.3 has a class float.

2 is of the class fixnum.

strings are of the class string.




Instance




Every object is an instance of a class.




2.3 is an instance of a float class.

2 is an instance of a fixnum.

strings are of the instance of class string.




If there was a person class, there could be instances called Nishikawa, Asakura, Ueda.




You can always see what class an object is using the class method.




Arguments




"hi".concat"guy"




//higuy




string concatenation 




"zig" + "zag"




"ohmy".concat("gosh".upcase())




//ohmyGOSH




Arrays




Sometimes we want to create a collection of objects.




[2,4,6,8]




range




(1...10)




Variable




Variables store objects.




name = "itoh" 




In the above context, name is the variable and the variable stores an object.




Variables are lower cases since classes are upper cases. 




Use an underscore when separating words.







#{} string interpolation can be done only within double quotation.




gets is a Ruby  takes the most recent user input and chomp removes anything extra like spaces.




Everything is an object including strings and integers arrays and everything.




https://rubymonk.com/learning/books/1-ruby-primer/chapters/6-objects/lessons/35-introduction-to-objects




To make things happen in ruby, one puts oneself into the shoes of an object and talks to other objects to make them do stuff.




Talking to objects




One object interacts with another object using so called methods, one object calls or invokes a method of another object.




2.even? 




invoking a method on an object inevitably generates a response which is also an object.




When talking to an object through a method, you can provide additional info through what is called an argument.




The word argument makes sense as a method is the communication path between objects.




['rock','paper','scissors'].index('paper')




index is the method and paper is the argument. You can pass in more arguments by using commas.




234.class 




.class finds out what class the object is. A string comes from a class string.




http://www.darrencoxall.com/ruby/everything-is-an-object/







Computers are way dumber than we are so we have to give them consume directions and that is the hard part.




There is no implied communication towards the computer and giving instructions is so hard that robots aren't making sandwiches for us yet.




Japanese people are not good at programming because communication is implied a lot and not explicit as other countries.




Programming is all about telling a computer how to do something.




It is important to break down a problem into pieces from a point of what a computer can do.




To tell your computer language how to do something, you have to use a programming language.




A program is not like a bridge which its a one time build but something to be grown. Thus, it is important to use DRY code so that changes later will save you a lot of time.




Always keep in mind that a program will change and you want to make that change easy so that time can be saved.




puts 1-2

puts 'I like ' + 'programming.'

puts 'hello' * 2 

puts 'you\'re good'




\ is used to escape the apostrophe and the backslash itself.




Variables and assignment 




Instead of having to type the same thing over again which goes against DRY, we can store a value to a variable and use it over again.




This process is called assignment and we give a variable a name.




name = 'mo'

puts 'my name is ' + name 




name = 'rome'

puts 'my name is ' + name + '.'




gets method




the get method retrieves only strings that is inputted from the user.




All strings are instances of the string class. 




double quotes allow escape sequence but singe quotes do not. What goes inside the #{} isn't just variables but other valid code can be evaluated and inserted into that location.




A single quotation does not support string interpolation.




'Ruby' + 'Monk' 




each is used to loop through an array or hash. 




symbols are sort of a name not a string.




symbols are usually used for hash names or to refer a method name. Symbols are better as the key in a hash because it is immutable, takes up less memory thus, is faster.




Round 2




Separate contents so that learners can learn only one concept at a time.




Basic contents can be taught individually from each other even if the concepts are basic concepts and complicated concepts that are related to each other.




There are many ways to do one thing but it is important to teach only one thing as it leads to less confusion and programmers become more creative to solve a problem using primitive problem solving ways.




There aren`t robots making sandwiches because describing how to make a sandwich to a computer is hard. Tasks that are easy to describe but hard to do for slow creatures like human can be sufficient for a computer to do.




Programming is telling your computer how to do something.




Large tasks must be broken down into smaller tasks.




You need to know what the computer can do to figure out how to break down a problem into smaller tasks which the computer can accomplish. 




So you will learn what a computer can do, basic stuffs first, then create a task that you can break it down using those basic tasks. 




To tell your computer how to do something, you must use a programming language. A programming language is similar to human language as it is made up of basic elements and we combine them to create meaning. 




Ruby program tends to be short comparing to other programming languages. 




A program is always growing and changing as they are refactored and rewritten. Because of this, code has to be written with change in mind.




The first and most basic rule for good programming is to not repeat code(DRY). Make the program flexible so that when that day of change comes, it will be easy on you.




Numbers




puts simply writes on the screen whatever comes after it. Puts stands for put strings. 




puts 1 + 2




Strings




groups of letters in a program are called strings(beads with letters being strung together). 




puts 'hello'




puts 'Hey,' + ' girl.'




puts 1 + 2

 //3

puts '1' + '2' 

//12

puts '1 + 2' 

//1 + 2

puts 2*5 

//22222

puts 'You\'re swell!'




Variables and assignment




So far, when we puts a number or a string out, we have to type in the same thing twice. Variables allow you to store values to be recalled better. It may make the code longer at first sight, but it is much prettier.




string = "hi"

puts string




We can reassign what a variable holds as it varies, so we call it a variable.




Variables can point to other stuff not just strings.




Variables can't point to other variables but actually points to the value within that variable.




var1 = 8

var2 = var 1




Conversion




Use .to_s to convert an object into a string.




var1 = 2

var2 = '3'

puts var1.to_s + var2

// 25




gets method




gets stands for get string




chomp method




.chomp chomp a off blank spaces and Enter after a gets




puts 'Who are u'

name = gets

puts 'Yo,' + name




Methods




Methods are things that do stuff. They are the verbs of an object.




Every method is being done by an object even if it doesn't have a dot as the prefix.




== stands for "Are these equal?"




Branching




puts 'Whats your name'

name = gets.chomp

puts 'Hi' + name




if name == 'Asakura'

     puts 'sup'

end




// Whats your name

// Asakura

// Hi Asakura

// sup




IF what comes after the if is true, we run the code. If not, we don`t run the code.




Chris Pine uses an indentation of 2 spaces.




puts 'Who r u'

name = gets.chomp

puts 'Hello,' + name




if name == 'Nishikawa'

     puts 'haha'

else

     puts 'waddup'

end




Branching is like coming to a fork, a split in the code.




You can have branches that have branches. 




Use indentation to make it easier to keep track of the branching. 




Write down the end when you write if so that you don't forget, as well as else. 




Looping




Often, you'll want your computer to do the same thing over and over again; looping is what computers are meant to be good at anyways. 




When you tell your computer to repeat something, you also need to tell it when to stop or it will keep on looping forever.







Arrays




names = ['nishikawa', 'ooshima', 'asakura']




puts names = [0]




counting of the index starts at 0. 




nil is ruby's way of saying nothing, not any other object. 




each method




each allows us to do something to each object the array points to. 




bros = ['mo', 'rome']




bros.each do |bro|

     puts 'What up' + bro

end




For each object in bros, point the variable bro to the object, and do everything until you come to the end. 




do and end is used to specify blocks of code.




This is what I want the each method to do(puts what up) for the objects in the array. 




The vertical bar is used to let the each method know which variable to use to feed in the objects of the array. 




each is similar to the for and while loop but it is different in that each is a method but for and while is not. Methods like each that act like loops are called "iterators."


