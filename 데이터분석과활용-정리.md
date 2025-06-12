# 기초. 작업순서
> 문제 정의 및 계획 -> 수집 -> 정체 및 전처리 -> 탐색 -> 분석 -> 문제보고

# 1. 산술 연산자
연산자|의미|예시
--|--|--
+|덧셈|3+5+8
-|뺄셈|9-3
*|곱셈|7*5
/|나눗셈|8/3
%%|나눗셈의 나머지|8%%3
^|제곱|2^3

***

# 2. 연산 함수
함수|의미|예시|답
--|--|--|--
log()|로그함수|log(10)|3
sqrt()|제곱근|sqrt(36)|6
max()|가장 큰 값|max(3,9,5)|9
min()|가장 작은 값|min(3,9,5)|3
abs()|절대값(음수면 양수로 변환)|abs(-10)|10
factrial()|팩토리얼(1부터 n까지 곱)|factorial(5)|120
sin(),cos(),tan()|삼각함수|ins(pi/2)|N/A

***

# 3. 변수의 이해
> 첫글자는 영문자, 마침표로 시작(두번쨰 글자부터는 특수문자 제외 사용가능)\
> 대문자와 소문자 구분\
> 변수명 중간에 빈칸은 넣을 수 없음

자료형|예시|비고
--|--|--
숫자형|1,2,3,-4,12.8|정수와 실수 사용 가능
문자형|'Tom',"Jane"|작은 따옴표, 큰 따옴표 사용
논리형|TROE,FALSE|따옴표없는 대문자 표기, T/F 줄여서 사용가능
특수값|NULL|정의안됨, 자료형x, 길이0
특수값|NA|결측값(missing value)
특수값|NaN|수학적으로 정의가 불가능한 값
특수값|Inf,-Inf|양의 무한대, 음의 무한대

***

# 4. 벡터
> 1차원 데이터: 몸무게 데이터와 같은 단일 주제의 여러 값을 하나의 변수에 저장

## 벡터에 적용 가능한 함수
|함수명|설명|
|--|--|
|sum()|값들의 합|
|mean()|값들의 평균|
|median()|값들의 중앙값|
|max(),min()|값들의 최댓값, 최솟값|
|var()|값들의 분산|
|sd()|값들의 표준편차✨|
|sort()|값들을 정렬(오름차순)|
|range()|값들의 범위(최속값~최댓값)|
|length()|값들의 개수(길이)|

## 벡터에 논리연산자
|연산자|예시|설명
|--|--|--
|<|A<B|B가 A보다 크면 TRUE
|<=|A<=B|B가 A보다 크거나 같으면 TRUE
|>|A>B|A가 B보다 크면 TRUE
|>=|A>=B|A가 B보다 크거나 같으면 TRUE
|==|A==B|A와 B가 같으면 TRUE
|!=|A!=B|A와 B가 같지 않으면 TRUE
|!|A!B|A 또는 B 한쪽이라도 TRUE일 경우 TRUE
|&|A&B|A와 B 모두 TRUE일 경우 TRUE

<details>
  <summary>더보기</summary>

## 1) 숫자/문자/논리형 간단한 벡터
```r
x <- c(1,2,3) 
y <-c("a","b","c") 
z <- c(TRUE,TRUE, FALSE, TRUE) 
w <- c(1,2,3, "a","b","c")
```
## 2) 연속적인 숫자로 이루어진 벡터`:`
```r
v1 <- 50:90 
v2 <- c(1,2,5, 50:90) 
```
## 3) 일정한 간격의 숫자로 이루어진 벡터`seq`
```r
v3 <-seq(1,101,3) //1부터 101까지 3간격
v4 <-seq(0.1,1.0,0.1) //0.1부터 1.0까지 0.1간격
```
## 4) 반복된 숫자로 이루어진 벡터`rep` `times`
```r
v5 <-rep(1,times=5) //1을 5번 반복
v6 <-rep(1:5,times=3) //1에서 5까지 3번 반복
v7 <-rep(c(1,5,9), times=3) //1, 5, 9를 3번 반복
```
## 5) 벡터 값에 이름 지정
```r
score <-c(90,85,70) //값 저장
names(score) <- c("John","Tom","Jane") //이름부여
```
</details>

***

# 5. 매트릭스
> 2차원 데이터: 키와 몸무게, 나이와 같은 여러 주제의 데이터
* nrow: 행의 수(가로)
* ncol: 열의 수(세로)

