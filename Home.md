Welcome to the ALATORRE wiki!
#Question 1 -> Given two numbers num1 and num2, calculate and return the result from the following equation:
answer = The remainder of num1 divided by num2
#Solution-->

def q1 (num1, num2):
    #print(num1)
    #print(num2)
    return num1 % num2

#print((q1(5, 3)))


Que 2 --Complete the function below that accepts a username in the following format: first.m.last## and returns the user's name in the following format: Last, First, M
NOTE: Make sure to match the capitalization applied to each portion of the name
 Example: 
q2('john.h.smith10')
Returns: 'Smith, John, H'
Solu-->
def q2(username):
    #print(username)

#split string apart
    split_strng = username.split('.')
    #print(split_strng)
    fname = split_strng[0].capitalize()
    #print(fname)
    lname = split_strng[2].capitalize()
    lname2 = lname[0:-2]
    #print(lname2)
    
    #print(lname)
    mname = split_strng[1].capitalize()
    #print(mname)

    
    # return format: Last, First, M
    print(f'{lname2}, {fname}, {mname}')

q2('john.h.smith10')

OR

def q2(username):
    #print(username)

#split string apart
    replace_strng = username.replace(',', '.')
    split_strng = replace_strng.split('.')
    #print(split_strng)
    fname = split_strng[0].capitalize()
    #print(fname)
    lname = split_strng[2].capitalize()
    lname2 = lname[0:-2]
    #print(lname2)
    
    #print(lname)
    mname = split_strng[1].capitalize()
    #print(mname)

    
    # return format: Last, First, M
    print(f'{lname2}, {fname}, {mname}')

q2('john,h.smith10')

Ques 3---Return the well-known ports as a list of integers.
Ports 0 through 1023 are considered well-known.
Solu---
def q2():

    q1= list (range(0, 1024))
    print(q1)
    

q2()



Ques 4---Given an integer, return a string of the number spelled out as a word in all lowercase. The only possible integers that can be tested are: 10, 20, 30, 40.
Example:
q4(20)
Should return:
twenty

Solution---
def q4(number):
    #print(number)
    if number == 10:
         return "ten"
    #print(number)

    if number == 20:
         return "twenty"
    #print(number)

    if number == 30:
         return "thirty"
    #print(number)
     
    if number == 40:
         return "forty"
    #print(number)



q4()


Question 5 --Read a string from the user and return the integer conversion of it. Ensure the conversion is successful by removing any non-numeric characters. You may assume that the input will contain at least 1 numeric character. For example, calling q5('he3llo0') would return 30.
Solution---
def q5():
    #Read a string from the user
    user = input()
    store_strng = ''
    
    #print(user)
    for each_letter in user:
        #print(each_letter)
        if each_letter.isdigit():
            store_strng= store_strng + each_letter
        #print(user1)
    
    #return the int conv
    return int(store_strng)

Que 6---Create a domain name generator function that takes a company name as a parameter. The function should return a list of domain names in the following format: www.{company_name}.com, www.{company_name}.net, and www.{company_name}.org, in that order.
For example, by calling q6('stone')
returns ['[www.stone.com](http://www.stone.com/)', '[www.stone.net](http://www.stone.net/)', '[www.stone.org](http://www.stone.org/)'].
Solu-
def q6(company_name):
    #print(company_name)
    domain1 = f'www.{company_name}.com'
    domain2 = f'www.{company_name}.net'
    domain3 = f'www.{company_name}.org'

    list_of_domains = [domain1, domain2, domain3]
    # return a list of domains
    return list_of_domains

Question 7 ---Copy the contents of the file whose filename is given in infile to the file whose name is given in outfile. Overwrite outfile if it already exists.
infile will use users.txt as a source file of contents to copy into outfile
Solution-
def q7(infile,outfile):
    with open(infile) as input1 , open (outfile, 'w') as outfile:
        copy = input1.read()
        outfile.write(copy)

