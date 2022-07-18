# sonar 설정
## sonarcloud project 권한 설정
Organization Settings > Github Apps > SonarCloud > Configure

개인 계정 비밀번호 입력하여 Access

Repository access 의 Only select repositories 하위 Select repositories 에서 추가하려는 repository 선택

## sonarcloud 에서 project 추가 
https://sonarcloud.io/projects 접속

상단의 + 버튼 클릭하여 Analyze new project 

추가된 repository 체크 박스 선택하고 Set up 

프로젝트의 왼쪽 하단 Administration > Analysis Method 

SonarCloud Automatic Analysis 우측 On/Off 버튼 Off로 설정

(Automatic 이 On 이면 Github Action에서 실행 불가)

왼쪽 하단 Information > Project Key copy 하여 아래 pom.xml projectKey 에 적용 

## SONAR_TOKEN 생성 및 적용
이미 생성된 TOKEN이 있으면 그대로 사용하면 되고 없을 경우
```
sonarcloud 우측 상단 Account > Security > Generate Tokens 
```
에서 생성

Github로 돌아가서
Repository Settings > Secrets > Actions > New repository secret

```
Name : SONAR_TOKEN
Value : 6d08fe855d0b3acfc1b5ff8e4c2f7d9dcca03a1b (sonarcloud 에서 발급받은 토큰값)
```

Add secret 버튼 클릭

_현재 JDK 11에서 compile 에러 발생중_

## pom.xml 파일에 아래 내용 추가 
```
	<properties>
        	<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        	<maven.compiler.source>1.8</maven.compiler.source>
        	<maven.compiler.target>1.8</maven.compiler.target>

        	<sonar.projectKey>ATLENA_egovframe-runtime</sonar.projectKey>
        	<sonar.organization>atlena</sonar.organization>
        	<sonar.host.url>https://sonarcloud.io</sonar.host.url>
     	</properties>
```



## .github/workflows/sonar-build.xml 추가 
```
name: Sonar Build
on:
  push:
    branches:
      - master
  pull_request:
    types: [opened, synchronize, reopened]
jobs:
  build:
    name: Sonar Build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
        with:
          fetch-depth: 0  # Shallow clones should be disabled for a better relevancy of analysis
      - name: Set up JDK 11
        uses: actions/setup-java@v1
        with:
          java-version: 11
      - name: Cache SonarCloud packages
        uses: actions/cache@v1
        with:
          path: ~/.sonar/cache
          key: ${{ runner.os }}-sonar
          restore-keys: ${{ runner.os }}-sonar
      - name: Cache Maven packages
        uses: actions/cache@v1
        with:
          path: ~/.m2
          key: ${{ runner.os }}-m2-${{ hashFiles('**/pom.xml') }}
          restore-keys: ${{ runner.os }}-m2
      - name: Build and analyze
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}  # Needed to get PR information, if any
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
        run: mvn -B verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar
      - name: check file
        run: find ./ -name "%jacoco%"
```

# maven package 설정
## package upload secret 설정

Repository Settings > Secrets > Actions > New repository secret

```
Name : GH_MVN_REPO_USER_INFO
Value:
[{"id":"github", "username":"seosej@gmail.com", "password":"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"}]
```

## pom.xml 파일에 아래 내용 추가, 배포할 모든 package의 pom.xml 파일에 추가 

```
	<distributionManagement>
        	<repository>
            		<id>github</id>
            		<name>atlena</name>
            		<url>https://maven.pkg.github.com/atlena/egovframe-runtime</url>
        	</repository>
    	</distributionManagement>
```

## .github/workflows/maven.yml 에 아래 내용 추가
```
    - name: maven-settings-xml-action
      uses: whelk-io/maven-settings-xml-action@v14
      with:
        repositories: '[{ "id": "github", "url": "https://maven.pkg.github.com/atlena/*", "snapshots": { "enabled": "true" } }]'
        servers: ${{secrets.GH_MVN_REPO_USER_INFO}}
    - name: check settings.xml
      run: cat ~/.m2/settings.xml
    - name: Build with Maven
      run: mvn -B package --file pom.xml
    - name: Deploy with Maven
      run: mvn -B deploy
```

SNAPSHOT이 아닌 버전으로 패키지가 배포되고 나면 재배포가 안되므로 

package setting에서 삭제한 후 배포를 하거나 
버전에 SNAPSHOT을 붙여주어야 한다. 