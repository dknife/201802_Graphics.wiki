``` python

# print message
print("python test")

# variables
a = 1
b = 1.1
c = a + b
print(a, "+" , b, "=", c)

# array
arr = [1,2,3,4,5];

print(arr[0])
print(arr[2])




# if-else
a = 7
b = 9

if(a>b) :
    print(a)
else :
    print(b)


for i in range(0,10) : # range(a,b) : a는 포함, b는 포함하지 않는 범위
    print(i)


sum = 0
arr.append(10)
arr.append(20)
for i in range(0, len(arr)) :
    sum += arr[i]

print("sum = ", sum)


def add(a, b) :
    return a + b

c = add(a,b)
print(a, b, c);

def operation(a,b) :
    return a+b, a-b, a*b, a/b

print(operation(3,2))


a,b,c,d = operation(3,7)
print(a)
print(b)
print(c)
print(d)



```

```
python test
1 + 1.1 = 2.1
1
3
9
0
1
2
3
4
5
6
7
8
9
sum =  45
7 9 16
(5, 1, 6, 1.5)
10
-4
21
0.42857142857142855
```