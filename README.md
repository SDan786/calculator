# calculator

no_1 = int(input("Enter first number: "))
no_2 = int(input("Enter second number: "))

operation = input("Enter the operation you want to do (+ ,-, x ,/ , % ,// ,**): ")

if operation == "+":
       print(no_1 + no_2)
       no_2 = no_1 + no_2
elif operation == "-":
       print(no_1 - no_2)
       no_2 = no_1 - no_2
elif operation == "x" :
       print (no_1 * no_2)
       no_2 = no_1 * no_2
elif operation == "/" :
       print (no_1 / no_2)
       no_2 = no_1 / no_2
elif operation == "%" :
       print (no_1 % no_2)
       no_2 = no_1 % no_2
elif operation == "//" :
       print (no_1 // no_2)
       no_2 = no_1 // no_2
elif operation == "**"   :
       print (no_1 ** no_2)
       no_2 = no_1 ** no_2
else :
       print("Invalid operation")

continue_calculation = input("Do you want to continue calculation with the result? (yes/no): ").lower()
while continue_calculation == "yes":
       no = int(input("Enter next number: "))
       operation = input("Enter the operation you want to do (+ ,-, x ,/ , % ,// ,**): ")
    
  if operation == "+":
              print(no + no_2)
  elif operation == "-":
              print(no - no_2)
  elif operation == "x" :
              print (no * no_2)       
  elif operation == "/" :
              print (no / no_2)
  elif operation == "%" :
              print (no % no_2)            
  elif operation == "//" :
              print (no // no_2)
  elif operation == "**"   :
              print (no ** no_2)
  else :
             print("Invalid operation")

       
       
  continue_calculation = input("Do you want to continue calculation with the result? (yes/no): ").lower()      
