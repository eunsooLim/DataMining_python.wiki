# 3장의 개념
간단한 데이터를 통해 시각화를 해보는 실습

그래프 속에 그래프를 그리거나 복잡한 구조의 그래프 생성,인터랙티브한 시각화는 나중에...
# Python Tip
 * matplotlib 기본
        
        import matplotlib.pyplot as plt
        plt.title() #그래프 제목 설정
        plt.xlabel() #x축 이름 
        plt.ylabel() #y축 이름
        plt.show()  #그래프 나타내기
        plt.savefig() #그래프 저장하기
        
 * 그래프 종류
    * **선그래프** - 어떤 경향을 보여줄 때 유용
        
            plt.plot(years, gdp, color='green', marker='o', linestyle='solid')
            marker='^'등 다양함
    * **막대그래프**- 이산적인 항목들에 대한 변화를 보여줄 때 사용 
    
            막대너비의 기본값은 0.8으로 막대가 가운데로 올 수 있도록 다양하게 조절하면 된다. 
            plt.bar(x,y,막대너비)
                      
    * **산점도**- 두 변수간의 연관 관계를 보여주는 것에 적합 
    
            plt.scatter(x,y)
            #각 포인트에 레이블을 설정하고 일정 정도 떨어져있게 함
            for label, friend_count, minute_count in zip(labels, friends, minutes):
                plt.annotate(label,
                xy=(friend_count, minute_count),
                xytext=(5, -5),
                textcoords='offset points')
    * **히스토그램**- 정해진 구간에 해단되는 항목의 개수를 보여주고 값의 분포를 관찰 

            예: grades = [83,95,91,87,70,0,85,82,100,67,73,77,0]
            decile = lambda grade: grade // 10 * 10
            histogram = Counter(decile(grade) for grade in grades)
            plt.bar([x - 4 for x in histogram.keys()],histogram.values())     
                
 * 다양한 옵션 
    * x축 레이블 설정 
    
            plt.xticks(x,x축 항들의 이름) #x축의 항들을 숫자가아닌 다른 값으로 레이블링
    * 각 축의 범위 설정
    
            plt.axis([-5, 105, 0, 5]) #-5~105 까지 x의 범위,0~5까지 y의 범위 설정
    * 자동 축 범위 제한
    
             plt.ticklabel_format(useOffset=False)
    * 다중 그래프 시리즈 라벨 설정
            
            plt.legend(loc=9) #legend:범례 ,loc=9:위쪽 중앙
    * 그래프의 편차를 반영하여 분배
    
            plt.axis("equal")
            