<details>
  <summary>더보기</summary> 

## 1) 매트릭스 생성
```r
변수 <- matrix(저장할 값,nrow=4, ncol=5) 
```
## 2) 기존 매트릭스에 벡터 추가 후 새로운 매트릭스
```r
x <- 1:4 //벡터x 생성
y <- 5:8 //벡터y 생성
z <- matrix(1:20, nrow=4,ncol=5) //매트릭스z 생성

m1 <- cbinb(x,y) //x와 y를 열 방향으로 결합하여 매트릭스 생성
m2 <- rbind(x,y) //x와 를 행 방향으로 결합하여 매트릭스 생성
m3 <- rbind(m2,x) //매트릭스 m2와 벡터x를 행 방향으로 결합
m4 <- cbind(z,x) //매트릭스 z와 벡터 x를 열방향으로 결합
```
## 3) 인덱스[]값을 이용하여 매트릭스 값 추출
### 단일 조건
```r
z <- matrix(1:20, nrow=4, ncol=5)
z[2,3] //2행 3열에 있는 값
z[2,] //2행에 있는 모든 값
z[,4] //4열에 있는 모든 값
```
### 다중 조건
```r
z <- matrix(1:20, nrow=4, ncol=5)
z[2,1:3] //2행의 값 중 1~3열에 있는 값
z[1,c(1,2,4)] //1행의 값 중 1,2,4열에 있는 값
z[1:2,] //1,2행에 있는 모든 값
z[,c(1,4)] //1,4열에 있는 모든 값
```
## 4) 매트릭스 행과 열에 이름 지정
```r
score <- matrix(c(90,85,69,78,85,96,49,95,90,80,70,60),nrow=4, ncol=3) //매트릭스 생성
rownames(score) <- c(‘John’, Tom’, ‘Mark’,’Jane’) //행 이름 지정
colnames(score0 <- c(‘English’,’Math’,’Science’) //열 이름 지정
```
> 지정한 이름을 인덱스[]에 넣어 값 추출 가능

</details>

***

# 6. 데이터 프레임
> 서로 다른 자료형(숫자형+문자형) 저장
> 매트릭스는 모두 동일한 자료형(숫자형 or 문자형) 저장

```r
height <- c(168.4,169.5,172.1)
weight <- c(62.4,65.3,59.8)
gender <- c(M,F,F)
human.info <- data.frame(height,weight,gender)
```

***

# 7. IRIS 데이터셋✨
> 150 그루의 붓꽃에 대해 4개의 분야의 측정 데이터와 품종 정보를 결합하여 만든 데이터셋

열 이름|의미|자료형
--|--|--
Sepal.Length|꽃받침의 길이|숫자형
Sepal.Width|꽃받침의 폭|숫자형
Petal.Length|꽃잎의 길이|숫자형
Petal.Width|꽃잎의 폭|숫자형
Species|붓꽃의 품종|문자형(팩터)

* 인덱스[]를 사용하여 데이터 추출가능
```
iris[,c(1:2)] //1,2열의 모든 데이터
iris[,c(1,3,5)] //1,3,5열의 모든 데이터
iris[,c(”Sepal.Legnth”,”Species”)] //1,5열의 모든 데이터
iris[1:5,] //1~5행의 모든 데이터
iris[1:5,c(1,3)] //1~5행의 데이터 중 1,3열의 데이터
```

***

# 8. 자료의 특성✨
## 1) 범주형 자료
> **값이 뭘 의미하는지**가 중요(성별,지역,브랜드명 등)\
> 연산 불가능\
> 분류와 빈도분석에 유용
## 2) 연속형 자료
> 값 자체의 크기가 중요(점수,키,몸무게 등)\
> 연산 가능\
> 평균/표준편차 같은 통계분석에 사용

> [!Caution]
> R은 문자처럼 보여도 숫자인 경우, 숫자처럼 보여도 범주인 경우가 있음

## 3) 단일변수 자료
> 하나의 변수(몸무게)로만 구성된 자료, ‘일변량 자료’라고도 부름
> 백터에 저장
## 4) 다중변수 자료
> 두개 이상의 변수(키,몸무게,성별)로 구성된 자료, ‘다변량 자료’라고도 부름\
> 특별히 두개의 변수로 구성된 자료를 ‘이변량 자료’라고 부름
> 매트릭스 or 데이터 프레임에 저장(열(column)의 개수=변수의 개수)

