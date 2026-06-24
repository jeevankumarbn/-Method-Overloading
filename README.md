class Calculator:
    def multiply(self , a ,b , c=1):
        print(a*b*c)

c = Calculator()
c.multiply(2,5)
c.multiply(2,5,6)
