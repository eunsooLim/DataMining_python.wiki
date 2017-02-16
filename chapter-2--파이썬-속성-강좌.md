# 2장의 개념
파이썬의 기본적인 부분들 짚고 넘어가기 
# Python Tip
 * 파이썬 2.7 에서는 정수나눗셈을 기본으로 사용하기 때문에 소숫점을 표현하고 싶을 때에는 from __future__ import division 을 넣어주어야 한다. 
    
 * dictionary 에 in 을 사용하여 키의 존재여부를 확인 할 수 있다.(defaultdict으로 초기화 해도 잘 작동)
 * dictionary 에 get 메서드를 이용하면 입력한 키가 없어도 에러를 반환하지 않고 기본값 반환
 * Counter 는 연속된 값을 defaultdict()와 유사한 객체로 변환해주며, key와 value의 빈도를 연결시켜 준다.
       
       most_common()은 인자의 갯수만큼 빈도수가 가장 높은 순으로 정렬된 형태를 반환한다.
 * python에서의 null값은 None으로 표현한다. 
 * 리스트의 정렬은 기본적으로 오름차순이다.내림차순을 원하면 reverse=True를 추가해주면 된다.
         
         예:x=sorted([-3,-11,-5,-1],key=abs,reverse=True) >> 결과 : -11,-5,-3,-1
         y=sorted(word_counts.items(),key=lambda(word,count):count,reverse=True)
         
 * random 모듈 이용
        
        random.random() # 0과 1 사이의 난수발생
        random.randrange(3,6) #3~6 사이의 난수 발생
        random.shuffle(list) #리스트에서 임의의 항목 선택
        random.sample(list) #리스트에서 중복이 허용되지 않는 임의의 표본 생성