# 6장의 개념
**확률**이란 어떠한 사건의 공간에서 특정 사건이 선택될 때 발생하는 불확실성을 수치적으로 나타낸 것이다. 
![image](https://cloud.githubusercontent.com/assets/16898385/23153112/f7cf5874-f849-11e6-8534-a32f9e8a4e0a.png)

통계적 분석의 4단계에서(4장의 단계 사진 참조) 통계적 분포에 대한 부분 
# Python Tip    

  * 종속성과 독립성
    
    사건 E와 F가 동시에 발생할 확률이 각각 사건이 발생할 확률의 곱과 같다면
    두 사건은 독립사건이다.
           
           P(E,F)=P(E)*P(F)
           사건 E의 발생 여부가 사건 F의 발생여부에 대한 정보를 제공하지 않으면 독립
           제공하면 종속사건으로 본다. 
  * 조건부 확률 
    
        확률 공간 Ω에서의 두 사건 A, B에 대해서 **P(B)>0** 일 때 사건 B가 일어났을 때 
        사건 A의 조건부 확률은
    ![image](https://cloud.githubusercontent.com/assets/16898385/23154608/1b2433aa-f852-11e6-83c4-ee298621d1b6.png)
       
   
  * 베이즈 정리 (Bayes' Theorm)
        
        사건 A,B가 일어날 확률과 사건 A가 일어난 상태에서 사건 B가 일어날 확률을 알고있으면서
        사건 B가 일어난 상태에서 사건 A가 일어날 확률을 께산하고 싶을 때 사용
        즉 결과를 보고 원인을 분석하는 방법이라고 보면 됨.
      ![image](https://cloud.githubusercontent.com/assets/16898385/23154547/c3ff15c2-f851-11e6-8212-2eb0b9314b92.png)
  * 확률 분포 
    
    * http://archiku.blog.me/50085531544
    * 확률 변수가 어떤 범위에서 어떨게 흩어져 있는가를 나타낸다.
            
            이항분포는 셀 수 있는 확률 분포,연속분포는 연속적이어서 구간에 따른 확률 값을 알 수 있다. 
      ![image](https://cloud.githubusercontent.com/assets/16898385/23152823/fd9613b2-f847-11e6-8428-c60a27e118f7.png)
              
    * 확률 밀도함수 (PDF-probability density function)
        
            확률 변수의 분포를 나타내는 함수로 그 함수를 특정구간에 대해 적분한 값이 확률 변수값이 
            구간에 포함될 확률값이 되는 함수
    * 누적 분포함수 (CDF-cumulative distribution function)
    
            확률 밀도함수의 면적에 대한 함수
            확률변수를 통해 그 확률변수까지의 확률을 구할 수 있다. 
            누적분포함수의 역함수를 이용하여 특정 확률을 갖는 확률 변수의 값을 찾을 수 있다.
            **누적분포함수는 확률변수가 특정한 값 보다 작을 확률을 나타낸다.**
    * 정규분포(normal distribution)
            
          종형곡선의 모양이며 평균과 표준편차로 정의된다. 평균은 종의 중심이 어디인지를 나타내며
          표준편차는 종의 폭이 얼마나 넓은지를 나타낸다. 
    * 표준정규분포(standard normal distribution)
            
            평균이 0이고 표준편차를 1로 바꾸어 두집단간의 비교를 쉽게 할 수 있다.
            비교대상을 동일한 기준으로 맞추는 것 
                        
        ![image](https://cloud.githubusercontent.com/assets/16898385/23154036/14a9f652-f84f-11e6-91c2-d5d6ffe0737f.png)
    * 중심극한정리(central limit theorem)
            
            동일한 분포에 대한 독립적인 확률 변수의 평균을 나타내는 확률 변수가
            대략적으로 정규분포를 따른다는 정리 (경험적으로 데이터가 많으면 정규분포를 따른다)
            
            
  * 참고 그림   
  ![image](https://cloud.githubusercontent.com/assets/16898385/23153893/597b5920-f84e-11e6-85e6-80565bfe3545.png)
    