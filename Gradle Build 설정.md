## 멀티모듈 도입

이번 전자도서관 프로젝트는 공개 데이터나 API가 없습니다. 그래서 전자도서관마다 보유한 책을 크롤링해야 하는 상황이기에 프로젝트 계획 당시에 웹 서버 기능에 앞서서 크롤링 서버를 구현해야 했습니다.

그리고 크롤링 서버를 만들던 중 문뜩 드는 생각이 들었습니다. "웹 서버와 크롤링 서버를 동시에 같은 애플리케이션으로 만들어도 될까?" 크롤링은 언제든지 접근 차단에 대한 가능성이 존재하기 때문에 고정 IP를 사용해야 하는 웹 서버와 서로 공존할 수 없는 상황입니다.

그리고 크롤링이라는 행위는 I/O 블록킹 상황이 많기 때문에 웹 서버와 같은 서버에서 실행되는 것은 리소스 사용 측면에서도 문제가 99% 생길 수 있다고 느꼈습니다. 물론 크롤링 작업을 새벽에 진행하면 어찌어찌 가능은 하겠지만 저희 팀은 IP 차단에 대한 걱정이 있었기 때문에(물론 proxy server를 이용해서 해결할 수 있습니다만 그럴 바에는 다른 서버에서 실행시키는 게 낫다고 생각했습니다.) 웹 서버와 크롤링 서버를 분리했습니다.

그리고 이 과정에서 도입된 게 멀티 모듈 프로젝트 구조입니다.

Gradle을 기준으로 각각의 모듈 단위는 실행할 수 있는 애플리케이션입니다. 그래서 저희는 core(웹 서버)라는 모듈을 만들고 crawler라는 모듈을 만들기로 계획했습니다. 배포한 후에는 다음 명령어를 이용해서 각 모듈 태스크를 실행할 수 있습니다.

```
./gradlew :모듈이름:bootRun
```

## 모듈 의존성 관리

배포를 해서 각 모듈별로 실행하는 법은 알았지만 의존성 관리 문제도 한 번 짚고 넘어가야 할 중요한 사항입니다. 왜냐하면 core 모듈과 crawler 모듈 공통으로 사용 되는 의존성 라이브러리도 있고 아닌 것도 있기 때문입니다.

이번 프로젝트에서 멀티 모듈을 처음 적용해보기 때문에 감이 안 잡혔지만 우리에게는 공식 문서라는 훌륭한 친구가 있기 때문에 Gradle 공식 문서를 한 번 확인 해봅시다.

Gradle 공식문서를 확인해보면 멀티 모듈 프로젝트는 다음과 같은 구조를 갖습니다.

```
root-project/
  settings.gradle
  build.gradle
  subproject1/
    build.gradle
  subproject2/
    build.gradle
```

루트 프로젝트(= 모듈)가 있고 이에 대한 subproject가 2개 있습니다. 저희 프로젝트를 예시로 들면 ebook-search가 루트 프로젝트가 될 것이고 core와 crawler가 서브 프로젝트가 됩니다. 그러면 루트 프로젝트에게 우리가 사용할 서브 프로젝트를 알려줍시다.

루트 디렉토리의 settings.gradle에 다음과 같이 설정합니다.

```
rootProject.name = 'ebook-search'  
include 'ebook-core'  
include 'ebook-crawler'
```

이렇게하면 루트 프로젝트의 서브 프로젝트들을 정의할 수 있습니다. 이제 프로젝트 구조를 정의했으니 각각의 디테일한 설정을 해야겠죠? 루트 프로젝트의 build.gradle을 수정해줍시다.

```
plugins {  
    id 'java'  
}  
  
allprojects {  
    group = 'com.meetyourbook'  
    version = '1.0-SNAPSHOT'  
  
    repositories {  
        mavenCentral()  
    }  
}  
  
subprojects {  
    apply plugin: 'java'  
  
    java {  
        toolchain {  
            languageVersion = JavaLanguageVersion.of(21)  
        }  
    }  
  
    dependencies {  
        implementation 'org.springframework.boot:spring-boot-starter-web'  
        implementation 'org.springframework.boot:spring-boot-starter-validation'  
        implementation 'org.springdoc:springdoc-openapi-starter-webmvc-ui:2.6.0'  
  
        compileOnly 'org.projectlombok:lombok'  
        annotationProcessor 'org.projectlombok:lombok'  
  
        testImplementation 'org.springframework.boot:spring-boot-starter-test'  
    }  
  
    test {  
        useJUnitPlatform()  
    }  
}
```

