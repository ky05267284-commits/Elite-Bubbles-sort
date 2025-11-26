# Elite-Bubbles-sort
t

#dat item list 
nlist = [3, 1, 7, 4, 0, 12, 43]

print(nlist)

n = len(nlist)-1

index = 0

swapped = True

while(swapped):

    swapped = False
    for index in range(0, n):               #use a definite FOR loop to creat a single pass
        if (nlist[index] > nlist[index+1]): #if value is greater than second value
            temp = nlist[index]             #swaping the first item and the second item 
            nlist[index] = nlist[index+1]
            nlist[index+1] = temp
    n = n - 1
            

    print(nlist)
