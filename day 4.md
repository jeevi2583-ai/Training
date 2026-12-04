**#Count the Number of Digits**

num = abs(int(input()))

count = 0

if num ==0:

&#x20; print("1")

else:

&#x20; while num>0:

&#x20;   num = num//10

&#x20;   count += 1

&#x20; print(count)



**#Sum of Even and Odd Digits**

num=abs(int(input()))

oddsum=evensum=0

while num>0 :

&#x20; digit=num%10

&#x20; if digit%2==0 :

&#x20;   evensum+=digit

&#x20; else :

&#x20;   oddsum+=digit

&#x20; num=num//10

&#x20; 

print(f"Sum of even digits={evensum}")

print(f"Sum of odd digits={oddsum}")



**#Find the Smallest Digit**



num = abs(int(input()))

smallest=9

while num>0 :

&#x20; digit=num%10

&#x20; if digit < smallest:

&#x20;    smallest = digit

&#x20; num //=10

print(smallest)



**#Find the Second Largest Digit**

N=abs(int(input()))

large=seclarge=-1

if N==0:

&#x20; print("-1")

else:

&#x20; while N>0:

&#x20;   digit=N%10

&#x20;   if digit>large:

&#x20;     seclarge=large

&#x20;     large=digit

&#x20;   elif digit<large and digit>seclarge:

&#x20;     seclarge=digit

&#x20;   N=N//10

&#x20;

&#x20; print(seclarge)



**#Reverse Number**

num=int(input())

sign=1

if num<0 :

&#x20; sign=-1

num=abs(num)



rev=0

while num>0 :

&#x20; digit=num%10

&#x20; rev=rev\*10+digit

&#x20; num=num//10

&#x20; 

print(rev\*sign)

**#Palindrome Integer**

num=int(input())

temp=num

rev=0

while num>0 :

&#x20; digit=num%10

&#x20; rev=rev\*10+digit

&#x20; num=num//10

&#x20; 

print("YES" if temp==rev else "NO")



**#Armstrong Number**

n = int(input())

temp = n

power = len(str(n))

total = 0

while temp > 0:

&#x20;   digit = temp % 10

&#x20;   total += digit \*\* power

&#x20;   temp //= 10

if total == n:

&#x20;   print("Armstrong Number")

else:

&#x20;   print("Not Armstrong Number")



**#Factor Count**

n = int(input())

count = 0

for i in range(1, n + 1):

&#x20;   if n % i == 0:

&#x20;       count += 1

print(count)



**#Prime Check**

n=int(input())

if n<=1:

&#x20; print("Not Prime Number")

else:

&#x20; for x in range(2,(n//2)+1):

&#x20;   if n%x==0:

&#x20;      print("Not Prime Number")

&#x20;      break

&#x20; else :

&#x20;   print("Prime Number")



**#Find the GCD**

n1,n2=map(int,input().split())

gcd=0

for i in range(1,min(n1,n2)+1):

&#x20; if n1%i==0 and n2%i==0:

&#x20;   gcd=i

&#x20; 

print(gcd)



**#Digit Factorials**

num=int(input())

if num==0:

&#x20;  print("1")

else:

&#x20;  

&#x20;  sum\_num=0

&#x20;  while num>0:

&#x20;    digit=num%10

&#x20;    fact=1

&#x20;    for i in range(1,digit+1):

&#x20;          fact=fact\*i

&#x20;    sum\_num=sum\_num+fact

&#x20;    num=num//10

&#x20;  print(sum\_num)