## 종합적인 자료 분류
> 변수의 개수와 자료의 특성에 따라 분류가능
* 단일변수 자료: 범주형 자료/연속형 자료
* 다중변수 자료: 범주형 자료/연속형 자료

## 조건에 맞는 데이터 
> 벡터나 매트릭스, 데이터 프라임 안에서 어디에 위치하고 있는지 알고 싶을떄\
> `which`, `which.max`, `which.min`✨
> arr.ind: which() 함수 안에서 조건을 만족하는 요소의 배열 인덱스를 행렬 형식으로 반환✨

<details>
  <summary>더보기</summary> 

```r
score <-c(76, 84, 69, 50, 95, 60, 82, 71, 88, 84)
which(score==69) //성적이 69인 학생은 몇 번째에 있나
which(score>=85) //성적이 85 이상인 학생은 몇 번째에 있나
max(score) //최고 점수는 몇 점인가
which.max(score) //최고 점수는 몇 번째에 있나
min(score) //최저 점수는 몇 점인가
which.min(score) //최저 점수는 몇 번째에 있나
```
</details>

***

# 9. 단일변수 범주형 자료
## 1) 도수분포표 `table`✨
```r
favorite <-c('WINTER', 'SUMMER', 'SPRING', 'SUMMER', 'SUMMER’,
'FALL', 'FALL', 'SUMMER', 'SPRING', 'SPRING')
table(favorite) //도수분포표 계산
table(favorite)/length(favorite) //비율 출력
```
## 2) 막대그래프 `barplot`✨
```r
ds <- table(favorite)
barplot(ds, main='favorite season')
```
## 3) 원그래프 `pie`✨
```r
ds <- table(favorite)
pie(ds, main='favorite season')
```
## 4) 숫자로 된 범주형 자료
```r
favorite.color<-c(2, 3, 2, 1, 1, 2, 2, 1, 3, 2, 1, 3, 2, 1, 2) //데이터 입력
ds <-table(favorite.color) //도수분포표 작성
barplot(ds, main='favorite color') //막대그래프 작성
colors <-c('green', 'red', 'blue')
names(ds) <-colors //자료값 1,2,3을 green, red, blue로 변경
barplot(ds, main='favorite color', col=colors) //색 지정 막대그래프
pie(ds, main='favorite color', col=colors) //색 지정 원그래프 
```

***

# 10. 평균과 중앙값
* 평균: `mean` 변수의 합을 변량의 개수로 나눈 것
* 중앙값: `median` 자료의 값을들 크키순으로 세웠을때, 가장 중앙에 위치하는 값✨
## 1) 절사평균
> 자료의 관측값들 중에서 작은 값들의 하위 n%와 큰 값들의 상위 n%를 제외하고 중간에 있는 나머지 값들만 가지고 평균을 계산

