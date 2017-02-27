Swagger를 적용하고 정리합니다.

### Swagger는 API에 대한 메뉴얼 자동 생성 및 테스트 사이트 생성 기능을 제공한다.

### Swagger2 적용 방법

1. pom.xml에 dependency 추가
		
		<dependency>
		    <groupId>com.fasterxml.jackson.core</groupId>
		    <artifactId>jackson-databind</artifactId>
		    <version>2.8.6</version>
		</dependency>
		
		<!-- swagger2 -->
		<dependency>
		    <groupId>io.springfox</groupId>
		    <artifactId>springfox-swagger2</artifactId>
		    <version>2.6.1</version>
		</dependency>
		<!-- swagger ui -->
		<dependency>
		    <groupId>io.springfox</groupId>
		    <artifactId>springfox-swagger-ui</artifactId>
		    <version>2.6.1</version>
		</dependency>
		
2. SwaggerConfig class 추가

    	@Configuration
    	@EnableSwagger2
    	public class SwaggerConfig {
    		@Bean
    		public Docket api() { 
    			return new Docket(DocumentationType.SWAGGER_2)  
              		.select()                                  
              		.apis(RequestHandlerSelectors.basePackage("com.simple.quoridor.controller"))              
              		.paths(PathSelectors.any())                          
              		.build()
              		.apiInfo(apiInfo());                                           
        	}
    
    		@SuppressWarnings("deprecation")
    		private ApiInfo apiInfo() {
    	    	ApiInfo apiInfo = new ApiInfo(
    	      		"REST API",
    	      		"Some custom description of API.",
    	      		"API V1.0",
    	      		"Terms of service",
    	      		"mail@gmail.com",
    	      		"License of API",
    	      		"API license URL");
    	    		return apiInfo;
    		}
    	}

3. servlet-context.xml에 셋팅 정보 추가

		<beans:bean id="swagger2Config"
			class="springfox.documentation.swagger2.configuration.Swagger2DocumentationConfiguration"></beans:bean>
		
		<default-servlet-handler />
		<resources location="classpath:/META-INF/resources/" mapping="swagger-ui.html"></resources>
		<resources location="classpath:/META-INF/resources/webjars/"
			mapping="/webjars/**"></resources>
		
4. Controller에 @Api 어노테이션 추가

5. http://localhost:8080/swagger-ui.html 접속하여 api 확인