이런 식으로 모든 프로젝트 그리고 서브 프로젝트에 공통으로 적용할 설정을 명시할 수 있습니다. allprojects 설정은 루트를 포함한 하위 프로젝트에 적용되고 subprojects는 루트를 제외한 프로젝트들에 대해서 적용됩니다.

그리고 우리의 crawler 모듈은 core 모듈의 repository나 service를 사용해야 되기 때문에 build.gradle을 다음과 같이 설정해주면 core의 클래스와 리소스를 crawler에서 사용할 수 있게 됩니다.

```
dependencies {  
    implementation project(":ebook-core")  
    implementation 'org.springframework.boot:spring-boot-starter-aop'  
    implementation 'org.jsoup:jsoup:1.17.2'  
    implementation 'us.codecraft:webmagic-core:0.10.3'  
    implementation 'us.codecraft:webmagic-extension:0.10.3'  
    implementation 'redis.clients:jedis:3.7.1'  
    implementation 'org.springframework.boot:spring-boot-starter-actuator'  
    implementation 'io.micrometer:micrometer-registry-prometheus'  
    implementation 'com.zaxxer:HikariCP'  
}
```

완벽한 멀티 모듈 설계는 아닌 것 같지만 어찌어찌 core와 crawler를 잘 분리한 것 같습니다. 멀티모듈을 처음부터 사용하다 보니 의존성 관계부터 해서 공통으로 적용되는 코드까지 처음부터 설계하기 너무 힘들었다는 생각이 들었습니다.

개인적으로 우선 하나의 모듈을 만들다가 중복되는 코드나 의존성이 생기면 그때 모듈을 나눠도 좋다고 느꼈습니다.


### build 설정 권장사항

Gradle 공식 문서를 확인해보면 멀티 모듈에 대한 권장 사항이 있습니다. 하나씩 확인 해봅시다.

Gradle의 공식 문서에 따르면 `subproejects{}` 혹은 `allprojects{}`같은 cross-project configuration을 이용해서 build logic을 공유하는걸 지양하고 있습니다. 왜냐하면 유지 보수 및 유연성의 저하같은 이유들이 있는데 다음 예시를 봅시다.

```
plugins {
    id 'java'
    id 'org.springframework.boot' version '2.7.0' apply false
    id 'io.spring.dependency-management' version '1.0.11.RELEASE' apply false
}

subprojects {
    apply plugin: 'java'
    apply plugin: 'org.springframework.boot'
    apply plugin: 'io.spring.dependency-management'

    group = 'com.example'
    version = '0.0.1-SNAPSHOT'

    repositories {
        mavenCentral()
    }

    dependencies {
        implementation 'org.springframework.boot:spring-boot-starter'
        testImplementation 'org.springframework.boot:spring-boot-starter-test'
    }

    test {
        useJUnitPlatform()
    }
}
```

다음과 같은 build.gradle을 root 디렉토리에 만들었다고 합시다. 이러면 java, boot, dependency-management같은 플러그인이 모두 subproject에 적용이 됩니다. 

그런데 만약 나의 subproject중에 boot를 적용시킬 필요가 없다면 어떻게 해야할까요? 멀티 모듈을 사용한다고 가정할 때 core, api, common 3개의 모듈이 있고 api에만 boot plugin이 필요할 수 있습니다. 이런 경우에 필요하지도 않은 plugin을 사용하게 될 수 있고 물론 plugin 사용을 disable할 수 있지만 해당 모듈의 build.gradle 설정을 변경해줘야 합니다.

이런 상황에서 Gradle은 convetion-plugins을 사용하길 권장합니다. 그래서 공식문서를 따라서 우리의 프로젝트에도 한 번 적용해봅시다. 

```
├── buildSrc
│   ├── src
│   │   └──main
│   │      └──groovy
│   │         └──com.meetyourbook.java-conventions.gradle  
│   └── build.gradle
├── core
│   ├── src
│   │   └──...
│   └── build.gradle    
├── crawler
│   ├── src
│   │   └──...
│   └── build.gradle    
└── settings.gradle
```


다음과 같이 프로젝트 구조를 수정해줍시다. 루트 디렉토리의 settings.gradle에는 루트 프로젝트의 이름과 이에 속하는 프로젝트들을 명시해 줘야 합니다. 아래와 같이 설정합시다.

```
rootProject.name = 'ebook-search'  
include 'ebook-core'  
include 'ebook-crawler'
```

