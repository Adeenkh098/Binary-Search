list=[]
n= int(input("enter the elment no: "))
for i in range(n):
    element=int(input("enter element: "))
    list.append(element)
print(list)
account_id=int(input("enter the account id: "))
list.sort()
print(list)
left=0
right=len(list)-1
while(left<=right):
    mid=(left+right)//2
    if(list[mid]==account_id):
        print(account_id,"is found at mid index ",mid)
        break
    elif(list[mid]<account_id):
       left=mid+1
    elif(list[mid]>account_id):
        rigth=mid-1
    elif(mid==account_id):
        print("Element found ",element)
    else:
        print(account_id,"not found")