Ques 8 — Given a string representing coordinates separated by a comma, print the coordinates in the following format: Longitude:{x}, Latitude:{y}
For example, calling:
q8('33.408849,-82.135042')
should print:
Longitude:33.408849, Latitude:-82.135042
Solution--
def q8(coordinates):
    lst_cod = coordinates.split(',')
    Long= lst_cod[0]
    Lat = lst_cod[1]
    print(f'Longitude:{Long}, Latitude:{Lat}')

Question 9 ---Given a string, return a dictionary whose keys are the set of unique characters within the string and whose values are the count of occurances of each character.
For example, if given 'hello', the returned dictionary should be { 'l':2, 'h':1, 'e':1, 'o':1 }
collections.Counter has been disabled for this function.
Solution -
def q1(strng):
    char_dict = {}
    for char in strng:
        if char in char_dict:
            char_dict[char] += 1
        else:
            char_dict[char] = 1
    return char_dict


Que10 ---Return a tuple consisting of the following two lists in the order identified :
the original list provided in lst
lst in reverse order
Example:
q1(['one', 'two', 'three', 'four'])
The returned tuple would be:
(['one', 'two', 'three', 'four'], ['four', 'three', 'two', 'one'])
Solu--
def q1(lst):
    return (lst, lst[::-1])