convention-plugins는 내가 직접 커스텀한 plugin을 적용하는 과정이기 때문에 다음과 같은 build.gradle 파일을 buildSrc에 추가해줍시다. groovy-gradle-plugin은 Gradle 플러그인을 Groovy로 작성할 수 있게 해줍니다. 이를 통해 커스텀 Gradle 플러그인을 개발할 수 있습니다. 그리고 plugin 저장소는 `gradlePluginPortal()` 로 지정해줍시다.

```
plugins {  
    id 'groovy-gradle-plugin'  
}  
  
repositories {  
    gradlePluginPortal()  
}  
  
dependencies {  
    implementation 'org.springframework.boot:spring-boot-gradle-plugin:3.3.1'  
    implementation 'io.spring.gradle:dependency-management-plugin:1.1.5'  
    implementation 'org.sonarsource.scanner.gradle:sonarqube-gradle-plugin:4.4.1.3373'  
}
```


그리고 아래의 java-common-conventions 파일은 우리가 crawler와 core에서 공통적으로 사용할 플러그인입니다.

```
plugins {  
    id 'java'  
    id 'org.springframework.boot'  
    id 'io.spring.dependency-management'  
    id 'org.sonarqube'  
    id 'jacoco'  
}  
  
group = 'com.meetyourbook'  
version = '1.0-SNAPSHOT'  
  
java {  
    toolchain {  
        languageVersion = JavaLanguageVersion.of(21)  
    }  
}  
  
sonar {  
    properties {  
        property "sonar.projectKey", "MeetYourBook_meet-your-book"  
        property "sonar.organization", "meetyourbook"  
        property "sonar.host.url", "https://sonarcloud.io"  
        property "sonar.coverage.jacoco.xmlReportPaths", "${buildDir}/reports/jacoco/test/jacocoTestReport.xml"  
        property "sonar.coverage.exclusions", [  
                "**/dto/**",  
                "**/entity/**",  
                "**/config/**",  
                "**/exception/**",  
                "**/EbookCrawlerApplication.class"  
        ]  
    }  
}  
  
jacoco {  
    toolVersion = "0.8.11"  
}  
  
jacocoTestReport {  
    reports {  
        xml.required = true  
        csv.required = false  
        html.required = true  
    }  
    afterEvaluate {  
        classDirectories.setFrom(files(classDirectories.files.collect {  
            fileTree(dir: it, exclude: [  
                    "**/dto/**",  
                    "**/entity/**",  
                    "**/config/**",  
                    "**/exception/**",  
                    "**/EbookCrawlerApplication.class"  
            ])  
        }))  
    }  
}  
  
jacocoTestCoverageVerification {  
    violationRules {  
        rule {  
            element = 'CLASS'  
            excludes = [  
                    'com.meetyourbook.dto.*',  
                    'com.meetyourbook.entity.*',  
                    'com.meetyourbook.config.*',  
                    'com.meetyourbook.exception.*',  
                    'com.meetyourbook.EbookCrawlerApplication'  
            ]  
        }  
    }  
}  
  
repositories {  
    mavenCentral()  
}  
  
dependencies {  
    implementation 'org.springframework.boot:spring-boot-starter-web'  
    implementation 'org.springframework.boot:spring-boot-starter-validation'  
    implementation 'org.springdoc:springdoc-openapi-starter-webmvc-ui:2.6.0'  
  
    compileOnly 'org.projectlombok:lombok'  
    annotationProcessor 'org.projectlombok:lombok'  
  
    testImplementation 'org.springframework.boot:spring-boot-starter-test'  
}  
  
test {  
    useJUnitPlatform()  
    finalizedBy jacocoTestReport  
}  
  
check.dependsOn jacocoTestCoverageVerification
```

이렇게 만든 plugin을 각각의 모듈에서 필요한 경우 build.gradle에 추가만 해주면 됩니다.

```
plugins {  
    id 'groovy-gradle-plugin'  
}
```

이전보다 build process를 관리하기 좋은 것 같고 필요한 task나 plugin이 있으면 convention-plugins를 만들고 build.gradle에 추가만 하면 되니 코드의 유연성도 좋아졌습니다.

물론 cross-project configuration이 언제나 안좋은 것은 아닙니다. 절대적으로 모든 모듈에 적용되어야 할 사항(code 컨벤션 등등...)이 있으면 굳이 플러그인을 만들지 않고 subproejcts나 allproejcts를 사용하는 것이 더 좋습니다.

subproject나 allprojects를 사용하면 설정하기 빠르고 쉽겠지만 나중에 모듈이 많이 늘어나게 된다면 위와 같이 플러그인을 직접 만들어서 build process를 세밀하게 제어하는게 더 좋은 방법인 것 같습니다. 