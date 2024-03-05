### 1. 구매한 도메인에 ACM으로 SSL 인증서 발급받기

```
1. Certificate Manager 검색

2. Request Certificate 클릭

3. 구매한 도메인 이름 입력후 나머지는 기본값으로 저장

4. List Certificate 으로 이동후 발급받은 인증서 클릭

5. CNAME value 값으로 구매한 도메인에 CNAME 레코드 추가

```

### 2. Load balancer 설정하기

```
1. Elastic Beanstalk 검색후 Configuration 탭 선택

2. Instance and Traffic Scaling 탭에서 Edit 클릭

3. Listeners 탭에서 아래와 같이 리스너 추가
-Listener port : 443
-Listener protocol: Https
-SSL certificate: ACM을 통해 발급받은 SSL 인증서 선택
-Default process: default

```



### 3. 도메인에 A레코드 추가

```
1. Elastic Beanstalk 검색후 임시 도메인 주소 복사
- 예(프로젝트이름-env.eba-kz4fbkag.ap-northeast-2.elasticbeanstalk.com)

2. 구매한 도메인에 위 주소를 이용한 A레코드 추가

3. Route 53 을 이용할 경우 Alias to Elastic Beanstalk 선택

```