QUes 11---Write the function dict_ports that accepts a dictionary where the keys are protocol names and the values are port numbers. Iterate through the keys and values and print a formatted string at the end of each iteration. The formatted string should follow the format of "Port: ___ is associated with ___" where the blanks are filled with the appropriate key or value.
Example:
dict_ports({'SSH' : 22})
Prints:  
Port: 22 is associated with SSH
Example2:
dict_ports({'SSH':22, 'SMTP':25})
Prints:   
Port: 22 is associated with SSH
Port: 25 is associated with SMTP
Solution---
#11
def dict_ports(ports):
    for protocol, port in ports.items():
        print(f"Port: {port} is associated with 



Question 12---Return the sum of all arguments (both positional and keyword). You may assume the values of all arguments are integers.
Example:
q1(10, 20, 30, a = 5, b = 9, c = 20)
Should return:   94
Answer:(penalty regime: 0 %)
Solution --
#12
def q1(*args, **kwargs):
    return sum(args) + sum(kwargs.values())

Question 13---Create a class with specific functions
Create a class named Car.
Car instances should store the current speed of the Car.
An additional function getspeed should return the current speed.
Function speedup should increase speed by 1
Function slowdown should decrease speed by 1
Function stop should set the speed to 0
The class should also respond to a conversion to string by returning the string 'Current speed: ' followed by the current speed.
Solu--
#13
class Car:
    def __init__(self):
        self.speed = 0

    def __str__(self):
        return 'Current speed: {}'.format(self.speed)

    def speedup(self):
        self.speed += 1

    def slowdown(self):
        if self.speed > 0:
            self.speed -= 1
        else:
            print('The balloon is at ground level.')

    def stop(self):
        self.speed = 0

    def setaltitude(self,newaltitude):
        if newaltitude >= 0:
            self.speed = newaltitude

    def getspeed(self):
        return self.speed


Questio 14 ---Using the function dict_add, pass in a first name and last name as parameters. The first name is the key and the last name is the value. Add the name to the dictionary MMPR. Then create a sorted list of the values and print the sorted list. 
 
Example: 
 
dict_add("Tommy", "Oliver")
 
Output: 
['Cranston', 'Hart', 'Kwan', 'Oliver', 'Scott', 'Taylor']
Solution---
#14
def dict_add(fname, lname):
    MMPR = {'Jason':'Scott', 'Billy':'Cranston', 'Zack':'Taylor', 'Kimberly':'Hart', 'Trini':'Kwan'}
    # Add the new name to the dictionary
    MMPR[fname] = lname
    # Create a sorted list of the dictionary values (last names)
    sorted_list = sorted(MMPR.values())
    # Print the sorted list
    print(sorted_list)
...#Question 1 -> Given two numbers num1 and num2, calculate and return the result from the following equation:
answer = The remainder of num1 divided by num2
#Solution-->

def q1 (num1, num2):
    #print(num1)
    #print(num2)
    return num1 % num2

#print((q1(5, 3)))


Que 2 --Complete the function below that accepts a username in the following format: first.m.last## and returns the user's name in the following format: Last, First, M
NOTE: Make sure to match the capitalization applied to each portion of the name
 Example: 
q2('john.h.smith10')
Returns: 'Smith, John, H'
Solu-->
def q2(username):
    #print(username)

#split string apart
    split_strng = username.split('.')
    #print(split_strng)
    fname = split_strng[0].capitalize()
    #print(fname)
    lname = split_strng[2].capitalize()
    lname2 = lname[0:-2]
    #print(lname2)
    
    #print(lname)
    mname = split_strng[1].capitalize()
    #print(mname)

    
    # return format: Last, First, M
    print(f'{lname2}, {fname}, {mname}')

q2('john.h.smith10')

OR

def q2(username):
    #print(username)

#split string apart
    replace_strng = username.replace(',', '.')
    split_strng = replace_strng.split('.')
    #print(split_strng)
    fname = split_strng[0].capitalize()
    #print(fname)
    lname = split_strng[2].capitalize()
    lname2 = lname[0:-2]
    #print(lname2)
    
    #print(lname)
    mname = split_strng[1].capitalize()
    #print(mname)

    
    # return format: Last, First, M
    print(f'{lname2}, {fname}, {mname}')

q2('john,h.smith10')

Ques 3---Return the well-known ports as a list of integers.
Ports 0 through 1023 are considered well-known.
Solu---
def q2():

    q1= list (range(0, 1024))
    print(q1)
    

q2()



Ques 4---Given an integer, return a string of the number spelled out as a word in all lowercase. The only possible integers that can be tested are: 10, 20, 30, 40.
Example:
q4(20)
Should return:
twenty

Solution---
def q4(number):
    #print(number)
    if number == 10:
         return "ten"
    #print(number)

    if number == 20:
         return "twenty"
    #print(number)

    if number == 30:
         return "thirty"
    #print(number)
     
    if number == 40:
         return "forty"
    #print(number)



q4()


Question 5 --Read a string from the user and return the integer conversion of it. Ensure the conversion is successful by removing any non-numeric characters. You may assume that the input will contain at least 1 numeric character. For example, calling q5('he3llo0') would return 30.
Solution---
def q5():
    #Read a string from the user
    user = input()
    store_strng = ''
    
    #print(user)
    for each_letter in user:
        #print(each_letter)
        if each_letter.isdigit():
            store_strng= store_strng + each_letter
        #print(user1)
    
    #return the int conv
    return int(store_strng)

Que 6---Create a domain name generator function that takes a company name as a parameter. The function should return a list of domain names in the following format: www.{company_name}.com, www.{company_name}.net, and www.{company_name}.org, in that order.
For example, by calling q6('stone')
returns ['[www.stone.com](http://www.stone.com/)', '[www.stone.net](http://www.stone.net/)', '[www.stone.org](http://www.stone.org/)'].
Solu-
def q6(company_name):
    #print(company_name)
    domain1 = f'www.{company_name}.com'
    domain2 = f'www.{company_name}.net'
    domain3 = f'www.{company_name}.org'

    list_of_domains = [domain1, domain2, domain3]
    # return a list of domains
    return list_of_domains

Question 7 ---Copy the contents of the file whose filename is given in infile to the file whose name is given in outfile. Overwrite outfile if it already exists.
infile will use users.txt as a source file of contents to copy into outfile
Solution-
def q7(infile,outfile):
    with open(infile) as input1 , open (outfile, 'w') as outfile:
        copy = input1.read()
        outfile.write(copy)

Ques 8 — Given a string representing coordinates separated by a comma, print the coordinates in the following format: Longitude:{x}, Latitude:{y}
For example, calling:
q8('33.408849,-82.135042')
should print:
Longitude:33.408849, Latitude:-82.135042
Solution--
def q8(coordinates):
    lst_cod = coordinates.split(',')
    Long= lst_cod[0]
    Lat = lst_cod[1]
    print(f'Longitude:{Long}, Latitude:{Lat}')

Question 9 ---Given a string, return a dictionary whose keys are the set of unique characters within the string and whose values are the count of occurances of each character.
For example, if given 'hello', the returned dictionary should be { 'l':2, 'h':1, 'e':1, 'o':1 }
collections.Counter has been disabled for this function.
Solution -
def q1(strng):
    char_dict = {}
    for char in strng:
        if char in char_dict:
            char_dict[char] += 1
        else:
            char_dict[char] = 1
    return char_dict


Que10 ---Return a tuple consisting of the following two lists in the order identified :
the original list provided in lst
lst in reverse order
Example:
q1(['one', 'two', 'three', 'four'])
The returned tuple would be:
(['one', 'two', 'three', 'four'], ['four', 'three', 'two', 'one'])
Solu--
def q1(lst):
    return (lst, lst[::-1])


QUes 11---Write the function dict_ports that accepts a dictionary where the keys are protocol names and the values are port numbers. Iterate through the keys and values and print a formatted string at the end of each iteration. The formatted string should follow the format of "Port: ___ is associated with ___" where the blanks are filled with the appropriate key or value.
Example:
dict_ports({'SSH' : 22})
Prints:  
Port: 22 is associated with SSH
Example2:
dict_ports({'SSH':22, 'SMTP':25})
Prints:   
Port: 22 is associated with SSH
Port: 25 is associated with SMTP
Solution---
#11
def dict_ports(ports):
    for protocol, port in ports.items():
        print(f"Port: {port} is associated with 



Question 12---Return the sum of all arguments (both positional and keyword). You may assume the values of all arguments are integers.
Example:
q1(10, 20, 30, a = 5, b = 9, c = 20)
Should return:   94
Answer:(penalty regime: 0 %)
Solution --
#12
def q1(*args, **kwargs):
    return sum(args) + sum(kwargs.values())

Question 13---Create a class with specific functions
Create a class named Car.
Car instances should store the current speed of the Car.
An additional function getspeed should return the current speed.
Function speedup should increase speed by 1
Function slowdown should decrease speed by 1
Function stop should set the speed to 0
The class should also respond to a conversion to string by returning the string 'Current speed: ' followed by the current speed.
Solu--
#13
class Car:
    def __init__(self):
        self.speed = 0

    def __str__(self):
        return 'Current speed: {}'.format(self.speed)

    def speedup(self):
        self.speed += 1

    def slowdown(self):
        if self.speed > 0:
            self.speed -= 1
        else:
            print('The balloon is at ground level.')

    def stop(self):
        self.speed = 0

    def setaltitude(self,newaltitude):
        if newaltitude >= 0:
            self.speed = newaltitude

    def getspeed(self):
        return self.speed


Questio 14 ---Using the function dict_add, pass in a first name and last name as parameters. The first name is the key and the last name is the value. Add the name to the dictionary MMPR. Then create a sorted list of the values and print the sorted list. 
 
Example: 
 
dict_add("Tommy", "Oliver")
 
Output: 
['Cranston', 'Hart', 'Kwan', 'Oliver', 'Scott', 'Taylor']
Solution---
#14
def dict_add(fname, lname):
    MMPR = {'Jason':'Scott', 'Billy':'Cranston', 'Zack':'Taylor', 'Kimberly':'Hart', 'Trini':'Kwan'}
    # Add the new name to the dictionary
    MMPR[fname] = lname
    # Create a sorted list of the dictionary values (last names)
    sorted_list = sorted(MMPR.values())
    # Print the sorted list
    print(sorted_list)
...