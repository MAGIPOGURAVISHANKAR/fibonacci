# fibonacci
def fibonacci(n):     if n==0:         return0     if n==1:         return1     total=fibonacci(n-1)+fibonacci(n-2)     return total n=int(input()) print(fact(n))
