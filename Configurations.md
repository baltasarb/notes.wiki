# Configurations

* [Cors : Java Spring and Javascript React](#cors-:-java-spring-and-javascript-react)
* [Java Spring: Logging](#spring-logging)  
* Spring json converter 
## Cors : Java Spring and Javascript React
https://spring.io/blog/2015/06/08/cors-support-in-spring-framework

```java
@Configuration
public class MyConfiguration {

    @Bean
    public WebMvcConfigurer corsConfigurer() {
        return new WebMvcConfigurerAdapter() {
            @Override
            public void addCorsMappings(CorsRegistry registry) {
                registry.addMapping("/**");
            }
        };
    }
}

@Override
public void addCorsMappings(CorsRegistry registry) {
	registry.addMapping("/api/**")
		.allowedOrigins("http://domain2.com")
		.allowedMethods("PUT", "DELETE")
			.allowedHeaders("header1", "header2", "header3")
		.exposedHeaders("header1", "header2")
		.allowCredentials(false).maxAge(3600);
}
```

## Spring Logging

http://www.baeldung.com/spring-http-logging

preHandle() – this method is executed before the actual controller service method  
afterCompletion() – this method is executed after the controller is ready to send the response

```java
@Component
public class TaxiFareRequestInterceptor 
  extends HandlerInterceptorAdapter {
 
    @Override
    public boolean preHandle(
      HttpServletRequest request, 
      HttpServletResponse response, 
      Object handler) {
        return true;
    }
 
    @Override
    public void afterCompletion(
      HttpServletRequest request, 
      HttpServletResponse response, 
      Object handler, 
      Exception ex) {
        //
    }
}
```