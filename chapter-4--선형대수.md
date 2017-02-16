![](![](![image](https://cloud.githubusercontent.com/assets/16898385/23012823/63f05fc2-f46b-11e6-8729-ff8c5789fa60.png))) # 4장의 개념
선형 대수는 벡터공간을 다루는 수학의 한 분야로서 데이터 과학 기술과 개념을 뒷받침해 주는 분야

행렬에 대한 간략한 설명 
# Python Tip         
 math.sqrt() 는 제곱근을 구하는 함수...
 * 화살표가 포함된 그래프
        
        예시
        v = [2, 1]
        w = [math.sqrt(.25), math.sqrt(.75)]
        c = dot(v, w)
        vonw = scalar_multiply(c, w)
        o = [0, 0]
        
        plt.arrow(0, 0, v[0], v[1],width=0.02, head_width=.1, length_includes_head=True)
        # length_includes_head :화살표머리가 길이에 포함되는지 안되는지
        # width:화살표 몸통의 두께
        # head_width:화살표 머리의 크기
        plt.annotate("v", v, xytext=[v[0] + 0.1, v[1]]) 
        #라벨링하기,라벨 위치 xytext로 미세조정하기
        plt.arrow(0, 0, w[0], w[1],width=0.002, head_width=.1, length_includes_head=True)
        plt.annotate("w", w, xytext=[w[0] - 0.1, w[1]])
        plt.arrow(0, 0, vonw[0], vonw[1], length_includes_head=True)
        plt.annotate(u"(v•w)w", vonw, xytext=[vonw[0] - 0.1, vonw[1] + 0.1])
        plt.arrow(v[0], v[1], vonw[0] - v[0], vonw[1] - v[1],
                  linestyle='dotted', length_includes_head=True)
        #linestyle : 화살표 몸통의 스타일 점선 화살표
        #print zip(v, w, o)
        #>>>[(2, 0.5, 0), (1, 0.8660254037844386, 0)]
        plt.scatter(*zip(v, w, o), marker='.')
        plt.axis('equal')
        plt.show()
     **plt.arrow(시작점 x,y,끝점x,y,,,)**
![](![image](https://cloud.githubusercontent.com/assets/16898385/23012823/63f05fc2-f46b-11e6-8729-ff8c5789fa60.png))