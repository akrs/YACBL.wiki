Welcome to the YACBL wiki!

# Primitive Types
* bool
* int
* uint
* float
* tuples

# Variable Declaration and Assignment 
x : int
x := 5
x : int = 5
x : String 
x, y : String

# Functions
* Are first class objects
* Do not have properties
* foo : func = () -> void
* foo : func = (x : int) is logically equivalent to foo : func = (x : int) -> void (but the latter is best practice)
* foo : func = (x : int) -> uint 

# Loops
* YACBL allows for both of the following for loops
for (x := 0; x < n; x++)
for (lego in legos)
while (true)

# Objects
    Student : Obj {
        read-only id : String
        public age : uint
        public name : String where {
            return !name.equals("")
        }
        private middleName : String

        private something : func = (other : String) -> void {
      
        }
    
        public somethingElse : func = (other : String) -> void {
        
        }

    }