# python-inheritance
class Parent :
    #def __init__(self,name):
     #   self.name=name
    def login(self):
        print("logged in")
    def logout(self):
        print("logged out")
class Child(Parent):
    def play(self):
        print("playing")
s1=Child()
s1.login()
s1.logout()
s2=Parent()
s1.play()
