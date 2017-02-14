Welcome to the DataMining_python wiki!

# Python Tip
## -1.*  for문을 일렬로 나열하고 if를 넣어서 한 줄에 리스트를 만드는 경우 
## -2.*  all() 함수는 ()안에 있는 값들이 모두 참이여만 true 반환 ,(any는 하나라도 참이면 참)
 ### 
list1=['a','b','c','d']
###  list2=[1,2,3,4,5]
###  print all((a,b) for a in list1 for b in list2 if  a=='a' and b != 3)
###  >> True ([('a', 1), ('a', 2), ('a', 4), ('a', 5)] all 대신 []으로 감쌌을 경우 결과 값)
## -3.* Counter()는 ()안에 있는 원소들의 중복 갯수를 세어 딕셔너리 형태로 반환 
 ### 
from collections import Counter
###  dic={'aa':[1,2,1,1,4],"bb":[2,1,1,1,1,6,6,6,32]}
###  print Counter(dic['aa'])
###  >> Counter({1: 3, 2: 1, 4: 1})