![image](https://github.com/user-attachments/assets/37ac743e-454d-4626-afce-20d20742e890)

<details>
  <summary>더보기</summary> 

```r
weight <-c(60, 62, 64, 65, 68, 69) //데이터A 입력
weight.heavy<-c(weight, 120) //데이터 밖에 또 다른 데이터B 입력
mean(weight) //평균A
mean(weight.heavy) //평균B
median(weight) //중앙값A
median(weight.heavy) //중앙값B
mean(weight, trim=0.2) //절사평균A(상하위 20% 제외)
mean(weight.heavy,trim=0.2) //절사평균B(상하위 20% 제외)
```
</details>

## 2) 사분위수 `quantile`✨
> 데이터를 크기순으로 나열했을 때 4등분하는 지점에 있는 값을 의미\
> 4등분을 했을 때 등분점 3개는 순서대로 '제1사분위수(Q1)', '제2사분위수(Q2)', '제3분위수(Q3)'
> 제2사분위수는 중앙값과 동일

![image](https://github.com/user-attachments/assets/f06fc6fb-d1f2-4c7a-ba3c-434c36688641)

![image](https://github.com/user-attachments/assets/556668d4-a043-4701-93ec-43e765a3ba49)

<details>
  <summary>더보기</summary> 

```r
mydata<-c(60, 62, 64, 65, 68, 69, 120) //데이터 입력
quantile(mydata)
quantile(mydata, (0:10)/10) //10% 단위로 구간을 나누어 계산
summary(mydata) //최소값, 제1사분위수, 중앙값, 평균값, 제3사분위수, 최대값
```

</details>

## 3) 산포 `var`, `sd`, `range`, `diff`
> 주어진 자료에 있는 값들이 퍼져 있는 정도로 분포라고도 함\
> 분산과 표준편차를 이용하여 파악가능

<details>
  <summary>더보기</summary> 

```r
mydata<-c(60, 62, 64, 65, 68, 69, 120) //데이터 입력
 var(mydata) //분산
sd(mydata) //표준편차
range(mydata) //값의 범위
diff(range(mydata)) //최댓값, 최솟값의 차이
```

</details>

## 4) 히스토그램 `hist`
> 연속형 자료의 분포를 시각화할 때 사용\
> 연속형 자료에서는 **구간을 나누너 범주를 만든 후, 구간에 속하는 값들의 개수를 세는 방법** 사용
> 막대그래프 vs 히스토그램

![image](https://github.com/user-attachments/assets/170757e6-d8fa-418c-a7a2-3a42b623a758)

<details>
  <summary>더보기</summary> 

```r
dist<-cars[,2] //자동차 제동거리
hist(dist, //자료(data)
main="Histogram for 제동거리", //제목
xlab="제동거리", //x축 레이블
ylab="빈도수", //y축 레이블
border="blue", //막대 테두리색
col="green", //막대 색
las=2, //x축 글씨 방향(0~3)
breaks=5) //막대 개수 조절
```

</details>

***

# 11. 산점도
> 2개의 변수로 구성된 자료의 분포 그래프
## 1) `plot` 함수를 이용한 산점도✨
```r
wt <- mtcars$wt //중량 자료
mpg <- mtcars$mpg //연비 자료
plot(wt, mpg, //2개 변수(x축,y축)
     main="중량-연비 그래프", //제목
     xlab="중량", //x축 레이블
     ylab="연비(MPG)", //y축 레이블
     col="red", //point의 color
     pch=19) //point의 종류 중 19번
```
* point의 종류
![image](https://github.com/user-attachments/assets/c4b64af3-2667-488f-8bff-0a56875dea53)

## 2) 여러 변수들 간의 산점도
* `head`: 처음 6개의 값을 확인✨
* `pairs`: 다중변수 간의 산점도 한번에 확인✨
```r
vars <-c("mpg","disp","drat","wt") //대상 변수
target <-mtcars[,vars]
head(target) //처음 6개의 값을 확인 가능
pairs(target, main="Multi Plots") //대상 데이터
```

## 3) 그룹 정도가 있는 경우
* numeric: 문자를 숫자로 표현
```r
iris.2 <-iris[,3:4] //데이터 준비, [,3~4열]
point <-as.numeric(iris$Species) //점의 모양
color <-c("red","green","blue") //점의 컬러, 품종에 따라 1번레드/2번그린/3번블루
plot(iris.2,
 main="Iris plot", //제목
 pch=c(point), //point로 이미 모양을 지정
 col=color[point]) //color로 이미 색을 지정
```

# 12. 상관계수 `cor`✨
> 데이터의 변수 간 선형성이 어느 정도인지 수치적으로 확인할 수 있는 분석 방법
> 상관분석을 그래프로 표현하기 -> 거의 **선형적 관계**에 있다.
* 피어슨 상관계수(Pearson's correlation coerficient)
![image](https://github.com/user-attachments/assets/863577ca-4bb6-4025-89da-e28176de9883)
> -1이나 1에 가까울수록 두 변수 간의 관계는 선형적\
> 상관분석의 결과를 -1.0 이상 1.0 이하의 수치로 표현한 것\
> 0에 가까울수록 두 변수 간의 관계는 선형적이지 않음
* 피어슨 상관계수의 해석
> -1 <= r <= 1\
> r>0: 양의 상관관계(x,y증가)\
> r<0: 음의 상관관계(x,y감소)\
> r이 1이나 -1에 가까울수록 x,y의 상관성이 높음
* 음주정도와 혈중알콜농도 같의 상관관계 조사
```r
beers = c(5,2,9,8,3,7,3,5,3,5) //자료 입력
bal<-c(0.1,0.03,0.19,0.12,0.04,0.0095,0.07, //자료 입력
 0.06,0.02,0.05)
tbl<-data.frame(beers,bal) //데이터프레임 생성
plot(bal~beers,data=tbl) //y축~x축,입력한 데이터
res <-lm(bal~beers,data=tbl) //회귀식 도출(추정)
abline(res) //회귀선 그리기(절편값을 가지고 선을 그려주는)
cor(beers,bal) //상관계수 계산(상대적)
```
***중간고사***
***

# 13. 결측값
> 데이터를 수집하고 저장하는 과정에서 저장할 값을 얻지 못하는 경우 발생\
> 데이터셋에 결측값이 섞여 있으면, 데이터 분석 시 여러 가지 문제를 야기

* 결측값을 처리하는 방법
> 방법 1: 결측값을 제거하거나 제외하고, 데이터를 분석\
> 방법 2: 결측값을 추정하여 적당한 값으로 치환한 후, 데이터를 분석

## 1) 결측값의 존재 여부 확인 `is.na()`✨
```r
z <-c(1,2,3,NA,5,NA,8) //결측값이 포함된 벡터 z
 sum(z) //정상 계산이 안 됨
is.na(z) //NA 여부 확인
sum(is.na(z)) //NA의 개수 확인
sum(z, na.rm=TRUE) //NA를 제외하고 합계를 계산
```
## 2) 결측값을 대체, 제거 `na.omit()`✨
```r
z2 <-c(5,8,1,NA,3,NA,7) //결측값이 포함된 벡터 z2
z3 <-as.vector(na.omit(z2)) //NA를 제거하고 새로운 벡터 생성
```

***

# 14. 특이값
> 정상적이라고 생각되는 데이터의 분포 범위 박에 위치하는 값
![image](https://github.com/user-attachments/assets/6ec04e82-c82d-4ce0-b91b-e53eae33d4f3)
## 1) `boxplot`
> 정상 범위 밖에 동그라미 표시가 있다면 특이값을 의미
## 2) `complete.cases()`✨
> 함수는 NA가 제외된 행만 골라서 반환하는 함수

***

# 15. 데이터 
## 1) 데이터 집계 `aggregate()`✨
> 2차원 데이터는 데이터 그룹에 대해서 합계나 평균을 계산
* iris 데이터셋에서 각 변수의 품종별 평균 출력
```r
agg <- aggregate(
  iris[,-5], //집계 작업을 수행할 대상이 되는 데이터셋
  by=list(품종=iris$Species), //집계 작업의 기준이 품종 열의 값을 의미
  FUN=mean) //집계 작업의 내용이 평균 계산임을 의미
```
* mtcars 데이터셋에서 각 변수의 최댓값을 1/2차 기준으로 걸러서 출력
```
head(mtcars)
agg<-aggregate(
  mtcars, //mtcars 데이터셋이 집계 작업의 수행 대상
  by=list(
    cyl=mtcars$cyl, //1차 기준
    vs=mtcars$vs), //2차 기준
  FUN=max) //최댓값으로 출력
agg
```

## 2) 데이터 병합 `merge`✨
> 분리된 데이터 파일을 공통 컬럼을 기준으로 하나로 합치는 작업
```r
x <-data.frame(name=c("a","b","c"), math=c(90,80,40)) //병합할 대상 데이터셋
y <-data.frame(name=c("a","b","d"), korean=c(75,60,90))
z <-merge(x,y, by=c("name")) //병합의 기준이 되는 열이 name임을 의미
```

***

# 16. 트리맵 ✨
> 데이터의 계층 구조를 보여주는 사각형 배열\
> 작은 공간에 많은 양의 데이터를 표시할 수 있음
![image](https://github.com/user-attachments/assets/99f630b3-90c0-4c4b-bb45-1461025e5126)

* 트리맵 패키지 설치
> Packages Tab -> Install -> treemap 입력 후 패키지 설치 진행

## 1) GNI2014 데이터셋 정보 ✨
> 2014년도의 전 세계 국가별 인구, 국민총소득(GNI), 소속 대륙의 정보
![image](https://github.com/user-attachments/assets/0e114b4c-4607-4528-b585-a4d460f4631d)

```r
library(treemap) //treema[ 패키지 불러오기
data(GNI2014) //데이터 불러오기
head(GNI2014) //데이터 내용보기
treemap(GNI2014,
        index=c("continent","iso3"), //계층구조 설정(대륙-국가)
        vSize="population", //타일의 크기
        vColor="GNI", //타일의 컬러
        type="value", //타일 컬러링 방법
        title="Wourld's GNI") //트리맵 제목
```
## 2) state.x77 데이터셋
```r
library(treemap)
st <- data.frame(state.x77)
st <- data.frame(st, stname=rownames(st))

treemap(st,
        index=c("stname"), //타일에 주 이름
        vSize="Area", //타일의 크기
        vColor="Income", //타일의 컬러
        type="value", //타일 컬러링 방법
        title="USA states area and income") //트리맵 제목
```

***

# 17. 버블차트 ✨
> 버블의 크기로 정보를 표시하는 시각화 방법\
> 3개의 변수 정보를 하나의 그래프에 표시(산점도는 2개)

* 버블차트 코드 
![image](https://github.com/user-attachments/assets/95c9f249-93ab-4bdd-8ae5-2d1688f4585d)

* state.x77 데이터셋
```r
st <- data.frame(state.x77) //매트릭스를 데이터프레임으로 변환
symbols(st$Illiteracy, st$Murder, //원의 x,y 좌표의 ㅇㄹ
        circles=st$Population, //원의 반지름의 열
        inches=0.3, //원의 크기와 조절값
        fg="white", //원의 테두리 색
        bg="lightgray", //원의 바탕색
        lwd=1.5, //언의 테두리선 두께
        xlab="rate of Illiteracy",
        ylab="crime(murder) rate",
        main="Illitearcy and Crime")
text(st$Illiteracy, st$Murder, //텍스트가 출력될 x,y 좌표
     rownames(st), //출력할 텍스트
     cex=0.6, //폰트 크기
     col="brown") //폰트 컬러
```

***

# 18. 모자이크 플롯 ✨
> 다중변수 범주형 데이터에 대해 각 변수의 그룹별 비율을 면적으로 시각화 표현
![image](https://github.com/user-attachments/assets/19b388a1-abad-4bb8-856a-4b19d37ce3b4)

* mtcars 데이터셋
```r
head(mtcars)
mosaicplot(~gear+vs, //대상변수를 지정, ~다음의 변수가 x축/+ 다음의 변수가 y축
           data = mtcars, //작성할 대상 데이터셋 지정
           color=TRUE, //y축 변수의 그룹별로 음영을 달리하여 표시
           main="Gear and Vs") //제목 지정

```
***
# 19. 회귀분석✨(용어마다 뜻 외우기)
> 회귀 이론을 기초로 독립변수(설명)가 종속변수(반응)에 미치는 영향을 파악하여 예측 모델을 도출하는 방법
![image](https://github.com/user-attachments/assets/86c2f892-6202-4eab-ba9f-8efd31541cd4)

## 1) 회귀분석 용어
* 독립변수
> 투입, 주식시세에 영향을 미치는 요인들(기업 매출, 원유가격, 국제정세 등)
* 종속변수
> 값, 독립변수의 영향에 따라 값이 결정되는 주식시세
* 예측모델
> 예상, 독립변수에 해당하는 자료와 종속변수에 해당하는 자료를 모아 관계를 분석하고 이를 예측에 사용할 수 있는 통계적 방법으로 정리한 것
## 2) 단순선형 회귀분석
> 1차식(y절편) 형태를 가짐: y=Wx+b
> 독립변수(x)와 종속변수(y) 간 선형관계를 파악하여 예측에 활용하는 통계적 방법\
> ex) 기온(x) 자료를 가지고 아이스크림 판매량(y)을 예측
![image](https://github.com/user-attachments/assets/4d57d310-0239-4284-8365-e081dfb50d74)
> 차이를 최소화하는 직선(검은색선)이 좋은 식

* cars 데이터셋 `lm` 'coef'✨
> 회귀모델을 만드는 데 사용할 데이터셋

<details>
  <summary>더보기</summary> 

```r
head(cars) 
plot(dist~speed, data = cars) //산점도를 통해 선형 관계 확인

model <- lm(dist~speed, cars) //회귀모델 구하기(lm 함수), 종속변수~독립변수✨
model

abline(model) //회귀선을 산점도 위에 표시
coef(model)[1] //b 값 출력
coef(model)[2] //w 값 출력

b <- coef(model)[1] //단순선형 회귀모델로 찾아낸 b와 w 계수 가져오기
W <- coef(model)[2] 

speed <- 30 //주행속도
dist <- W*speed + b
dist

speed <- 35 //제동거리
dist <- W*speed + b
dist //제동거리

speed <- 40 //주행속도
dist <- W*speed + b
dist //제동거리
```

</details>

## 3) 다중선형 회귀분석
> 다원 1차식 형태를 가짐: y = b0 + b1x1 + b2x2 + ...\
> 여러 독립변수들(x1,x2...)과 종속변수(y)간 선형관계를 파악하여 예측에 활용\
> ex) 키(x1)와 몸무게(x2)를 가지고 혈당수치(y)를 예측하는 문제

* Prestige 데이터셋 `lm`

<details>
  <summary>더보기</summary>

```r
install.packages("car") //car 라이브러리 설치
library(car)
head(Prestige)
newdata <- Prestige[, c(1:4)] //회귀식 작성을 위한 데이터 준비
plot(newdata, pch=16, col = "blue",  //맨앞은 열의 이
     main = "Matrix Scatterplot") //산점도를 통해 변수 간 관계 확인
mod1 <- lm(income ~ education + prestige + women, 
           data = newdata) //종속변수 ~ 독립변수1 + 독립변수2 ...
summary(mod1)
```
![image](https://github.com/user-attachments/assets/dbd659fc-2064-437f-b268-d603f08b3cce)

</details>

## 4) 로지스틱 회귀분석
> 종속변수의 값의 형태가 범주형 값인 경우를 다루기 위해서 만들어진 통계적 방법\
> ex) iris 데이터셋에서 4개의 측정값을 가지고 품종을 예측할 때, 품종이 범주형 값

* iris 데이터셋 `glm`, `round`

<details>
  <summary>더보기</summary>

```r
iris.new <- iris
iris.new$Species <- as.integer(iris.new$Species) //범주형 자료를 정수로 변환
head(iris.new)

mod.iris <- glm(Species ~., data = iris.new) //종속변수 ~ 나머지 변수 모두 독립변수, 로지스틱 회귀모델 도출
summary(mod.iris) //회귀모델의 상세 내용 확인

unknown <- data.frame(rbind(c(5.1, 3.5, 1.4, 0.2)))
names(unknown) <- names(iris)[1:4]
unknown //예측 대상 데이터

pred <- predict(mod.iris, unknown) //품종 예측
pred //예측 결과 출력(소수점 출력)
round(pred, 0) //예측 결과 소수 첫째 자리에서 반올림 

pred <- round(pred, 0) //실제 품종명 알아보기
pred
levels(iris$Species)
levels(iris$Species)[pred]
```

</details>

***

# 20. 머신러닝, 군집화와 분류 `subset` ✨
> 방대한 데이터를 컴퓨터가 스스로 분석하고 학습하여 유용한 정보를 얻어내거나 미래를 예측하기 위한 예측모델을 만들어내는 기술
## 1) 군집화(clusterig)
> 주어진 대상 데이터들을 유사성이 높은 군집으로 묶어주는 기술\
![image](https://github.com/user-attachments/assets/5a5f0bdb-8456-4959-b401-ace9558a6844)
## 2) 분류(classification)
> 새로운 데이터가 추가되었을 때 기계가 자동으로 분류해주는 기술\
> 그룹 또는 군집을 모르는 어떤 데이터에 대해 어느 그룹에 속하는 지 예측하는 기술\
![image](https://github.com/user-attachments/assets/5cf82c35-11c3-4c5a-94b5-3242f55dd892)
## 3) k-평균 군집화의 과정 ``kmeans` `clusplot`✨
> 군집의 개수 k가 주어질 때, 단계별로 군집의 중심을 갱신하여 찾아가는 과정\
![image](https://github.com/user-attachments/assets/bc84da4c-3460-4e9f-9a58-55a6c7656d17)
![image](https://github.com/user-attachments/assets/159b5240-5ab6-43bf-afe8-609f7270179b)
```r
mydata <- iris[, 1:4] //데이터 준비, 원본을 복사
fit <- kmeans(x = mydata, centers = 3) //x에는 군집화의 대상이 되는 데이터셋을 지정, centers에는 군집의 개수를 입력
fit
fit$cluster //데이터에 대한 군집 번호
fit$centers //각 군집의 중심점 좌표

library(cluster) //차원 축소 후 군집 시각화
clusplot(mydata, fit$cluster, color = TRUE, shade = TRUE,
         lables = 2, lines = 0) //아래 사진 참조

subset(mydata, fit$cluster ==2) //데이터에서 두 번째 군집의 데이터만 추출
```
![image](https://github.com/user-attachments/assets/34a2ca77-c9ee-4338-99b8-b8d2e4b0fc01)
## 4) k-최근점 이웃(kNN) 분류 `knn` `mean`✨
![image](https://github.com/user-attachments/assets/df868655-c9d9-4f66-afe6-5e715a38939a)
```r
library(class)

tr.idx <- c(1:25, 51:75, 101:125) //훈련용 데이터의 인덱스
ds.tr <- iris[tr.idx, 1:4] //훈련용 데이터셋
ds.ts <- iris[-tr.idx, 1:4] //테스트용 데이터셋
cl.tr <- factor(iris[tr.idx, 5]) //훈련용 데이터셋의 그룹 정보
cl.ts <- factor(iris[-tr.idx, 5]) //테스트용 데이터셋의 그룹 정보

pred <- knn(ds.tr, ds.ts, cl.tr, k=3, prob = TRUE) //아래 사진 참고
pred

acc <- mean(pred == cl.ts) //예측 정확도 출력
acc

table(pred, cl.ts) //예측값과 실제값 비교 통계
```
![image](https://github.com/user-attachments/assets/d7e29144-4c22-4c71-8c57-016e4a758f53)

***

# 21. Boston Housing Dataset✨
## 1) mlbench 패키지 설치
> Pacjges -> Install -> mlbench 검색 -> Install
## 2) 분석
* 주요 변수(14개의 변수 중 5개)
> `crim`: 지역의 1인당 범죄율\
> `rm`: 주택 1가구당 방의 개수\
> `dis`: 보스턴의 5개 직업 센터까지의 거리\
> `tax`: 재산세율\
> `medv`: 주택 가격
* grp 변수 추가
> 주택 가격을 25.0 이상 상(H), 17.0 이하 중(M), 나머지 하(L)로 분류한 범주형 데이터 변수
* 함수
> `par`: 가상화면 분활✨\
> `str`: 데이터의 일부 확인 가능✨\
> `head`: 최초 6개의 값 확인 가능\
> `table`: 그룹 별 분포 확인
## 3) 전체 코드
* 1. Prepare Data
> head, str 함수 사용
```r
library(mlbench)✨
data("BostonHousing")✨
myds <- BostonHousing[,c("crim","rm","dis","tax","medv")]
head(BostonHousing)
str(BostonHousing) 
```
* 2. Add new column
```r
grp <- c()
for (i in 1:nrow(myds)) { 	        
  
  if (myds$medv[i] >= 25.0) {
    grp[i] <- "H"
  } else if (myds$medv[i] <= 17.0) {
    grp[i] <- "L"
  } else {
    grp[i] <- "M"
  }
}

grp <- factor(grp) 
grp <- factor(grp, levels=c("H","M","L"))
myds <- data.frame(myds,grp)
```
* 3. Add new column
```r
str(myds)
head(myds)
table(myds$grp)
```
* 4. histogram 히스토그램 의한 관측값 분포
```r
par(mfrow=c(2,3)) //화면 분활
for(i in 1:5) {
  hist(myds[,i], main=colnames(myds)[i], col="yellow")
}
par(mfrow=c(1,1)) 
```
* 5. boxplot 상자그림에 의한 관측값 분포
```r
par(mfrow=c(2,3)) 			
for(i in 1:5) {
  boxplot(myds[,i],main=colnames(myds)[i])
}
par(mfrow=c(1,1))
```
* 6. boxplot by group 그룹별 관측값 분포
```r
boxplot(myds$crim~myds$grp, main="1인당 범죄율")
boxplot(myds$rm~myds$grp, main="방의 수")
boxplot(myds$dis~myds$grp, main="직업센터까지의 거리")
boxplot(myds$tax~myds$grp, main="제산세")
```
* 7. scatter plot 다중산점도
```r
pairs(myds[,-6])
```
* 8. scatter plot sith group 상관계수(시험)
```
point <- as.integer(myds$grp)
color <- c("red", "green", "blue")
pairs(myds[,-6], pch=point, col=color[point])
```
* 9. correlation coefficient 변수 간 상관계수
```r
cor(myds[,-6])
```

***

# 22. 데이터 분석 프로젝트

# 23. 단축키
> ctrl + alt + R: 전체 실행\
> ctrl + enter:
> ctrl + shift + P: 
> ctrl + F5:
> ctrl + F11:

#.24. 기타 함수
> `categorys`
> `levels`
> `types`
> `values`


> [!Note]
> 한국어로 저장할 경우 "UTF-8"로 저장\
> 대/소문자 주의\
> 강의 자료 복붙할 경우 오타 확인\
> 기말고사 시험범위 전체항목