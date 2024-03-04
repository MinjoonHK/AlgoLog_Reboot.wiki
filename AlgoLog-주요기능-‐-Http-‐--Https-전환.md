
### 1. IAM 역할 만들기

```
1.Role탭 클릭

2.Create Role

3.Trusted Entity Type 에서 AWS Service 선택, Used Case 는 EC2 선택

4.Permissions Policy 에선 아래 3가지 추가
-AWSElasticBeanstalkWebTier
-AWSElasticBeanstalkWorkerTier
-AWSElasticBeanstalkMulticontainerDocker

5. 추후 다시 사용하기 위해 이름은 aws-elasticbeanstalk-ec2-role 로 지정
```

### 2. 두번째 IAM 역할 만들기

```
1. AWS Service 선택, Used Case 는 Elastic Beanstalk

2. Permissions Policy 에선 아래 2가지 추가
-AWSElasticBeanstalkEnhancedHealth
-AWSElasticBeanstalkService

3. 추후 다시 사용하기 위해 이름은 aws-elasticbeanstalk-service-role 로 지정

```


### 3.Elastic Beanstalk 에 배포하기 1단계

```
1. npm run build 로 프로젝트 빌드하기

2. Elastic Beanstalk 검색

3. 필수 작성항목 작성
- 이름: ExampleProject
- 플랫폼: 프로젝트 환경 (Ex. Nodejs v18)

4. Application Code 탭에서
- Upload your Code 선택
- Version Label 작성 (Ex: Version1.0)
- build 한 파일 .zip 으로 압축해서 업로드
- preset 은 Single Instance 선택 (Free tier)

```

### 4. Elastic Beanstalk 배포 2단계

Service Access 설정
![image](https://github.com/MinjoonHK/AlgoLog/assets/108560916/7944138c-7bf6-49b0-af2b-8b05b340648a)


### 5. Elastic Beanstalk 배포 3단게

```
나머지는 전부 Default Setting 으로 설정
```