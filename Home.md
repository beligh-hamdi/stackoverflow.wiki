To log the request body in a Spring WebFlux application using Jetty as the server, you can create a custom `Filter` to intercept and log the request body. Here's an example of how you can do it:

1. Create a custom `Filter`:

```java
import org.springframework.core.io.buffer.DataBuffer;
import org.springframework.http.server.reactive.ServerHttpRequest;
import org.springframework.web.server.ServerWebExchange;
import org.springframework.web.server.ServerWebExchangeDecorator;
import org.springframework.web.server.WebFilter;
import org.springframework.web.server.ServerWebExchange.Builder;
import reactor.core.publisher.Flux;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class RequestLoggingFilter implements WebFilter {
    private static final Logger logger = LoggerFactory.getLogger(RequestLoggingFilter.class);

    @Override
    public Mono<Void> filter(ServerWebExchange exchange, WebFilterChain chain) {
        ServerHttpRequest request = exchange.getRequest();
        ServerHttpRequestDecorator requestDecorator = new ServerHttpRequestDecorator(request) {
            @Override
            public Flux<DataBuffer> getBody() {
                Flux<DataBuffer> body = super.getBody();
                return body.doOnNext(dataBuffer -> {
                    // Log the request body here
                    byte[] bytes = new byte[dataBuffer.readableByteCount()];
                    dataBuffer.read(bytes);
                    String requestBody = new String(bytes, StandardCharsets.UTF_8);
                    logger.info("Request Body: " + requestBody);
                });
            }
        };

        ServerWebExchange exchangeWithDecoratedRequest = new ServerWebExchangeDecorator(exchange) {
            @Override
            public ServerHttpRequest getRequest() {
                return requestDecorator;
            }
        };

        return chain.filter(exchangeWithDecoratedRequest);
    }
}
```

2. Register the custom filter in your Spring WebFlux application:

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.server.WebFilter;

@Configuration
public class FilterConfig {
    @Bean
    public WebFilter requestLoggingFilter() {
        return new RequestLoggingFilter();
    }
}
```

Now, when requests are processed, the `RequestLoggingFilter` will log the request body using your preferred logging framework (in this example, SLF4J).

Make sure you have the necessary dependencies in your project, such as Spring Boot, Spring WebFlux, and the logging framework of your choice (e.g., SLF4J). Adjust the logging configuration according to your needs.
