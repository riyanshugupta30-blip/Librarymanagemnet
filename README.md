# Librarymanagement
In this code  i have first make a class name library and then create a main function which take input  from the user to display. add,delete book and also it inputs from the user to lend book and return book. in this libarary the by difault library name is harry and all name of books


class Library:
    def __init__(self,list,name):
        self.booklist=list
        self.name=name
        self.lendDict={}
        
    def displayBooks(self):
        print(f"we have following books in our library:{self.name}")
        for book in self.booklist:
            print(book)

    def lendBook(self,user,book):
        if book not in self.lendDict.keys():
            self.lendDict.update({book:user})
            print("lender-Book database has been updated. You can take the book now")
        else:
            print(f"Book is already being used by {self.lendDict[book]}")

    def addBook(self,book):
        self.booklist.append(book)
        print("Book has been added to the book list")

    def returnBook(self,book):
        self.lendDict.pop(book)

if __name__=='__main__':
    harry=Library(['python','rich dad poor dad','harry porter','c++ basics','Algorithm by CLRS'],
                  "codewithharry")
    while(True):
        print(f"welcome to the  {harry.name} library. Enter your choice to contineu")
        print("1. Display Books")
        print("2.lend a Book")
        print("3.Add a Book")
        print("4.Return a book")
        user_choice=input()
        if user_choice not in ['1','2','3','4']:
            print("Plese choose valid option")
            continue
        else:
            user_choice=int(user_choice)

    
        if user_choice==1:
            harry.displayBooks()
        elif user_choice==2:
            book=input("Enter the book you  want to lend:")
            user=input("Enter your name")
            harry.lendBook(user,book)
        elif user_choice==3:
            book=input("Enter the name of the book you want add")
            harry.addBook(book)
        elif user_choice ==4:
            book=input("Enter the name of the book you want return")
            harry.returnBook(book)
        else:
            print("Not a valid option")

        print("press q to quir and c to continue")
        user_choice2=""
        while(user_choice2!="c" and user_choice2!="q"):

            user_choice2=input()
            if user_choice2=="q":
                exit()
            elif user_choice2=="c":
                continue
